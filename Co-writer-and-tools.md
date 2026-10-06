# Co-writer and tools

The co-writer is Eventide Quill's chat surface, on the **Co-writer tab** of the Quill sidebar. You lead: type a direction, ask questions, paste a critique — the model responds, and anything it wants to *change* in your vault arrives as a proposal you approve or reject. Nothing the co-writer does reaches your notes unapproved (see [The approval queue](#the-approval-queue) below).

## Modes

The mode picker above the input switches how the model behaves:

- **Direct** — type a direction and the AI continues from your cursor; the continuation arrives as a diff you accept.
- **Discuss** — the AI responds with thoughts and analysis; the general-purpose chat.
- **Coach** — the AI helps you figure out what to do next, with a structured session (goals, summaries, next steps).
- **Fulfill** — sweeps every inline directive in the file and reviews the result as a diff.
- **Lorebook** — develop characters and lore entries with drafting tools. See [Lorebook](Lorebook).
- **Review** — discuss a review or critique and act on it with editable suggestions. See [Reviews and feedback queue](Reviews-and-feedback-queue).

> [!NOTE]
> Introduced in Quill 1.4.0.

The **Review** mode is the same engine the Review tab's follow-up discussion uses — you can paste an external critique (a beta reader's notes, for example) as your first message and then work through it with the model.

## Tools

With the default settings, the model can call tools mid-conversation — reading your vault, drafting edits, researching references — through your provider's native tool-calling API. The master switch is **"Co-writer tool use"** (Settings → Eventide Quill → Lorebook page, default on); turning it off removes every tool. The tiers:

| Tier | Tools | Gate |
| --- | --- | --- |
| Internal vault tools (14) | `manuscript_mentions`, `lore_siblings`, `vault_lookup`, `grep_notes`, `measure_folder`, `calculate_file_sizes`, `edit_note`, `delete_paragraph`, `add_world_rule`, `insert_note`, `append_to_note`, `revise_edit`, `refresh_dashboard`, `get_lore_image` | "Co-writer tool use" |
| Subagent spawners | `run_lorebook_batch`, `run_research` | registered for chat modes only |
| Network research | `fetch_url`, `wikipedia_lookup`, `wikipedia_page` | "Network tools" |
| Fandom | `fandom_lookup`, `fandom_page`, `fandom_image` | the Fandom rules — see [Privacy and network](Privacy-and-network) |
| Images | `fetch_image_url` (plus the Fandom/Wikipedia image tools) | "Image tools" |
| Memories | `save_memory`, `recall_memory`, `delete_memory` | "Memories" — see [Memories](Memories) |

The lorebook coach runs a slightly reduced internal set (it never advertises `manuscript_mentions`, `grep_notes`, or `refresh_dashboard`). One quirk of small local models is worth knowing: some write a tool call as plain text — `edit_note(old_text: …)` in the chat body — where it would never execute. Quill detects that and nudges the model once per response to re-issue the call properly, so you don't see raw syntax and nothing happening.

## The approval queue

This is the page that owns the rule every other feature defers to: **an edit is a proposal until you approve it.** When the model calls an editing tool — `edit_note`, `insert_note`, `append_to_note`, `revise_edit`, or `delete_paragraph` — Quill does not write to the note. Instead:

- The proposed change renders as an inline diff in the open editor (red removals, green additions) and as a review card anchored to the chat turn that produced it, with **Approve** and **Reject** actions (plus bulk **Approve all** / **Reject all**).
- Approving applies exactly the shown diff; rejecting discards it. Pending proposals persist in the review queue until you decide, start a new chat, or discard the conversation.
- Subagent-produced edits land in the same queue and review identically — a batch edit is never a backdoor.
- One deliberate exception: `add_world_rule` appends to the "World rules" setting immediately — that's a Quill settings entry, never one of your notes.

The same queue also carries lore-entry drafts and proposed image attachments from the lorebook coach ([Lorebook](Lorebook)) and the editor's suggested edits in review-discuss ([Reviews and feedback queue](Reviews-and-feedback-queue)).

## Vault context and guidance

Two toggles control what Quill feeds the model alongside your message. **"Vault context"** (Model behaviors → Co-writer) pulls in cross-document material — character notes, worldbuilding, outlines. **"Feed lore into co-writer"** (Lorebook page) adds relevant lore entries; how retrieval picks them and stays inside your context budget is owned by [Context management](Context-management).

You can also steer per-location with **"Inline directives"** (default on): a `<!-- quill: ... -->` HTML comment immediately before your cursor is parsed and handed to the co-writer as steering, and Fulfill mode applies every directive in the file at once. Manuscript frontmatter has a single `plotMap` slot pointing at a plot-map note, which rides along as structural context. In the input itself, `@` file mentions and `/` slash commands work as described on [Slash commands and mentions](Slash-commands-and-mentions).

## Subagents and research

For bulk work the model can spawn a **subagent** — a worker that runs in its own fresh context, seeing only its own task brief, never your chat history, so a long job can't bloat the conversation. Two kinds exist, spawned via tools:

- `run_lorebook_batch` — edits existing lore notes across a file list; its edits flow into the shared approval queue above.
- `run_research` — a read-only vault Q&A that returns a cited findings report; with the network tools on it can also compare your entries against external references.

Subagents are the same model on the same provider, run one at a time — the parent chat blocks while a subagent works, which is the honest cost on local hardware where inference is serialized anyway. Subagents can't spawn further subagents. Each appears as a status card ("Batch edit" or "Research", running/succeeded/failed) inline beneath the turn that spawned it, with a drill-down view of its internal conversation and a back button; the conversations themselves are ephemeral and are cleared on a new chat or a mode switch. Subagents are how long jobs stay affordable — the sizing and context mechanics are on [Context management](Context-management).

## Images in the chat

In Discuss, Coach, and Lorebook modes you can paste, drag, or paperclip images into the input — reference art, maps, photos. Limits: up to **4 images per message**, each under a **50 MB** raw size ceiling, and every image is downscaled to JPEG locally (longest side capped by "Image max dimension (px)", default 512) before anything is sent. Which model actually sees the pixels — your chat model, or a separate image model describing them in text — depends on your configured roles: see [Providers and local models](Providers-and-local-models).

## Transformations and voice presets

Outside the chat, selecting prose and right-clicking offers **Improve writing**, **Make longer**, **Make shorter**, **Change tone** (darker, lighter, more urgent, more lyrical, more detached), and **Custom instruction**. The rewrite streams in as an inline diff you accept or discard — same approval rule as everything else.

Generated prose is constrained by a fixed rule set: no em dashes, direct affirmation over "it's not X, it's Y" constructions, a banned-word list of AI-tell clichés, endings that carry momentum, emotion shown physically rather than named, varied sentence cadence, no filler adverbs, active voice — plus formatting rules (wiki-link handling, unbolded narrative, sparing italics, prose paragraphs). The **"Narrative voice"** dropdown adds a perspective rule set: Third Person Limited, Third Person Multiple, Third Person Omniscient, First Person, Second Person, or Custom (with a **"Custom narrative voice rules"** textarea). "Wiki link handling" controls whether rewrites may adapt `[[link|display text]]` display text or must preserve links byte-for-byte.

## Sessions

Co-writer conversations persist as files in your plugin data folder, not your vault. A snapshot is saved automatically when you start a new chat and when you quit Obsidian; the chat header's **Save snapshot** button saves on demand. **"Auto-save after each turn"** (Model behaviors → Co-writer, default off) additionally snapshots after every completed turn so a crash costs you nothing. **"Saved conversation limit"** (default 25; 0 keeps everything) prunes oldest-first; the **History** button lists saved sessions to reopen or delete.

Right-click any of your own messages for **"Rewind to here"**: it discards that message and everything after it *from the model's memory too* — not just the display — and pre-fills the input with the discarded text so you can edit and resend. One boundary: turns folded into a compaction summary can't be rewound, because they no longer exist as individual messages; the mechanics are on [Context management](Context-management).
