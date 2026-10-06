# Reviews and feedback queue

The Review tab is Eventide Quill's editorial floor: three AI-powered engines that read your manuscript like an editor would, a discussion mode that turns a report into actionable edits, and a queue that runs reviews unattended while you keep writing. Everything here sends text to the model you've configured — for local-model setups, that means it stays on your machine. Reports land in your vault as dated markdown, and no edit is ever applied without your approval.

## Three engines

The **Review type** picker switches between:

- **Editor feedback** — persona-driven prose review of the manuscripts you select.
- **Critical analysis** — targeted consistency checks with line references, over a selection, scene, or document.
- **Manuscript analysis** — full-manuscript structural diagnostics (the whole book, or a surrounding-chapters window).

All three accept a custom instruction to steer the pass ("focus on whether the protagonist's change of heart is earned"), and every report streams into the panel as it generates.

## Editorial review and personas

Five personas, each a different reader:

- **Developmental editor** — big picture: structure, pacing, tension arcs, plot logic, whether actions are earned.
- **Line editor** — sentence-level craft: word choice, rhythm, clarity, clunky or overwritten passages.
- **Beta reader** — first-time reader experience: what engages, what confuses, where attention drifts.
- **Coach** — what's working, the 2–3 areas that would benefit most, and concrete next steps.
- **Copy editor** — mechanics and grammar, *advisory only*. The first time this persona runs, Quill shows a one-time notice with its caveat: great novelists routinely break grammar conventions for voice and rhythm, and the persona surfaces possible reader distractions rather than enforcing correctness.

Manuscripts too large for one request are handled by chunked map-reduce — per-section passes merged into one cohesive report — and other oversize context is compacted automatically; the mechanics live in [Context management](Context-management).

## Critical analysis

Five modes, each with a narrow question: **Plot logic** (contradictions, impossible timelines, broken causal chains), **Character consistency** (actions and reactions vs. established behavior), **Continuity** (dropped threads, unresolved setup), **Voice drift** (POV slips, tense shifts, rhythm divergence), and **Lore consistency** (manuscript vs. your lorebook — see [Lorebook](Lorebook)).

Critical findings aren't just read off the open file: when tools are enabled, the analysis runs through a read-only tool loop, so the model can look things up in your vault — other chapters, lore notes — to verify a finding before reporting it. You see only the findings report, not the tool rounds. Relevant lore entries can also be fed to all three engines automatically via **Feed lore into review engines** (default on), configured on the Lorebook side.

## Whole-manuscript analysis

The manuscript engine runs structural diagnostics across the entire book, with ten modes: Scene taxonomy, Structural arc, Dialogue ecosystem, Character arc audit, Exposition density, Cliffhanger audit, Narrative distance — plus three big-picture modes that always take the full manuscript: Subplot tracking, Theme resonance, and Genre alignment.

A report needs the whole book's context, and the engine works down a strategy ladder: send the **full text** when it fits the context window; otherwise pick the **most relevant chunks via embeddings** (when a default embed model is configured); otherwise **compress** the manuscript chunk-by-chunk with the AI. A deterministic metrics line — word counts, pacing, dialogue balance, and the AI-tell density figure — accompanies the text either way, so the report can reason over numbers without re-counting. The compaction and embedding mechanics are covered in [Context management](Context-management).

## Discussing a report

> [!NOTE]
> Introduced in Quill 1.4.0.

A report is the start of a conversation, not a dead end. With **Proactive editor chat** on (default on), the follow-up discussion runs through the co-writer session **with editing tools enabled** — the editor can respond to "fix that" by proposing specific, reviewable inline-diff edits to any vault note, not just advisory prose. Every proposed edit still requires your explicit approval before it reaches the vault; the approval mechanics are the same as any co-writer edit and are described in [Co-writer and tools](Co-writer-and-tools).

Two ways in:

- **From a report.** After a report finishes on the Review tab (or via the **Discuss** button on a queued report, or the saved-report picker), the report becomes the first message of a discussion seeded with that engine's context. The session carries its engine label — editorial, critical, or manuscript — and a **World rules** field lets you describe how your setting works so proposed edits use the right vocabulary.
- **From the Co-writer tab.** Pick **Review** (✎) from the mode picker and paste any external review or critique — beta-reader notes, a rejection-with-feedback. Your first message *is* the review; there's no engine behind it.

The discussion takes over the co-writer session, and your prior chat is saved to History first. When you're done, start a new chat or restore a saved session from the History button.

## The feedback queue

The **Queue instead of running** toggle on the Review tab's Create sub-tab reroutes any review — editorial, critical, or manuscript — to run unattended instead of streaming live. Queue several and keep writing.

- Jobs run **single-slot, first-in-first-out** while Obsidian is open — one model call at a time, which is also what local inference servers want. With **Run queued jobs automatically** on (default on), the scheduler picks jobs up on its own; turn it off and jobs wait until you trigger one.
- **Manuscript jobs are isolated from live edits**: the resolved chapters, with their text, are captured at submit time. You can keep writing between submit and run without changing what the report reads.
- Cards show each job's status — Queued, Running, Complete, Failed, Cancelled — with Cancel, Delete, Open report, and Clear completed actions. A job interrupted by a restart resumes as Queued.
- History is capped by **Feedback queue limit** (default 20), with the oldest completed jobs removed first; queued and running jobs are never evicted.

The whole surface (and the queue handoff on Create) disappears when **Enable feedback queue** is off (default on).

## Saved reports

Every completed report — queued or interactive — is auto-saved to your vault as dated markdown under **Feedback report folder** (default `eventide-quill-reports`): `YYYY-MM-DD_HH-MM-SS_<label>.md`, suffixed `-1`, `-2` on same-second collisions, with `quill-*` frontmatter recording the engine, mode or persona, source, scope, and manuscript path. The vault note is the single canonical home of the report; the queue remembers only status and a pointer, so if you delete the note, the job's Open report action tells you the report is gone and to re-run to regenerate rather than pretending otherwise.

Auto-save is controlled by **Auto-save feedback reports** (default on). Off means **no report is written anywhere** — not even to hidden plugin data. The report stays in memory for the session only; that's deliberate, not an oversight: declining vault writes shouldn't silently redirect your prose into a sidecar.

One more dial applies to every engine: the response language. Setting it pins reviews, explanations, and discussion replies to your chosen language — see [Providers and local models](Providers-and-local-models). The one honest metrics line that rides along in manuscript reports is described in [AI-tell heuristics](AI-tell-heuristics).
