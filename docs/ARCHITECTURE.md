# Architecture

How the plugin is built, what is stored where, and where it differs from the original spec (`branching-story-plugin-spec (1).md`). Keep this file current when structure or the data format changes.

## Idea in one paragraph

A story is a folder. Each turn (prompt + generated output) is one note with a `parent` link, so the story is a tree. Editing a prompt creates a sibling (a new *prompt version*), regenerating creates a sibling with the same prompt (a *regeneration*, `regen_of` set), continuing from any node starts or extends a *branch*. Everything else (children, "version 2 of 3", paths) is derived in memory from frontmatter and never written back. Creating a node writes exactly one new file, which is what keeps FolderSync conflicts away.

## Layout of code

```
src/core/      pure logic, no Obsidian imports, unit-tested
  ids.ts        node ids (YYMMDD-HHMM-xx), titles, wikilink <-> id
  yaml.ts       tiny YAML emitter for node frontmatter (parsing is Obsidian's)
  nodeDoc.ts    node note format: frontmatter fields, sections Prompt/Output/Reasoning/Summary/Keep in mind, parse/serialize, replaceSection
  tree.ts       NodeMeta + TreeIndex: parents, children, prompt versions, regenerations, paths, navigation, starred
  links.ts      wikilinks, link stripping, heading sections, frontmatter filtering, text of a linked note for the context
  storyDoc.ts   the story root note (_story.md): sections, lore property, per-story overrides, template
  context.ts    buildContext(): what is sent to the model, in order, with token estimate per part
  summary.ts    summary states (missing/valid/stale/locked/edited), summary prompt, compile-path text
  hash.ts       cyrb53 hash used for summary bookkeeping
  status.ts     displayStatus(): shows a long-stale "generating" node as "interrupted" (display only)
  reuse.ts      candidate prompts to reuse (continuations of other versions, other versions)
  cost.ts       cost formatting, path/story sums, per-model breakdown (pure)
  fragment.ts   fragment note format, file name, locating a passage in a node, tag prompt/reply parsing, .base file text
  modelChoice.ts  per-generation model/thinking override (applyOverride), models listed by the prompt window chip, favorite toggle
  tokens.ts     chars/4 token estimate
src/api/client.ts   OpenAI-compatible client: streaming via fetch with fallback to requestUrl, SSE parser, model list, error messages, reasoning/usage parsing
src/plugin/    everything that touches Obsidian
  main.ts       plugin class: events, settings load/save, per-device storage helpers, model validation, sidebar activation, status bar
  settings.ts   BSSettings, defaults, migration (settingsVersion), settings tab
  store.ts      StoryStore: keeps the TreeIndex in sync with the metadata cache; loads a node's frontmatter and sections
  generate.ts   GenerationController: loadStory(), prepare() (context + summaries), run() (create node, stream, write), failStale()
  summaries.ts  SummaryService: lazy, hash-checked summaries with progress/cancel
  commands.ts   command registration plus newNode/regenerate/editAndRegenerate flows
  actions.ts    navigation, star/label, compile path, copy prompt, reuse candidates, open in new tab
  menu.ts       "Story menu": every applicable action in one list (for mobile)
  modals.ts     prompt window (drafts, reuse buttons), name/confirm/choice/progress/text modals
  navbar.ts     navigation bar: CodeMirror block widget (editor) + post-processor (reading view)
  cost.ts       story cost from the index and fragment notes; the cost window
  fragments.ts  selection tracker, save fragment (write note, then tag), open the Bases tables
  headerActions.ts  header buttons (phone gets a short set)
  sidebar.ts    sidebar view: path, continuations, bookmarks
  diagnostics.ts    "Test connection" report
tests/          vitest; tests/stubs/obsidian.ts stands in for the Obsidian package (vitest.config.ts aliases it)
scripts/        install-test.mjs, fake-llm.mjs, seed-test-story.mjs
.github/workflows/release.yml   tag -> build -> release assets for BRAT
```

## Data on disk

```
Stories/<Story name>/
  _story.md        root note
  nodes/<id> <title>.md
  Compiled/        output of "Compile path to note"
  Fragments/       saved passages, one note each, plus Fragments.base (table of this folder)
<stories folder>/All fragments.base   table of every note with type: fragment
```

**Fragment note**: properties `type: fragment`, `story`, `source` (wikilink to the node, so the node's backlinks list its fragments), `section` (`prompt` or `output`, left out when the passage was not found in the node's text, e.g. selected in Reading view), `created`, `tags`, `tag_cost` (what tagging it cost), `comment` (typed by the author, may be edited in the table), `text` (the passage; a property because a Bases table cannot show a note's body); the body is empty and free for the author. Notes saved by 0.4.0 had the passage in the body; the "Update saved fragments and tables" action moves it (`textToMigrate`). Table files are written once and never overwritten except by that action. Fragments have no `id`/`parent`, so the story index ignores them. The node itself is never modified. Tags are written after the note exists (a model call that can fail), and only if `tags` is still empty.

**Node id**: `YYMMDD-HHMM-xx` (local time, two random base-36 chars), permanent, equal to the file-name prefix; the title part may be renamed freely. `parent` is a quoted wikilink; the id is read from its text, so renames never break the tree.

**Node frontmatter**: `id`, `parent`, `regen_of`, `created` (local `YYYY-MM-DDTHH:mm:ss`), `status` (`generating` | `done` | `failed` | `stopped`), `provider`, `model`, `settings` {temperature, max_tokens, top_p}, `usage` {input_tokens, output_tokens, reasoning_tokens, cost}, `summary_cost` (running sum of what this node's summary calls cost), `summary_hash` (hash of the Output the summary was written from), `summary_check` (hash of the summary text as the plugin wrote it, to notice hand edits), `summary_locked`, `starred`, `label`, `error`.

**Node body**: `## Prompt`, `## Output`, optional reasoning callout `> [!note]- Reasoning`, `## Summary`, `## Keep in mind`. Sections are found by exact heading; generated text that imitates a heading is defanged on write.

**Story root `_story.md`**: sections `## System prompt`, `## Lore`, `## Pinned details`, `## Style sample`; property `lore:` (list of links); optional overrides `provider`, `model`, `temperature`, `max_tokens`, `top_p`, `recent_turns`, and `style_position` (`end` default, `before-log`, `start`). The new-story template has the Style sample heading with nothing under it (anything under a heading is sent, so no placeholder text there).

**Context sent for a new node** (`core/context.ts`): system prompt, lore (text plus linked notes), pinned details, reference notes (links from the last N prompts and from every ancestor's "Keep in mind"), keep-in-mind lists of all ancestors, story so far (summaries of turns older than N), style sample (own `<style_sample>` block: a fixed one-line instruction, then the section's text without link names, then the body of each linked note without properties; a `[[Note#Heading]]` link sends that section without its heading line; by default `end`: inside the final user message, before the new prompt, i.e. after the recent turns, because a system message in the middle of a chat is not understood by every model; `before-log`: last in the system message; `start`: right after the system prompt; its own line in the preview), the last N turns as user/assistant pairs, the new prompt. Links are replaced by plain names in everything the model sees. Linked notes are sent with their frontmatter (setting) minus ignored keys; a `[[Note#Heading]]` link sends only that section. `recent_turns` 0 means send everything (no summaries).

**Summaries**: made lazily before generating a child; only turns outside the recent window; hand-edited or locked summaries are never overwritten; discarded regenerations never cost a call.

**Per-device state** (`app.saveLocalStorage`, never synced): last active node per story, LM Studio base URL, running generations, copied prompt, unsent prompt drafts. **Plugin settings** (`data.json`) are per device too because the author does not sync `.obsidian`; the OpenRouter key is entered on each device (Obsidian secret storage when available).

## Deviations from the original spec

| Spec | Now | Why |
| --- | --- | --- |
| Statuses `generating/done/failed` | plus `stopped` (cancelled, partial text kept); `interrupted` is shown, never stored | Stop must keep text; late syncs |
| Any stale `generating` node is marked failed on load | only the device that started it marks it failed | A late sync could overwrite finished text |
| Last active node in the root note | per-device local storage | FolderSync conflicts |
| Linked notes: text only (unspecified) | frontmatter included, toggle + ignore list | Character profiles keep details there |
| Lore only via root note | also `[[links]]` in prompts and "Keep in mind", with the N-recent-turns rule | Author's workflow |
| No `summary_check` | added | Detect hand-edited summaries |
| Import from the author's DeepSeek export (stage 2) | dropped | Not needed |
| Header buttons in stage 2, mobile in stage 1 | header buttons in stage 1, mobile in stage 2 | Author's decision |
| (not in spec) | navigation bar, header buttons, story menu, phone layout, connection test, streaming Auto/Off, prompt drafts, copy prompt, reuse prompts, open in new tab, per-device LM Studio address | Found necessary through use |
| Reasoning on/off setting | the toggle means "ask OpenRouter for reasoning and keep it"; off sends nothing and discards reasoning text; `reasoning_tokens` recorded | Models differ; cost transparency |

Not built yet from the spec: second summary tier, Canvas view. "Regenerate with model" is covered by the model chip in the Edit prompt window (plain Regenerate deliberately has no picker). Other plans are in `docs/future-ideas.md`.

## Technical notes worth knowing

- **Navigation bar**: in the editor it is a CodeMirror 6 block widget placed right after the frontmatter (a `StateField`, refreshed by a `StateEffect` when the index changes); in reading view a markdown post-processor puts it into the first rendered section (the properties block is a section too, starting at line 0, so compare `lineStart` with the first content line). Layout styles are also set inline with `!important`.
- **Model and thinking per generation**: `GenerateParams.override` ({provider, model, reasoning}) is applied on top of the story's effective config by `applyOverride` in `GenerationController.run()` and `prepare()`. Summaries still use the story's config (`data.config`), so a one-off expensive model does not write them. `PromptModal` takes `opts.generation` (starting values) and exposes `override` after it closes; `commands.ts` passes it on. Plain Regenerate passes the provider and model from the replaced node's frontmatter as the override. Favorites (`settings.favorites[provider]`) are the "starred" models; the picker's star button (`ChoiceModal`'s optional `star` argument) toggles them and saves settings.
- **Selections**: `SelectionTracker` (`fragments.ts`) listens to `selectionchange` and keeps the last non-empty selection of the active note for 2 minutes. In the editor the selection is the Markdown source (`editor.getSelection()`), in Reading view the rendered text (DOM selection inside the view). Opening the Story menu or tapping a header button can clear the live selection on a phone, hence the memory. The editor-menu entry uses the editor's own selection. Tagging uses a non-streaming call like summaries; its model is the generation model or `settings.fragments` model.
- **Header buttons**: `view.addAction` per MarkdownView, set up again when the view's file changes kind (node, story root, other). Obsidian keeps these buttons after a plugin reload, so `HeaderActions.destroy()` runs on unload.
- **Streaming**: `fetch` streaming where allowed; on a TypeError (CORS, mixed content on mobile) the request is repeated through `requestUrl` without streaming. The setting `streaming: off` forces the plain path; Stop then answers at once and ignores the late reply. Summaries never stream.
- **Summaries and reasoning**: summary requests set `noReasoning` (OpenRouter `reasoning.effort: "none"`); `chatCompletion` retries without it on a 400 that mentions reasoning.
- **Index**: built from the metadata cache on layout ready and once on the first `resolved` event, then updated per file (`changed`, `deleted`, `rename`); listeners are only told when something really changed.
- **Taps right after a menu**: on touch screens the end of the tap that picked a menu item can hit what appears below it. `markTransition()` / `inTransition()` in `main.ts` ignore sidebar-row and navigation-button clicks for 0.7 s after a menu, ribbon or command opened something.
- **Tests**: `vitest`; Obsidian is replaced by `tests/stubs/obsidian.ts`; the sidebar test runs in jsdom with small DOM helper polyfills. The UI itself (editor widget, header buttons, modals on Android) can only be checked by the author on real devices.

## What has been confirmed by the author on real devices

Reported working by the author: generation, regeneration, summaries and editing them, header buttons, navigation bar, BRAT installation and updates on PC and Android; the sidebar on PC after the 0.3.3 fix (the phone update was still to be confirmed); reusing prompts in the PC test vault; prompt drafts after 0.3.1. OpenRouter is the tested provider. LM Studio is untested on a real server (the author keeps it as a backup; the reasoning field name for LM Studio is unconfirmed).
