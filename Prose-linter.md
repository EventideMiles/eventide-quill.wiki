# Prose linter

The prose linter is Eventide Quill's deterministic editor: a set of rules that scan your manuscript for the habits that make prose feel machine-stamped or first-draft — overlong sentences, stock phrasing, invisible characters, duplicated passages. It runs entirely on your machine with no AI calls and no network access, so you can lint a full manuscript as often as you like at zero cost. You'll find it in the **Linter tab** of the Quill sidebar, with every rule's toggle under **Settings → Eventide Quill → Linter**.

## What it checks

| Rule | What it flags | Severity | One-click fix | Skips dialogue |
| ---- | ------------- | -------- | ------------- | -------------- |
| Long sentences | Sentences over the word limit (default 40) | warning | — | no |
| Passive voice | "was/were/been/being" + past participle | info | — | no |
| Adverbs | -ly adverbs that prop up weak verbs | info | remove | yes |
| Qualifiers | Hedging words (very, really, quite) | warning | remove | yes |
| Repeated words | The same word 3+ times in one sentence | info | — | no |
| Echoes | The same two words starting 2+ sentences in one paragraph | info | — | no |
| Telling vs. showing | Direct emotion-naming ("he was angry") | warning | — | no |
| Dialogue tags | Non-"said"/"asked" tags used more than once | info | — | n/a¹ |
| Complex words | Words at or above the syllable limit (default 5) | info | — | yes |
| AI clichés | Overused words (tapestry, delve, realm…) | info | — | yes |
| Em dashes | Em dashes (—), which AI prose overuses | info | replace with period | yes |
| Negation patterns | "It's not X, it's Y" constructions | warning | — | yes |
| Contrast patterns | "less X than Y", "not so much X as Y", "X — no, Y" | info | — | yes |
| Meta-narrative cues | Stock interiority ("in that moment", "she realized") | info | — | yes |
| Filler adverbs | Strategy adverbs (quietly, deliberately, gently) | info | remove | yes |
| Hedging language | Might, could, perhaps, sort of | info | remove | yes |
| Wrap-up phrases | "in conclusion", "ultimately", "to summarize" | warning | remove | yes |
| Gremlins | Invisible Unicode format characters | warning | remove | no |
| Duplicate text | Consecutive paragraphs/passages with 70%+ word overlap | warning | — | no |
| Crutch words | Your personal overused-word list (see below) | warning | — | no |

¹ "Said" and "asked" are treated as invisible and never flagged; only a non-neutral tag used more than once is.

Two counting details worth knowing: the word-list rules (adverbs, qualifiers, the AI family) exempt anything inside quotation marks, because characters may speak however they like; and the adverb rules also exempt words directly after a dialogue tag, where an adverb legitimately describes delivery ("she said quietly"). The Duplicate text rule has no settings toggle — it always runs — and skips paragraphs under 40 characters so formatting lines and dialogue attribution don't false-positive.

## Modes

The **Linter mode** dropdown picks which rule families are active:

- **All rules** (default) — everything.
- **Prose rules only** — the craft rules (long sentences through complex words, plus crutch words). The AI-detection family goes quiet.
- **AI detection only** — just the AI-tell family. The craft rules go quiet.

Two rules ignore the mode entirely and answer only to their own toggles: **Gremlins** ("Invisible character detection") and **Duplicate text**, which has no toggle at all.

One rule ships off by default on purpose: **Passive voice**. Passive constructions are often a valid stylistic choice in fiction, so it starts disabled and you opt in.

## Where results appear

- **Gutter markers** in the editor, color-coded by severity (orange for warnings, cyan for info; the red error color exists in the palette but today's rules top out at warnings).
- **Tooltips** on hover or click, showing the rule's name, an explanation, and an example of the fix. A tooltip can be pinned so it stays while you work.
- **The Linter tab** panel, listing every finding with its line number — click to jump.
- **On save**, if you enable **Lint on save** (default off).

The editor re-lints as you type, debounced so it never keeps up with your keystrokes. Individual findings can be dismissed for the session; they reappear the next time the linter reactivates.

## Fixing

Seven rules ship deterministic quick fixes: qualifiers, adverbs, filler adverbs, hedging, wrap-up phrases (remove), em dashes (replace with a period), and gremlins (remove the invisible character). The fix also cleans up after itself — collapsing double spaces, doubled punctuation, and jammed words at the edit boundary.

For everything else (and for a smarter version of the above), each finding offers **Fix with AI** when **Enable AI-powered lint fixes** is on (default on). The modal sends the flagged line plus two lines of surrounding context to your default chat model, and the suggestion appears in the modal for your judgment — nothing touches the document until you apply it. Models answer in messy ways, so Quill untangles the response: it strips code fences and quotation marks, recognizes a `DELETE` answer, and if the model rewrote the whole line, it diffs that rewrite to extract only the changed span. Tune the requests with **Linter AI temperature** (0.0–2.0, default 0.3 — lower is more conservative) and **Linter AI max output tokens** (default 512).

### The AI-ism gate

Quill won't let its AI helpers introduce the tells it flags. When the AI proposes an edit through the co-writer or a review discussion's editing tools (`edit_note`, `insert_note`, `append_to_note`, `revise_edit`), the proposed text is checked against the same tell lists — em dashes, cliché words, purple constructions — and a tell-laden proposal is rejected with specific feedback. The model must rewrite before the edit ever reaches your review queue, so you never find yourself approving the exact patterns the linter just flagged. The approval flow itself is described in [Co-writer and tools](Co-writer-and-tools). (The one-shot Fix-with-AI suggestion doesn't need this gate — it lands in a modal for your judgment, not silently in the file.)

## Your own crutch words

The **Crutch words** group is yours. Add a comma-separated list of the words *you* overuse, and each word is flagged once its count across the whole document exceeds the **Crutch-word limit** (default 5) — every occurrence, so you can see each spot that needs attention. Detection is on by default but does nothing until you add words. The rule follows the linter mode's prose family: switch to "AI detection only" and it goes quiet.

## What the linter is not

It is not an authorship detector. The AI-detection family flags *stylistic patterns common in machine-generated prose* — heuristic signals where any single hit can be a perfectly deliberate choice, tuned for density rather than verdicts. Why the rules exist and how to read them honestly is the subject of [AI-tell heuristics](AI-tell-heuristics); this page is only the rule reference.

The linter also strips YAML frontmatter before scanning, so it never flags your metadata.
