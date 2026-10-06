# Manuscript dashboard

The Manuscript dashboard is Eventide Quill's deterministic instrument panel: word counts, pacing, dialogue balance, readability, a narrative-flow score, your snapshot history, and your writing goals. Every number is computed locally from your chapter files — no AI calls, no network, no cost — so refreshing it is free and nothing about your manuscript leaves your machine. Open it from the **Dashboard tab** of the Quill sidebar.

## What the dashboard shows

For each chapter (and the manuscript as a whole):

- **Words and sentences**, counted fresh on every refresh.
- **Pacing flags** — runs of uniformly short or uniformly long sentences, detected with a sliding window and merged into single highlighted ranges you can click through to.
- **Dialogue ratio** — how much of the chapter is dialogue versus narration. There is no "correct" ratio; the useful reading is which chapters sit far outside your own norm.
- **Character appearances** — which extracted characters appear where, so a protagonist who vanishes for three chapters is visible at a glance. Characters are picked up by Quill's local entity extraction — the same deterministic pass that feeds the Context tab — with no AI involved.

Chapter-level figures roll up to manuscript rows as word-weighted means, so a heavily-flagged flash chapter doesn't distort a long clean manuscript's overall numbers. Two related surfaces live here too: the **AI-tell density** row and its sentence-opening-variety footnote — what those mean and how (not) to read them is covered in [AI-tell heuristics](AI-tell-heuristics).

None of this computes in the background: the dashboard reads your chapters when you open the tab, when you refresh, and on the auto-refresh cadence below.

## Readability

The **Readability formula** setting picks which grade the dashboard displays. Five options:

- **Reweighted flesch** (default) — standard Flesch tends to over-score fiction, because dialogue-heavy passages produce short sentences with simple words. This variant adjusts the coefficients for fiction's narrative vocabulary, so a dialogue-sparse literary chapter and a banter-heavy scene compare more honestly.
- **Flesch-kincaid** — the textbook standard, reported as reading ease plus a grade level.
- **Automated readability index** — uses character counts instead of syllable guessing, so it sidesteps the heuristics English spelling forces on the other formulas.
- **Dale-chall** — scores against a familiar-word vocabulary list, flagging "difficult" words your readers likely do know. Grade bands top out at college level.
- **Custom composite** — a 0–100 fiction score blending the reweighted Flesch with a sentence-variety bonus and a dialogue-balance bonus, labeled very readable down to very complex.

Treat every grade as comparative — a chapter reading two grades above its neighbors is worth a re-read, but no formula understands your genre or your readers.

## The flow score

Each section and chapter also gets a deterministic **narrative-flow score** from 0 to 100, a composite of four ingredients: paragraph-length rhythm (35%), sentence-length variety (25%), a penalty for pacing-flag density (25%), and dialogue balance (15%). The label maps as: strong flow (80+), good flow (60–79), uneven (40–59), choppy (20–39), monotonous (below 20).

Read it the same way as everything else on this page: comparatively. A "choppy" action chapter may be exactly right; a plateau of "good flow" across twenty chapters may mean the rhythm never varies. The score describes the shape of the prose, never its quality — and since it's computed from the same ingredients the rest of the page shows (sentence and paragraph statistics, pacing flags, dialogue share), you can always see *why* a chapter scored the way it did.

## Snapshots and trends

Quill keeps a history of word-count snapshots per manuscript. With **Auto-snapshot on save** on (a Dashboard settings toggle, default off), every chapter save records a point; you can also snapshot manually from the dashboard. History is capped by **Max snapshots retained** (10–1000, default 100) with the oldest pruned first.

The trend line formats itself honestly in two regimes: snapshots spanning **less than a day** report "N words in 3h 20m across M snapshots" — extrapolating a sub-day sample to words-per-day inflates the figure absurdly — while a day or more of history reports the steady-state "**N words/day**". A series too degenerate to be meaningful (a single snapshot, or two taken in the same instant) hides the line entirely instead of showing a nonsense number. Snapshot history is stored in a `quill-data.json` file at the manuscript folder — inside your vault, so it travels with your vault's own sync, but never as readable notes.

## Writing goals and focus sessions

> [!NOTE]
> Introduced in Quill 2.0.0.

The goals card tracks your daily output with a per-day ledger derived from manuscript word-count deltas — net words added, observed as the dashboard refreshes, so deletions and rewrites aren't counted as progress.

- **Daily writing goal** (default 500, 0 disables) sets the target; the card shows today's words against it.
- **Streak** counts consecutive days meeting the goal, ending today. An in-progress day doesn't break the streak, and your **best streak** is kept alongside the current one.
- **Focus sessions** are a start/stop timer anchored to the manuscript's word count. If you stop typing for **Session idle timeout** minutes (default 20, 0 disables), the session auto-stops — and the credited duration excludes the idle tail, so a 40-minute session that went idle after 25 minutes credits 25. Stop manually any time.

Progress is observed at dashboard refresh, so today's number follows you as long as the tab is open (or auto-refresh is on) — open the dashboard after a writing stint and the words you added land in the ledger. Focus sessions additionally track your typing so the idle timer knows the difference between a thinking pause and a closed laptop.

The ledger persists in the plugin's own hidden data directory — not as vault notes — and it survives restarts.

## Presets and refresh

The dashboard's **Settings sub-tab** carries targets per manuscript: chapter word-count target, total manuscript target, and a target grade level. **Presets** fill these from common shapes — Short story, Novella, Short novel, Standard novel (the default: ~4,000 words per chapter, ~90,000 total, grade 8), Epic novel, and Web serial. The dashboard shows progress against each target with a plain-language status ("on target", "target met", "way below target"), which is a nudge, not a rule — a 6,000-word climax chapter is allowed.

**Auto-refresh interval** re-computes the dashboard every N minutes while the tab is active (default 10, 0 disables), so leaving it open during a writing session keeps counts and goals current without manual refreshing. The tab itself is removable via **Enable dashboard** (default on) in settings, for writers who want the linter and reviews without the numbers.

Two neighbors: coverage-gap detection for your typed lore entries lives in [Lorebook](Lorebook), and the AI-powered structural read of the whole manuscript (which reuses this page's metrics as its grounding) is described in [Reviews and feedback queue](Reviews-and-feedback-queue).
