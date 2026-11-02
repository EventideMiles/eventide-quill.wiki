# Eventide Quill wiki

Eventide Quill is a feedback-first, novelist-focused writing assistant for Obsidian: a deterministic prose linter, AI editorial review, a typed lorebook, and a co-writer that reads your vault and proposes reviewable edits — built local-model first, so your manuscript stays on your machine unless you send it somewhere.

Setup, installation, and quick start live in the [README](https://github.com/EventideMiles/eventide-quill#readme) — this wiki covers feature deep-dives rather than setup steps.

## Pages

**Foundations**

- **[Providers and local models](Providers-and-local-models)** — the four provider types, model roles, and default models: point Quill at LM Studio or Ollama and every request stays on your machine, with Anthropic, Gemini, and other cloud endpoints there if you want them.
- **[Context management](Context-management)** — how Quill estimates and bounds what it sends to the model: automatic compaction, the deterministic fallback, long-manuscript handling, and matching the context window on local servers (llama.cpp, LM Studio, and other OpenAI-compatible endpoints).
- **[Privacy and network](Privacy-and-network)** — the complete map of what never leaves your machine, the only outbound requests the plugin can make and the toggles that gate each one, and how to verify it in the source.
- **[Portability](Portability)** — back up and restore the plugin's own state (settings, saved conversations, queue jobs) as a single JSON bundle that moves between machines and vaults and never touches your notes.

**Craft tools**

- **[Prose linter](Prose-linter)** — the deterministic rule set that scans your manuscript for machine-stamped or first-draft habits: overlong sentences, stock phrasing, invisible characters, and more, with modes, one-click fixes, and your own crutch-word list.
- **[AI-tell heuristics](AI-tell-heuristics)** — what Quill's deterministic stylistic-oddity signals look at (construction tells, tell-word density, sentence-opening variety), what they can never prove, and practical authorship hygiene for AI-assisted writers.
- **[Manuscript dashboard](Manuscript-dashboard)** — word counts, pacing, dialogue balance, readability, a narrative-flow score, snapshot trends, and writing goals, all computed locally from your chapter files with no AI calls.

**AI surfaces**

- **[Co-writer and tools](Co-writer-and-tools)** — the chat surface where you lead: modes, tool-calling tiers, the approval queue every proposed edit flows through, subagents, and images in chat.
- **[Reviews and feedback queue](Reviews-and-feedback-queue)** — three AI engines that read your manuscript like an editor would, a discussion mode that turns a report into reviewable edits, and a queue that runs reviews unattended while you keep writing.
- **[Slash commands and mentions](Slash-commands-and-mentions)** — the two deterministic input layers, reusable slash commands and @-file mentions, plus the ± context list — pure text mechanics with no AI calls.

**World and memory**

- **[Lorebook](Lorebook)** — a typed worldbuilding index of ordinary Markdown notes: coverage gaps, a relationship map, the lorebook coach, entry images, and Fandom/Wikipedia canon research.
- **[Memories](Memories)** — durable facts the AI learns about you and your manuscript, saved as plain Markdown in your vault that you can read, edit, or delete.
- **[Attachment metadata](Attachment-metadata)** — scan the image attachments in your vault for embedded Exif, XMP, IPTC, C2PA content credentials, and PNG text chunks, then strip them losslessly (pixels and color profiles untouched) from the Lorebook tab's Hygiene view.

## Sidebar width

On desktop, Quill remembers the width you drag the right sidebar (where the Quill panel lives) to and restores it: if the sidebar's width resets on its own — for example after switching focus back to the editor — Quill puts your width back, and the remembered width survives a restart. Deliberate drags and window resizes are always treated as your choice, and mobile is unaffected (there the sidebar is a full-width overlay). If you're debugging a width jump, turn on **Debug logging** in Quill's settings and look for `[quill] sidebar width ...` lines describing each transition.

## Problems?

If something misbehaves, check the README first, then open an [issue on GitHub](https://github.com/EventideMiles/eventide-quill/issues).
