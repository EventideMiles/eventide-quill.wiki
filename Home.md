# Eventide Quill wiki

Eventide Quill is a feedback-first, novelist-focused writing assistant for Obsidian: a deterministic prose linter, AI editorial review, a typed lorebook, and a co-writer that reads your vault and proposes reviewable edits — built local-model first, so your manuscript stays on your machine unless you send it somewhere.

Setup, installation, and quick start live in the [README](https://github.com/EventideMiles/eventide-quill#readme) — this wiki covers feature deep-dives rather than setup steps.

## Pages

- **[Context management](Context-management)** — how Quill estimates and bounds what it sends to the model: automatic compaction, the deterministic fallback, long-manuscript handling, and matching the context window on local servers (llama.cpp, LM Studio, and other OpenAI-compatible endpoints).
- **[Attachment metadata](Attachment-metadata)** — scan the image attachments in your vault for embedded Exif, XMP, IPTC, C2PA content credentials, and PNG text chunks, then strip them losslessly (pixels and color profiles untouched) from the Lorebook tab's Hygiene view.
- **[AI-tell heuristics](AI-tell-heuristics)** — what Quill's deterministic stylistic-oddity signals look at (construction tells, tell-word density, sentence-opening variety), what they can never prove, and practical authorship hygiene for AI-assisted writers.

## Problems?

If something misbehaves, check the README first, then open an [issue on GitHub](https://github.com/EventideMiles/eventide-quill/issues).
