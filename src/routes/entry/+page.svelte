<script lang="ts">
	import { onMount, onDestroy, tick } from 'svelte';
	import gsap from 'gsap';
	import type { Editor as TiptapEditor, JSONContent } from '@tiptap/core';
	import { page } from '$app/state';
	import { gIn, gOut, gFade } from '$lib/transitions';
	import { replaceState, goto } from '$app/navigation';
	import {
		addEntry,
		updateEntry,
		deleteEntry,
		getEntry,
		clearTutorialEntries,
		getAllTags,
		getAllPlaces,
		listEntries,
		type EntryMetadata,
		type KnownPlace
	} from '$lib/db';
	import { composer } from '$lib/composer.svelte';
	import {
		aiSettings,
		micSettings,
		spellcheckSettings,
		locationSettings,
		sharedSettings
	} from '$lib/settings.svelte';
	import {
		createShared,
		discardRemovedCopy,
		fetchMembers,
		memberHue,
		onRekey,
		openShared,
		sharedMeta,
		sharedNames
	} from '$lib/shared/store';
	import { lastName } from '$lib/shared/invites';
	import { noteCaretMove } from '$lib/shared/carets';
	import { alertDialog, confirmDialog } from '$lib/dialogs.svelte';
	import type { LiveSession } from '$lib/shared/realtime';
	import { Awareness } from 'y-protocols/awareness';
	import type * as Y from 'yjs';
	import { placeOf, toPlace, type Place } from '$lib/place';
	import { currentPosition, resolvePlace } from '$lib/location';
	import { extractText, extractTags } from '$lib/tiptap';
	import { dayKeyOf } from '$lib/day';
	import { monthName, statsOf, type RecapStats } from '$lib/recap';
	import { createDictation } from '$lib/dictation.svelte';
	import { dictationKey, type DictationState } from '$lib/tiptap-dictation';
	import { suggestionKey } from '$lib/tiptap-suggestion';
	import { queueSync } from '$lib/sync.svelte';
	import { track } from '$lib/analytics';
	import { shareEntryImage, downloadLastShareImage } from '$lib/share';
	import { hasWrittenEntry, markEntryWritten } from '$lib/onboarding';
	import { pickPlaceholder, FIRST_RUN_PLACEHOLDER } from '$lib/placeholders';
	import Editor from '$lib/components/Editor.svelte';
	import SharedMembers from '$lib/components/SharedMembers.svelte';
	import RollingNumber from '$lib/components/RollingNumber.svelte';
	import TagInput from '$lib/components/TagInput.svelte';
	import LocationInput from '$lib/components/LocationInput.svelte';

	// Picked once per entry (the page remounts on each new entry). A brand-new
	// user writing their first entry gets a dedicated welcoming placeholder.
	const isNewEntry = !page.url.searchParams.get('id');
	const placeholder = isNewEntry && !hasWrittenEntry() ? FIRST_RUN_PLACEHOLDER : pickPlaceholder();

	let content = $state<JSONContent | string | null>(null);
	let text = $state(''); // plain text mirror for counts/gating
	let meta = $state<EntryMetadata>({});
	let tags = $state<string[]>([]); // chip list, mirrored into meta.tags
	let allTags = $state<{ tag: string; count: number }[]>([]); // autocomplete vocabulary
	let place = $state<Place | undefined>(); // mirrored into meta.location
	let allPlaces = $state<KnownPlace[]>([]); // "Your places" + nearby matching
	let entryId = $state<string | null>(null);
	let saving = $state(false);
	let savedAt = $state<number | null>(null);
	let createdAt = $state<number | null>(null);
	let showMeta = $state(false);
	let readonly = $state(false); // viewing an existing entry
	let loadedContentStr = ''; // JSON of the loaded doc, to detect real edits in view mode
	let ready = $state(false); // gate editor creation + autosave until load done
	let dockDelay = $state(0.45);
	let ctxBtnDelay = $state(0.45);
	let editor = $state<TiptapEditor>();
	let writingEl: HTMLElement;
	let lastFocusWasTitleOrTags = false;

	// Co-written entry: its Y.Doc is the source of truth. Content edits flow
	// through the editor's Collaboration binding; title and tags live in the
	// doc's meta map. The store mirrors the doc back into this entry record.
	let shared = $state<{ doc: Y.Doc; dispose: () => void } | null>(null);
	let unobserveMeta: (() => void) | null = null;
	// live editing: carets and presence over the entry's encrypted channel
	let liveSession: LiveSession | null = null;
	let collab = $state<{
		doc: Y.Doc;
		awareness?: Awareness;
		user?: { name: string; color: string; cid?: number };
	} | null>(null);

	// Monthly recap letters: a byline over the text, and never editable — the
	// letter is a reading of the month, not a draft.
	const isLetter = $derived(!!meta.recap);
	let letterStats = $state<RecapStats | undefined>();

	function focusEditor() {
		editor?.commands.focus('end');
	}

	// Voice dictation → streams words live into the editor. Interim results
	// occupy a tracked region that gets replaced on each update; on a final
	// result the region is committed (kept) and a fresh one starts after it.
	let interimFrom: number | null = null;
	let interimLen = 0;
	// When the user is focused in the title or tags input, we track any
	// interim text inserted there so subsequent interim updates replace the
	// previous tentative fragment instead of appending repeatedly.
	let inputInterimEl: HTMLInputElement | null = null;
	let inputInterimRange: { start: number; len: number } | null = null;

	function applyTranscript(text: string, isFinal: boolean) {
		// If the user is focused in the title or tags input, write direct to
		// that input instead of the editor so dictation follows the user's focus.
		const activeEl = typeof document !== 'undefined' ? (document.activeElement as HTMLElement | null) : null;
		const focusedIsInput = !!(
			activeEl &&
			(activeEl.classList.contains('title-input') || activeEl.classList.contains('tags-input'))
		);

		if (focusedIsInput) {
			const input = activeEl as HTMLInputElement;
			// Remove previous interim fragment if it was inserted into this same input
			let base = input.value;
			let insertPos = input.selectionStart ?? base.length;
			if (inputInterimEl === input && inputInterimRange) {
				base = base.slice(0, inputInterimRange.start) + base.slice(inputInterimRange.start + inputInterimRange.len);
				insertPos = inputInterimRange.start;
			}

			const newVal = base.slice(0, insertPos) + text + base.slice(insertPos);
			input.value = newVal;
			const caret = insertPos + text.length;
			input.setSelectionRange(caret, caret);

			// update bound state so Svelte sees the change
			if (input.classList.contains('title-input')) meta.title = input.value;
			// the tags field is its own component bound via an `input` event — fire
			// one so its draft state picks up the dictated text
			else if (input.classList.contains('tags-input'))
				input.dispatchEvent(new Event('input', { bubbles: true }));

			if (isFinal) {
				inputInterimEl = null;
				inputInterimRange = null;
			} else {
				inputInterimEl = input;
				inputInterimRange = { start: insertPos, len: text.length };
			}
			return;
		}

		if (!editor) return;
		const docSize = editor.state.doc.content.size;

		// stale region (e.g. manual edit shifted things) → start fresh
		if (interimFrom != null && interimFrom + interimLen > docSize) {
			interimFrom = null;
			interimLen = 0;
		}

		// establish the insertion point, adding a separating space if needed
		if (interimFrom == null) {
			let pos = editor.state.selection.to;
			const prev = pos > 0 ? editor.state.doc.textBetween(pos - 1, pos, '\n', '\n') : '';
			const needsSpace = pos > 0 && prev !== '' && !/\s/.test(prev);
			if (needsSpace) {
				editor.chain().focus().insertContentAt(pos, ' ').run();
				pos += 1;
			} else {
				editor.commands.focus();
			}
			interimFrom = pos;
			interimLen = 0;
		}

		const from = interimFrom;
		const to = from + interimLen;
		const chain = editor.chain();
		if (interimLen > 0) chain.deleteRange({ from, to });
		chain.insertContentAt(from, text).setTextSelection(from + text.length).run();
		interimLen = text.length;
		const end = from + text.length;

		if (isFinal) {
			// committed: drop tentative styling, run a one-shot settle over the
			// finalized words, keep the live caret trailing at the end
			setDeco({ interim: null, settling: { from, to: end } });
			if (settleTimer) clearTimeout(settleTimer);
			settleTimer = setTimeout(() => setDeco({ settling: null }), 400);
			interimFrom = null;
			interimLen = 0;
		} else {
			setDeco({ interim: { from, to: end }, settling: null });
		}
	}

	let settleTimer: ReturnType<typeof setTimeout> | null = null;

	function setDeco(meta: Partial<DictationState>) {
		if (!editor) return;
		editor.view.dispatch(editor.state.tr.setMeta(dictationKey, meta));
	}

	const dictation = createDictation(applyTranscript);

	// Auto title: a level-1 heading typed as the first block of an untitled
	// entry (`# ` at the top) moves into the title field, and the caret follows
	// it there. Enter in the title drops back into the editor.
	let titleInput = $state<HTMLInputElement | null>(null);
	let titleFocused = $state(false);

	function isH1(node: { type: { name: string }; attrs: Record<string, unknown> } | null | undefined) {
		return node?.type.name === 'heading' && node.attrs.level === 1;
	}

	async function promoteHeadingToTitle(ed: TiptapEditor) {
		const first = ed.state.doc.firstChild;
		if (!first || !isH1(first)) return;
		const tr = ed.state.tr;
		// keep at least one block so the editor never ends up without a paragraph
		if (ed.state.doc.childCount > 1) tr.delete(0, first.nodeSize);
		else tr.replaceWith(0, first.nodeSize, ed.schema.nodes.paragraph.create());
		ed.view.dispatch(tr);

		meta.title = first.textContent.trim();
		showMeta = true;
		await tick();
		if (!titleInput) return;
		titleInput.focus();
		const end = titleInput.value.length;
		titleInput.setSelectionRange(end, end);
	}

	$effect(() => {
		const ed = editor;
		if (!ed) return;
		const onTx = ({ transaction }: { transaction: import('@tiptap/pm/state').Transaction }) => {
			if (readonly || !transaction.docChanged || meta.title?.trim()) return;
			if (!isH1(ed.state.doc.firstChild) || isH1(transaction.before.firstChild)) return;
			// only the writer's own edit — the caret sits in that first block
			if (ed.state.selection.$from.index(0) !== 0) return;
			queueMicrotask(() => void promoteHeadingToTitle(ed));
		};
		ed.on('transaction', onTx);
		return () => {
			ed.off('transaction', onTx);
		};
	});

	function onTitleKeydown(e: KeyboardEvent) {
		if (e.key !== 'Enter' || e.isComposing || e.shiftKey) return;
		e.preventDefault();
		if (!editor) return;
		// Tiptap's focus lands a frame later; take DOM focus now so the next
		// keystroke can't still hit the title
		editor.view.dom.focus({ preventScroll: true });
		editor.commands.focus('start');
	}

	// Stop any live dictation when the entry stops being editable or the mic
	// setting is turned off.
	$effect(() => {
		if (!(ready && !readonly && micSettings.enabled)) dictation.unmount();
	});

	// Show the live caret the moment recording starts; clear all dictation
	// decorations when it stops.
	$effect(() => {
		if (!editor) return;
		if (dictation.status === 'recording') {
			// Ensure the editor has focus when recording starts so incoming
			// dictation text is inserted even if the user tapped elsewhere.
			try {
				const active = document.activeElement as HTMLElement | null;
				const editorDom = (editor.view && (editor.view.dom as HTMLElement)) || null;
				if (editorDom && active && !editorDom.contains(active)) {
					// If the user was editing title or tags just before recording
					// started, avoid stealing focus. We track the last focused element
					// via `lastFocusWasTitleOrTags` because clicking the mic blurs the
					// input before status flips to 'recording'.
					if (!lastFocusWasTitleOrTags) editor.commands.focus();
				}
			} catch (e) {
				// noop
			}
			// initial caret widget removed; no-op here.
		} else {
			setDeco({ interim: null, settling: null });
			interimFrom = null;
			interimLen = 0;
		}
	});

	function fmtElapsed(s: number) {
		const m = Math.floor(s / 60);
		const sec = s % 60;
		return `${m}:${sec.toString().padStart(2, '0')}`;
	}

	function onFocusIn(e: FocusEvent) {
		try {
			const t = e.target as HTMLElement | null;
			lastFocusWasTitleOrTags = !!(t && (t.closest('.title-input') || t.closest('.tags-input')));
		} catch (e) {
			lastFocusWasTitleOrTags = false;
		}
	}

	onMount(async () => {
		const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		if (writingEl && !reduce) gsap.set(writingEl, { opacity: 0, y: 8 });

		let openContext = false;
		const id = page.url.searchParams.get('id');
		if (id) {
			const e = await getEntry(id);
			if (e) {
				content = e.content as JSONContent | string;
				loadedContentStr = JSON.stringify(e.content);
				text = extractText(content);
				meta = { ...e.metadata };
				tags = [...(e.metadata.tags ?? [])];
				place = placeOf(e.metadata.location);
				entryId = e.id;
				savedAt = e.updatedAt;
				// switched off in Settings: shared entries show their last synced copy, read-only
				if (e.metadata.shared && sharedSettings.enabled) await openSharedDoc(e.id);
				createdAt = e.createdAt;
				// pinned notes are living documents — open them straight into edit mode
				readonly = !e.metadata.pinned || !!e.metadata.recap;
				// just made shared while writing → carry on writing
				if (composer.openEditing === e.id) readonly = false;
				composer.openEditing = null;
				// …and land on the members sheet, where inviting someone happens
				if (composer.openMembers === e.id) composer.showMembers = true;
				composer.openMembers = null;
				// Tags written in the body as `#` chips are visible where they were
				// written, so they don't earn an open panel — only a title or a tag
				// typed into the Context header itself does.
				const inBody = new Set(extractTags(content).map((t) => t.toLowerCase()));
				const headerTags = (e.metadata.tags ?? []).filter((t) => !inBody.has(t.toLowerCase()));
				openContext = !!(e.metadata.title?.trim() || headerTags.length);
				composer.pinned = !!meta.pinned;
				composer.pin = togglePin;
				// count this open as a view — metadata-only write, so the entry's
				// visible "updated" time stays put (only content edits move it)
				meta.views = (meta.views ?? 0) + 1;
				if (e.metadata.recap) {
					letterStats = statsOf(e.content);
					meta.recapSeen = true;
				}
				void updateEntry(e.id, { metadata: meta });
			}
		}
		ready = true;
		void getAllTags().then((t) => (allTags = t));
		void getAllPlaces().then((p) => (allPlaces = p));
		await tick();

		const contentDelay = openContext ? 0.55 : 0.1;
		ctxBtnDelay = openContext ? 0.1 : 0.45;
		dockDelay = openContext ? 0.85 : 0.45;

		if (writingEl && !reduce) {
			gsap.to(writingEl, {
				y: 0,
				opacity: 1,
				duration: 0.6,
				delay: contentDelay,
				ease: 'power3.out',
				onComplete: () => {
					// the writer may already be somewhere (the editor, or the title an
					// auto-promoted heading moved them to) — don't yank them back
					const active = document.activeElement;
					if (!readonly && (!active || active === document.body)) focusEditor();
				}
			});
		} else if (!readonly) {
			focusEditor();
		}

		if (openContext) {
			if (reduce) showMeta = true;
			else requestAnimationFrame(() => requestAnimationFrame(() => (showMeta = true)));
		}

		document.addEventListener('focusin', onFocusIn);
	});

	onDestroy(() => {
		document.removeEventListener('focusin', onFocusIn);
		unobserveMeta?.();
		liveSession?.destroy();
		collab?.awareness?.destroy();
		shared?.dispose();
	});

	async function openSharedDoc(id: string) {
		shared = await openShared(id);
		if (!shared) return; // not on this device yet — shown read-only from the mirror
		const m = sharedMeta(shared.doc);
		const fromDoc = () => {
			const title = m.get('title') as string | undefined;
			const docTags = (m.get('tags') as string[] | undefined) ?? [];
			if ((meta.title ?? '') !== (title ?? '')) meta.title = title;
			if (JSON.stringify(tags) !== JSON.stringify(docTags)) tags = [...docTags];
		};
		fromDoc();
		// others' title/tag edits arrive here while the entry is open
		const onMeta = (_: unknown, tx: Y.Transaction) => {
			if (!tx.local) fromDoc();
		};
		m.observe(onMeta);
		unobserveMeta = () => m.unobserve(onMeta);
		// Carets are part of the editor from the start: the awareness exists before
		// it mounts, and the live channel attaches to it in the background.
		const awareness = new Awareness(shared.doc);
		const color = 'hsl(0 0% 55%)'; // until we know our user id
		const cid = shared.doc.clientID; // lets peers tie our caret to our moves
		collab = { doc: shared.doc, awareness, user: { name: lastName() || 'Someone', color, cid } };
		void goLive(id, shared.doc, awareness);
		// a member left or was removed and the key rotated: the live channel moved
		const doc = shared.doc;
		const offRekey = onRekey(id, () => {
			liveSession?.destroy();
			liveSession = null;
			void goLive(id, doc, awareness);
		});
		const offMeta = unobserveMeta;
		unobserveMeta = () => {
			offMeta?.();
			offRekey();
		};
	}

	// Join the entry's live channel, retrying while the page is open. Until it
	// connects, edits still sync through the server log on every sync.
	async function goLive(id: string, doc: Y.Doc, awareness: Awareness, attempt = 0) {
		if (destroyed || liveSession) return;
		try {
			// also warms the members sheet, so it opens with the list in place
			const { me } = await fetchMembers(id);
			const names = sharedNames(doc);
			const color = `hsl(${memberHue(me)} 45% 50%)`;
			const userOf = () => ({
				name: names.get(me) || lastName() || 'Someone',
				color,
				cid: doc.clientID
			});
			editor?.commands.updateUser(userOf());
			// not mounted yet: the caret extension will publish collab.user on create
			if (!editor && collab) collab = { ...collab, user: userOf() };
			const { connectLive } = await import('$lib/shared/realtime');
			if (destroyed) return;
			const session = await connectLive(id, doc, awareness);
			if (destroyed) return session.destroy();

			const onPresence = (
				{ added, updated }: { added: number[]; updated: number[] },
				origin: unknown
			) => {
				// someone else typed or moved: show their name on their caret for a moment
				if (origin !== 'local') {
					for (const c of [...added, ...updated]) if (c !== doc.clientID) noteCaretMove(c);
				}
				composer.online = [...awareness.getStates().entries()]
					.filter(([clientId]) => clientId !== doc.clientID)
					.map(([, state]) => state.user as { name: string; color: string } | undefined)
					.filter((u): u is { name: string; color: string } => !!u?.name);
			};
			awareness.on('change', onPresence);
			// renaming yourself in the members sheet relabels your caret
			const onName = () => editor?.commands.updateUser(userOf());
			names.observe(onName);
			liveSession = {
				destroy: () => {
					names.unobserve(onName);
					awareness.off('change', onPresence);
					composer.online = [];
					session.destroy();
				}
			};
		} catch (e) {
			const wait = Math.min(30_000, 2_000 * 2 ** attempt);
			console.warn(`live editing unavailable, retrying in ${wait / 1000}s:`, e);
			setTimeout(() => void goLive(id, doc, awareness, attempt + 1), wait);
		}
	}

	// title and tags → the shared doc (content already goes through the editor)
	function saveSharedMeta() {
		if (!shared) return;
		const m = sharedMeta(shared.doc);
		const title = meta.title?.trim() || undefined;
		shared.doc.transact(() => {
			if ((m.get('title') ?? undefined) !== title) {
				if (title) m.set('title', title);
				else m.delete('title');
			}
			if (JSON.stringify(m.get('tags') ?? []) !== JSON.stringify(tags)) {
				if (tags.length) m.set('tags', [...tags]);
				else m.delete('tags');
			}
		});
	}

	// Turn this private entry into a shared one: a new id, content moved into an
	// encrypted shared doc, and the private copy deleted (synced as a tombstone).
	async function collaborate() {
		if (!entryId || shared || isLetter || !editor || content == null) return;
		const ok = await confirmDialog({
			title: 'Write this entry together?',
			body: 'It moves from your private journal into a shared entry you can invite people to. It stays end-to-end encrypted.',
			confirmLabel: 'Share entry'
		});
		if (!ok) return;
		if (saveTimer) clearTimeout(saveTimer);
		saveTimer = null;
		const privateId = entryId;
		try {
			const id = await createShared({
				content: editor.getJSON(),
				meta: { title: meta.title, tags, createdAt: createdAt ?? Date.now() },
				schema: editor.schema
			});
			entryId = null; // keep onDestroy from re-saving the private copy
			// sharing is for writing together: land in edit mode, members sheet open
			composer.openEditing = id;
			composer.openMembers = id;
			await deleteEntry(privateId);
			queueSync();
			await goto(`/entry?id=${id}`);
		} catch (e) {
			void alertDialog({
				title: 'Couldn’t share this entry',
				body: e instanceof Error ? e.message : undefined
			});
		}
	}

	// a date chip in a letter is a citation — follow it to that day's entry
	async function onLetterClick(e: MouseEvent) {
		if (!isLetter || !readonly) return;
		const chip = (e.target as HTMLElement | null)?.closest<HTMLElement>('.date-ref');
		const day = chip?.dataset.dateRef;
		if (!day) return;
		const hit = (await listEntries())
			.filter((x) => !x.metadata.recap && dayKeyOf(x.createdAt) === day)
			.at(-1); // newest-first list → the day's first entry
		if (hit) void goto(`/entry?id=${hit.id}`);
	}

	function onEditorChange(doc: JSONContent, txt: string) {
		content = doc;
		text = txt;
		// reflection mode: re-arm the ghost-question fetch on each pause in typing
		if (!readonly) scheduleReflect();
		// toggling a todo while viewing (read-only) bypasses the editable autosave,
		// so persist the change here too — but ONLY when the doc actually changed.
		// TipTap fires onUpdate while loading content, which would otherwise bump
		// updatedAt on every open (inflating the timeline's writing-duration).
		// shared: the doc already holds every edit, view-mode toggles included
		if (shared) return;
		if (readonly && entryId) {
			// a letter has nothing to toggle — its text is never written back
			if (isLetter) return;
			const docStr = JSON.stringify(doc);
			if (docStr === loadedContentStr) return; // no real edit, e.g. initial load
			// Viewing never empties an entry. An editor that couldn't read the doc
			// (a node this build doesn't know, a hot reload mid-load) shows it
			// blank — saving that would wipe the entry here and, via sync, everywhere.
			if (!txt.trim() && loadedContentStr && extractText(JSON.parse(loadedContentStr)).trim()) return;
			if (saveTimer) clearTimeout(saveTimer);
			saveTimer = setTimeout(async () => {
				if (!entryId) return;
				await updateEntry(entryId, { content: doc, metadata: meta });
				loadedContentStr = docStr;
				savedAt = Date.now();
				queueSync();
			}, 400);
		}
	}

	// mirror the chip list into the saved metadata
	$effect(() => {
		meta.tags = [...tags];
	});

	// mirror the place chip into the saved metadata — undefined (not deleted) so
	// plain() drops the key, the repo's "removed" convention
	$effect(() => {
		meta.location = place ? { ...place } : undefined;
	});

	// A tag picked from the editor's `#` menu joins the chip list — quietly. The
	// chip is already visible in the prose where it was written, so the Context
	// panel stays however the writer left it.
	function addTagFromBody(tag: string) {
		const t = tag.trim();
		if (!t || tags.some((x) => x.toLowerCase() === t.toLowerCase())) return;
		tags = [...tags, t];
	}

	let saveTimer: ReturnType<typeof setTimeout> | null = null;

	async function doSave() {
		if (shared) {
			// never deleted by emptying it — leaving a shared entry is its own action
			saveSharedMeta();
			// mood, place, pin stay personal: kept on this device's mirror only
			if (entryId) await updateEntry(entryId, { metadata: meta });
			savedAt = Date.now();
			return;
		}
		// emptied an existing entry → remove it instead of persisting a blank doc
		// (or leaving the last non-empty content stranded in the DB)
		if (!text.trim()) {
			if (entryId) {
				const id = entryId;
				entryId = null;
				savedAt = null;
				replaceState('/entry', {}); // drop ?id so a later save creates fresh
				await deleteEntry(id);
				queueSync();
			}
			return;
		}
		if (content == null) return;
		saving = true;
		try {
			if (!entryId) {
				const e = await addEntry(content, meta);
				entryId = e.id;
				track('entry_created');
				replaceState(`/entry?id=${e.id}`, {});
				markEntryWritten(); // first-run placeholder won't show again
				if (locationSettings.enabled && !place && !locDismissed) void autoLocate(e.id);
				// first real entry → clear the seeded tutorial examples
				void clearTutorialEntries();
			} else {
				await updateEntry(entryId, { content, metadata: meta });
			}
			savedAt = Date.now();
			queueSync();
		} finally {
			saving = false;
		}
	}

	// autosave — only once loaded and while editable
	$effect(() => {
		void content;
		void JSON.stringify(meta);
		if (!ready || readonly) return;
		if (saveTimer) clearTimeout(saveTimer);
		saveTimer = setTimeout(doSave, 600);
	});

	$effect(() => {
		composer.entryId = entryId;
		composer.readonly = readonly;
		composer.createdAt = createdAt;
		composer.recapMonth = meta.recap ?? null;
		composer.edit = isLetter ? null : startEditing; // letters have no edit mode
		// offer the reflection toggle only while writing a new/editable entry with AI on
		// not for shared entries: their text isn't only yours to send to AI
		composer.canReflect = ready && !readonly && aiSettings.enabled && !meta.shared;
	});

	// ----- Reflection mode: ghost follow-up question at the caret -----
	let reflectTimer: ReturnType<typeof setTimeout> | null = null;
	let reflectBusy = false;

	function clearGhost() {
		if (editor) editor.view.dispatch(editor.state.tr.setMeta(suggestionKey, null));
	}

	function scheduleReflect() {
		if (reflectTimer) clearTimeout(reflectTimer);
		if (!composer.reflection || readonly || !editor) return;
		reflectTimer = setTimeout(runReflect, 2500);
	}

	async function runReflect() {
		if (meta.shared) return;
		if (!editor || !composer.reflection || readonly || reflectBusy) return;
		if (text.trim().split(/\s+/).filter(Boolean).length < 15) return;
		const sel = editor.state.selection;
		if (!sel.empty) return; // only when idle at a caret
		// only when the caret sits at the end of its block (a natural pause point)
		if (sel.$to.parentOffset !== sel.$to.parent.content.size) return;
		reflectBusy = true;
		try {
			const res = await fetch('/api/reflect', {
				method: 'POST',
				headers: { 'content-type': 'application/json' },
				body: JSON.stringify({ text })
			});
			if (!res.ok) return;
			const { question } = (await res.json()) as { question: string };
			if (!question || !composer.reflection || !editor) return;
			const pos = editor.state.selection.to;
			editor.view.dispatch(editor.state.tr.setMeta(suggestionKey, { pos, text: '  ' + question }));
		} catch {
			/* network/AI hiccup — silently skip */
		} finally {
			reflectBusy = false;
		}
	}

	// re-arm on toggle: schedule when turned on, clear the ghost when turned off
	$effect(() => {
		if (composer.reflection) scheduleReflect();
		else {
			if (reflectTimer) clearTimeout(reflectTimer);
			clearGhost();
		}
	});

	function startEditing(pos?: number) {
		if (isLetter) return;
		if (meta.shared && !shared) return; // shared doc not on this device yet
		readonly = false;
		tick().then(() => {
			if (pos != null && editor) editor.commands.focus(pos);
			else focusEditor();
		});
	}

	// While viewing: press E to edit (caret at end), or double-click the text
	// to edit with the caret where you clicked.
	// Escape goes back to the timeline — unless something on the page already
	// used it (a tag/location picker, a drag in progress) or a dialog is open
	// and Escape is closing that instead. Inside the editor, Escape arrives via
	// the editor's onEscape, after its own menus have had their turn.
	function leaveEntry() {
		if (document.querySelector('dialog[open]')) return;
		void goto('/');
	}

	function onEscapeKeydown(e: KeyboardEvent) {
		if (e.key !== 'Escape' || e.defaultPrevented || e.isComposing) return;
		if (e.metaKey || e.ctrlKey || e.altKey || e.shiftKey) return;
		e.preventDefault();
		leaveEntry();
	}

	function onWindowKeydown(e: KeyboardEvent) {
		onEscapeKeydown(e);
		onReadonlyKeydown(e);
	}

	function onReadonlyKeydown(e: KeyboardEvent) {
		if (!readonly || !ready) return;
		const t = e.target as HTMLElement | null;
		if (t && (t.tagName === 'INPUT' || t.tagName === 'TEXTAREA' || t.isContentEditable)) return;

		// ⌘A / Ctrl+A selects just the entry's text, not the whole page
		if ((e.metaKey || e.ctrlKey) && !e.altKey && !e.shiftKey && e.code === 'KeyA') {
			const dom = editor?.view.dom;
			const sel = window.getSelection();
			if (!dom || !sel) return;
			e.preventDefault();
			sel.selectAllChildren(dom);
			return;
		}

		if (e.key !== 'e' && e.key !== 'E') return;
		if (e.metaKey || e.ctrlKey || e.altKey) return;
		e.preventDefault();
		startEditing();
	}

	function onWritingDblClick(e: MouseEvent) {
		if (!readonly || !editor) return;
		const hit = editor.view.posAtCoords({ left: e.clientX, top: e.clientY });
		startEditing(hit?.pos);
	}

	async function removeEntry() {
		if (!entryId) return;
		if (shared) return; // leave / delete-for-everyone live in the members sheet
		if (meta.shared?.removed) {
			// a removed member's read-only copy: purge it (it never synced privately)
			const id = entryId;
			entryId = null;
			await discardRemovedCopy(id);
			await goto('/');
			return;
		}
		if (saveTimer) clearTimeout(saveTimer);
		saveTimer = null;
		const id = entryId;
		entryId = null;
		content = null;
		text = '';
		await deleteEntry(id);
		track('entry_deleted');
		queueSync();
		await goto('/');
	}

	composer.delete = removeEntry;
	composer.edit = startEditing;

	let shareStateTimer: ReturnType<typeof setTimeout> | undefined;
	function setShareState(state: typeof composer.shareState, ttl?: number) {
		if (shareStateTimer) clearTimeout(shareStateTimer);
		composer.shareState = state;
		if (ttl) shareStateTimer = setTimeout(() => setShareState('idle'), ttl);
	}

	async function doShare() {
		if (composer.sharing || content == null || !text.trim()) return;
		// while the button shows the download affordance, clicking it downloads
		// the already-rendered image instead of re-sharing
		if (composer.shareState === 'download' && downloadLastShareImage()) {
			setShareState('idle');
			return;
		}
		composer.sharing = true;
		try {
			const result = await shareEntryImage({
				content,
				wordCount,
				at: createdAt ?? Date.now(),
				title: meta.title,
				tags
			});
			track('entry_shared', { result });
			if (result === 'copied') {
				// flash the check, then offer a download for a while
				setShareState('copied');
				shareStateTimer = setTimeout(() => setShareState('download', 4000), 1500);
			}
		} finally {
			composer.sharing = false;
		}
	}

	// offer the header share button only once there's something to capture
	$effect(() => {
		composer.share = hasContent ? doShare : null;
	});

	$effect(() => {
		composer.shared = sharedSettings.enabled && !!meta.shared && !meta.shared.removed;
		// a live shared entry is left or deleted from its members sheet instead
		composer.delete = meta.shared && !meta.shared.removed ? null : removeEntry;
		composer.collaborate =
			sharedSettings.enabled && entryId && !meta.shared && !isLetter && hasContent ? collaborate : null;
	});

	onDestroy(() => {
		destroyed = true;
		beatTl?.kill();
		dictation.unmount();
		if (saveTimer) clearTimeout(saveTimer);
		if (reflectTimer) clearTimeout(reflectTimer);
		if (!readonly && entryId && !shared) {
			// leaving with content → flush a final save; leaving emptied → delete the
			// entry so a cleared-out doc never lingers if we navigate before autosave
			if (text.trim() && content != null) {
				updateEntry(entryId, { content, metadata: meta });
			} else if (!text.trim()) {
				deleteEntry(entryId).then(queueSync);
			}
		}
		composer.entryId = null;
		composer.readonly = false;
		composer.createdAt = null;
		composer.recapMonth = null;
		composer.delete = null;
		composer.edit = null;
		composer.share = null;
		composer.sharing = false;
		composer.pin = null;
		composer.pinned = false;
		composer.collaborate = null;
		composer.shared = false;
		composer.showMembers = false;
		if (shareStateTimer) clearTimeout(shareStateTimer);
		composer.shareState = 'idle';
		composer.reflection = false;
		composer.canReflect = false;
	});

	let hasContent = $derived(text.trim().length > 0);
	let hasMeta = $derived(
		!!(meta.title?.trim() || (meta.tags && meta.tags.length) || meta.mood || placeOf(meta.location))
	);
	// titleFocused keeps the panel open while an auto-promoted title is still empty
	let showContext = $derived(hasContent || hasMeta || titleFocused);
	let showContextBtn = $derived(readonly ? hasMeta : showContext);
	let wordCount = $derived(text.trim().split(/\s+/).filter(Boolean).length);

	$effect(() => {
		if (!showContextBtn) showMeta = false;
	});

	function fmtTime(ts: number) {
		const d = new Date(ts);
		return d.toLocaleTimeString(undefined, { hour: '2-digit', minute: '2-digit' });
	}

	// ----- AI suggestions (title / tags / summary) -----
	type Tone = 'positive' | 'neutral' | 'negative';
	type Suggestion = {
		title: string;
		tags: string[];
		summary: string;
		emotion: string;
		tone: Tone;
		secondaryEmotion: string | null;
	};
	let aiBusy = $state(false);
	let aiError = $state('');

	async function suggest() {
		if (aiBusy || !text.trim() || meta.shared) return;
		aiBusy = true;
		aiError = '';
		try {
			const res = await fetch('/api/analyze', {
				method: 'POST',
				headers: { 'content-type': 'application/json' },
				body: JSON.stringify({ text })
			});
			if (!res.ok) throw new Error((await res.json().catch(() => ({}))).message || 'Failed');
			const s = (await res.json()) as Suggestion;
			// write suggestions straight into the fields
			meta.title = s.title;
			tags = [...s.tags];
			// derived metadata (saved by autosave)
			meta.aiSummary = s.summary;
			meta.aiEmotion = s.emotion;
			meta.aiTone = s.tone;
			meta.aiEmotion2 = s.secondaryEmotion ?? undefined;
			meta.aiTags = s.tags;
		} catch (e) {
			aiError = e instanceof Error ? e.message : 'Failed';
		} finally {
			aiBusy = false;
		}
	}

	function removeEmotion(which: 'primary' | 'secondary') {
		if (which === 'secondary') {
			meta.aiEmotion2 = undefined;
			return;
		}
		// removing the primary promotes the secondary (if any) to primary
		if (meta.aiEmotion2) {
			meta.aiEmotion = meta.aiEmotion2;
			meta.aiEmotion2 = undefined;
		} else {
			meta.aiEmotion = undefined;
		}
		meta.aiTone = undefined;
	}

	function togglePin() {
		if (!entryId) return;
		// undefined (not false) to unpin — plain() strips it, the repo's "key removed" convention
		meta.pinned = meta.pinned ? undefined : true;
		composer.pinned = !!meta.pinned;
		void updateEntry(entryId, { metadata: meta });
	}

	// ----- Location: silent capture + the Context button's "pin drop" -----
	let locating = $state(false);
	let locDismissed = false; // removed by hand → don't put it back
	let destroyed = false;
	let locAnnounce = $state(''); // screen-reader line
	let beatLabel = $state('');
	let pendingBeat = $state<string | null>(null);
	let beatTl: gsap.core.Timeline | null = null;
	let ctxBtn = $state<HTMLButtonElement>();
	let chevronEl = $state<SVGSVGElement>();
	let pinEl = $state<SVGSVGElement>();
	let ringEl = $state<HTMLSpanElement>();
	let labelBox = $state<HTMLSpanElement>();
	let labelA = $state<HTMLSpanElement>();
	let labelB = $state<HTMLSpanElement>();

	// Runs once, on a new entry's first save. Never blocks writing and never
	// complains: no permission, no fix, no network → simply no place.
	async function autoLocate(id: string) {
		locating = true;
		try {
			const at = await currentPosition({ prompt: true });
			if (!at) return;
			const hit = await resolvePlace(at, allPlaces);
			if (place || locDismissed) return; // the writer picked one meanwhile
			const found = toPlace(hit, 'auto');
			if (destroyed) {
				// navigated away before the fix arrived — the final save already
				// ran, so write the place onto the stored entry directly
				const e = await getEntry(id);
				if (e && !e.deleted && !placeOf(e.metadata.location)) {
					await updateEntry(id, { metadata: { ...e.metadata, location: found } });
					queueSync();
				}
				return;
			}
			place = found;
			locAnnounce = `Location added: ${found.name}`;
			// panel open → the line's own entrance is the announcement
			if (!showMeta) pendingBeat = found.name;
		} finally {
			locating = false;
		}
	}

	// the button may still be on its way in — play once it exists
	$effect(() => {
		if (!pendingBeat || !ctxBtn) return;
		const name = pendingBeat;
		pendingBeat = null;
		void playBeat(name);
	});

	// The chevron drops out, a pin lands with a ping, and the label rolls to the
	// place's name — holds a beat — then everything rolls back to "Context".
	async function playBeat(name: string) {
		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return; // the panel says it
		beatLabel = name;
		await tick();
		if (!chevronEl || !pinEl || !ringEl || !labelBox || !labelA || !labelB) return;
		beatTl?.kill();
		const wA = labelA.offsetWidth;
		const wB = labelB.offsetWidth;
		const roll = { duration: 0.42, ease: 'power3.inOut' };
		gsap.set(labelBox, { width: wA });
		beatTl = gsap
			.timeline({ delay: 0.15, onComplete: resetBeat })
			.to(chevronEl, { scale: 0.2, rotate: -90, opacity: 0, duration: 0.18, ease: 'power2.in' })
			.fromTo(
				pinEl,
				{ y: -9, scale: 0.5, opacity: 0 },
				{ y: 0, scale: 1, opacity: 1, duration: 0.55, ease: 'back.out(3)' }
			)
			.fromTo(
				ringEl,
				{ scale: 0.4, opacity: 0.6 },
				{ scale: 2.8, opacity: 0, duration: 0.9, ease: 'power2.out' },
				'<0.3'
			)
			.to(labelBox, { width: wB, ...roll }, '<-0.1')
			.to(labelA, { yPercent: -110, opacity: 0, ...roll }, '<')
			.fromTo(labelB, { yPercent: 110, opacity: 0 }, { yPercent: 0, opacity: 1, ...roll }, '<')
			.addLabel('back', '+=1.8')
			.to(labelB, { yPercent: -110, opacity: 0, ...roll }, 'back')
			.fromTo(labelA, { yPercent: 110 }, { yPercent: 0, opacity: 1, ...roll }, 'back')
			.to(labelBox, { width: wA, ...roll }, 'back')
			.to(pinEl, { y: -4, scale: 0.6, opacity: 0, duration: 0.2, ease: 'power2.in' }, 'back+=0.1')
			.to(chevronEl, { scale: 1, rotate: 0, opacity: 1, duration: 0.35, ease: 'back.out(2)' }, '>-0.05');
	}

	function resetBeat() {
		beatTl?.kill();
		beatTl = null;
		const els = [chevronEl, pinEl, ringEl, labelBox, labelA, labelB].filter((el) => !!el);
		if (els.length) gsap.set(els, { clearProps: 'all' });
	}

	function toggleContext() {
		if (beatTl) resetBeat(); // the chevron's CSS rotation needs its transform back
		showMeta = !showMeta;
	}

	function toggleSummary() {
		meta.aiSummaryHidden = !meta.aiSummaryHidden;
		// autosave only runs in edit mode; persist directly when viewing
		if (readonly && entryId) void updateEntry(entryId, { metadata: meta });
	}
</script>

<svelte:window onkeydown={onWindowKeydown} />

<div
	class="composer"
	class:readonly
	class:letter={isLetter}
>
	<div class="details-row">
		{#if showContextBtn}
			<button
				type="button"
				class="meta-toggle"
				aria-expanded={showMeta}
				aria-controls="details-panel"
				bind:this={ctxBtn}
				onclick={toggleContext}
				in:gIn={{ y: -4, duration: 0.6, delay: ctxBtnDelay }}
				out:gOut={{ y: -4, duration: 0.16 }}
			>
				<span class="ctx-icon" aria-hidden="true">
					<svg
						bind:this={chevronEl}
						class="chevron"
						width="14"
						height="14"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2.4"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<polyline points="9 6 15 12 9 18" />
					</svg>
					<svg
						bind:this={pinEl}
						class="ctx-pin"
						width="14"
						height="14"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2.4"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<path d="M12 21s-7-6.2-7-11.5A7 7 0 0 1 19 9.5C19 14.8 12 21 12 21z" />
						<circle cx="12" cy="9.5" r="2.4" />
					</svg>
					<span bind:this={ringEl} class="ctx-ring"></span>
				</span>
				<span class="ctx-label" bind:this={labelBox}>
					<span class="ctx-label-a" bind:this={labelA}>Context</span>
					<span class="ctx-label-b" bind:this={labelB} aria-hidden="true">{beatLabel}</span>
				</span>
			</button>
		{/if}
		<span class="sr-only" aria-live="polite">{locAnnounce}</span>
	</div>

	<div id="details-panel" class="details-collapse" class:open={showMeta}>
		<div class="details-panel">
			{#if readonly}
				<!-- viewing: only surface fields that were actually filled in -->
				{#if meta.title?.trim()}
					<div class="title-row">
						<h1 class="title-input title-static">{meta.title.trim()}</h1>
					</div>
				{/if}
				{#if tags.length}
					<TagInput bind:tags suggestions={allTags} readonly placeholder="Add tags" />
				{/if}
				{#if place}
					<LocationInput bind:place readonly />
				{/if}
			{:else}
				<div class="title-row">
					<input
						class="title-input"
						bind:this={titleInput}
						bind:value={meta.title}
						onkeydown={onTitleKeydown}
						onfocus={() => (titleFocused = true)}
						onblur={() => (titleFocused = false)}
						placeholder="Untitled"
						spellcheck={spellcheckSettings.enabled}
					/>
				</div>
				<TagInput bind:tags suggestions={allTags} placeholder="Add tags" />
				<LocationInput
					bind:place
					known={allPlaces}
					{locating}
					onremove={() => (locDismissed = true)}
				/>
			{/if}

			{#if !readonly}
				{#if aiSettings.enabled && !meta.shared}
					<div class="ai-row">
						<button type="button" class="ai-suggest" onclick={suggest} disabled={aiBusy || !hasContent}>
							{#if aiBusy}Thinking…{:else}✦ Suggest{/if}
						</button>
						{#if aiError}<span class="ai-error">{aiError}</span>{/if}
					</div>

					{#if meta.aiEmotion || meta.aiSummary}
						<div class="ai-suggestion">
							{#if meta.aiEmotion}
								<div class="ai-moods">
									<span class="ai-mood" data-tone={meta.aiTone ?? 'neutral'}>
										<span class="mood-dot" aria-hidden="true"></span>
										<span class="ai-label">mood</span>{meta.aiEmotion}
										<button
											type="button"
											class="mood-remove"
											onclick={() => removeEmotion('primary')}
											aria-label="Remove {meta.aiEmotion} mood"
										>✕</button>
									</span>
									{#if meta.aiEmotion2}
										<span class="ai-mood secondary">
											{meta.aiEmotion2}
											<button
												type="button"
												class="mood-remove"
												onclick={() => removeEmotion('secondary')}
												aria-label="Remove {meta.aiEmotion2} mood"
											>✕</button>
										</span>
									{/if}
								</div>
							{/if}
							{#if meta.aiSummary}
								{#if meta.aiSummaryHidden}
									<button
										type="button"
										class="ai-summary-show"
										onclick={toggleSummary}
										in:gIn={{ y: -4, duration: 0.32 }}
									>
										✦ Show summary
									</button>
								{:else}
									<button
										type="button"
										class="ai-summary"
										onclick={toggleSummary}
										title="Hide summary"
										in:gIn={{ y: -4, duration: 0.32 }}
									>
										<span>{meta.aiSummary}</span>
										<span class="summary-remove" aria-hidden="true">✕</span>
									</button>
								{/if}
							{/if}
						</div>
					{/if}
				{/if}
			{:else if meta.aiEmotion || meta.aiSummary}
				<div class="ai-suggestion">
					{#if meta.aiEmotion}
						<div class="ai-moods">
							<span class="ai-mood" data-tone={meta.aiTone ?? 'neutral'}>
								<span class="mood-dot" aria-hidden="true"></span>
								<span class="ai-label">mood</span>{meta.aiEmotion}
							</span>
							{#if meta.aiEmotion2}
								<span class="ai-mood secondary">{meta.aiEmotion2}</span>
							{/if}
						</div>
					{/if}
					{#if meta.aiSummary}
						{#if meta.aiSummaryHidden}
							<button
								type="button"
								class="ai-summary-show"
								onclick={toggleSummary}
								in:gIn={{ y: -4, duration: 0.32 }}
							>
								✦ Show summary
							</button>
						{:else}
							<button
								type="button"
								class="ai-summary readonly"
								onclick={toggleSummary}
								title="Hide summary"
								in:gIn={{ y: -4, duration: 0.32 }}
							>
								<span>{meta.aiSummary}</span>
								<span class="summary-remove" aria-hidden="true">✕</span>
							</button>
						{/if}
					{/if}
				</div>
			{/if}
		</div>
	</div>

	<!-- double-click to edit has a keyboard equivalent: the E shortcut -->
	{#if isLetter && letterStats}
		<p class="letter-byline">
			Recap of {monthName(letterStats.month)}
			{letterStats.month.slice(0, 4)} · from {letterStats.entries}
			{letterStats.entries === 1 ? 'entry' : 'entries'}{#if createdAt}{' · written '}{new Date(
					createdAt
				).toLocaleDateString(undefined, { month: 'short', day: 'numeric' })}{/if}
		</p>
	{/if}
	{#if meta.shared?.removed}
		<p class="shared-removed" role="status">
			You’re no longer in this shared entry. This is the last version you saw; delete it whenever
			you like.
		</p>
	{/if}
	{#if composer.showMembers && shared && entryId}
		<SharedMembers
			{entryId}
			doc={shared.doc}
			title={meta.title}
			onClose={() => {
				composer.showMembers = false;
				// back to the text, caret and all, if you're writing
				if (!readonly) focusEditor();
			}}
		/>
	{/if}
	<section class="writing" bind:this={writingEl} ondblclick={onWritingDblClick} onclick={onLetterClick}>
		{#if ready}
			<Editor
				bind:editor
				{content}
				{collab}
				editable={!readonly}
				{placeholder}
				onChange={onEditorChange}
				tagVocabulary={allTags}
				entryTags={tags}
				onTag={addTagFromBody}
				onEscape={leaveEntry}
			/>
		{/if}
	</section>

	{#if ready && !readonly && dictation.supported && micSettings.enabled}
		<div class="dictation" class:active={dictation.status === 'recording'} in:gFade={{ duration: 1.1, delay: 0.7 }}>
			<button
				type="button"
				class="mic"
				class:recording={dictation.status === 'recording'}
				disabled={dictation.status === 'connecting'}
				onclick={() => dictation.toggle()}
				aria-label={dictation.status === 'recording' ? 'Stop dictation' : 'Start live dictation'}
				title={dictation.status === 'recording' ? 'Stop dictation' : 'Live dictation'}
			>
				{#if dictation.status === 'connecting'}
					<svg class="spin" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" aria-hidden="true">
						<path d="M21 12a9 9 0 1 1-6.2-8.6" />
					</svg>
				{:else}
					<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
						<rect x="9" y="2" width="6" height="12" rx="3" />
						<path d="M5 10a7 7 0 0 0 14 0" />
						<line x1="12" y1="19" x2="12" y2="22" />
					</svg>
				{/if}
			</button>
			{#if dictation.status === 'recording'}
				<span class="dictation-meta" aria-live="polite" in:gIn={{ x: -18, duration: 0.28 }}>{fmtElapsed(dictation.elapsed)}</span>
			{:else if dictation.status === 'connecting'}
				<span class="dictation-meta">Connecting…</span>
			{:else if dictation.status === 'error'}
				<span class="dictation-meta error">{dictation.error}</span>
			{/if}
		</div>
	{/if}
</div>

{#if hasContent}
	<div
		class="status-dock"
		aria-live="polite"
		in:gIn={{ y: 8, duration: 0.6, delay: dockDelay }}
		out:gFade={{ duration: 0.16 }}
	>
		<span class="word-count">
			<span class="sr-only">{wordCount} {wordCount === 1 ? 'word' : 'words'}</span>
			<span aria-hidden="true"><RollingNumber value={wordCount} /> {wordCount === 1 ? 'word' : 'words'}</span>
		</span>
		{#if (saving || savedAt) && !isLetter}
			<span class="save-line">{saving ? 'Saving…' : `Saved ${fmtTime(savedAt!)}`}</span>
		{/if}
	</div>
{/if}
