# AI-tell heuristics

Eventide Quill ships a family of deterministic, local-only signals that surface *stylistic patterns common in machine-generated prose*. They run with zero AI cost and zero network access, alongside the prose linter and the manuscript dashboard. This page explains what each signal looks at, what it can and cannot tell you, and some practical hygiene habits for writing with AI assistance.

> [!NOTE]
> Introduced in Quill 2.3.0.

## What the heuristics flag

### Construction tells (linter rules)

Two informational linter rules join the existing AI-detection family (`ai-cliches`, `ai-em-dashes`, `ai-negation`, `ai-filler-adverbs`, `ai-hedging`, `ai-wrap-ups`):

- **Contrast patterns** (`ai-contrast`) flags contrast-frame constructions: "less X than Y", "not so much X as Y", and the em-dash self-correction "X — no, Y". These frames are one of the rhythm habits machine-drafted prose leans on when it wants to sound balanced.
- **Meta-narrative cues** (`ai-meta-cues`) flags stock interiority phrases — "in that moment", "she realized", "a beat of silence", "something in her shifted", and similar ready-made interiority. The list lives in the linter's word lists and is easy to extend.

Both rules are informational, exempt dialogue (characters may speak however they like), and are tuned for *density*: a single instance is often a perfectly deliberate stylistic choice.

### Tell-word density (dashboard)

The Manuscript dashboard shows an "AI-tell density" row: weighted hits per 1,000 words across the tell-word lists (clichés, filler adverbs, hedging, wrap-ups, meta-narrative cues) plus the purple-construction patterns the editing tools already police. Dialogue is excluded. Two honest counting choices are built in:

- Ordinary fiction words that happen to sit on the cliché list — "echo", "loom" — are counted at a quarter weight, so a single common word can't dominate the rate and imply machine authorship where a human wrote "the echo faded".
- The density figure on chapter and manuscript rows is a word-weighted mean, so a heavily-flagged flash chapter doesn't inflate a long clean manuscript's overall number.

The same figure is pre-computed into the metrics block Quill hands to the model during manuscript analysis, so review reports (interactive or queued) can reason over it without re-counting anything.

### Sentence-opening variety (dashboard, relative only)

Each chapter gets a distinct-skeleton ratio: how many sentences open with a unique combination of first-word class (pronoun, determiner, -ly adverb, participle, other) and length bucket. Quill only ever surfaces this as a *within-manuscript* observation — a footnote under the density row noting which chapter has the lowest sentence-opening variety in the manuscript. There are no absolute thresholds and no "AI-like" verdicts attached to it; uniform openings are sometimes exactly right for a scene, and a short chapter will naturally have a low ratio.

## What they cannot do

These heuristics flag stylistic patterns common in machine-generated prose. They cannot detect watermarks, cannot prove whether text is AI- or human-written, and any single flag can be a deliberate stylistic choice. Treat the density figure the way you treat readability grades: a comparative, within-manuscript signal — useful for noticing drift, meaningless as a verdict. A high number can mean heavy AI drafting, or a writer who genuinely loves "in that moment"; only you can tell the difference, because only you know how the text was made.

## Reading the signals

Because every number is comparative, the useful questions are all *relative*:

- **Is this chapter denser than my other chapters?** A chapter sitting well above the manuscript's own average is the natural place to re-read first — that's where phrasing drift usually concentrates.
- **Did it move after a heavy AI-assisted pass?** Refresh the dashboard before and after a co-writer session; a jump in density tells you the pass leaned on stock phrasing more than you might want.
- **Which chapter opens the same way over and over?** The sentence-opening-variety footnote points at it. That's an invitation to vary openings — not an accusation.

None of these readings require the AI-tell numbers to be "low" to mean good. Dialogue-heavy chapters read low because dialogue is exempt; a stylized, repetition-driven chapter can read high and still be entirely yours.

## Practical authorship hygiene

If keeping the work recognizably *yours* matters to you — for craft reasons, or because some publications ask about AI assistance — here are habits that genuinely help. None of them "scrub" a text or guarantee any outcome; they keep you in the loop and the prose diverse.

### Hands-on authorship

The writer-lead co-writer modes (discuss and coach) are built so your word choices dominate: you write, the model suggests, questions, or extends a draft you can edit before it goes anywhere. The more of the sentence-level wording you type yourself, the more the statistical texture of the prose is yours. Accepting whole paragraphs wholesale is where voice drift creeps in — approve the idea, then retype the sentence in your own words when it matters.

### Second opinions from a different model

Running a finished passage past a *different* model — for example a second local one via LM Studio or Ollama — adds statistical noise and genuinely diversifies the revision suggestions you receive. Each model has its own phrasing habits; alternating between them makes any single model's tics less likely to accumulate in your text. This is a diversity benefit, not a cloaking device.

### Own the ordering

AI collaboration can subtly influence sentence and passage ordering over time — suggestions arrive pre-sequenced, and it is easy to keep their shape without noticing. Periodically re-read a chapter and reorder sentences, beats, or whole scenes with your own judgment. No detector can fingerprint-proof ordering for you; deciding the sequence yourself is the only way it's genuinely yours.

### Model choice

Not every model or provider embeds hidden tracking in its output — some providers have stated they do not watermark, and models served from your own machine by your own inference server aren't watermarked at all, because there is no third party in the loop. Choosing where your model runs is a real lever; it just isn't the same lever as prose style, and none of Quill's signals measure it.

### File metadata is a separate axis

Prose style aside, image and document files themselves can carry embedded metadata (Exif, XMP, IPTC, C2PA content credentials, PNG text chunks, and similar). Quill's Lorebook hygiene view can scan for and strip those without touching pixels — see the [Attachment metadata](Attachment-metadata) page.

## Where the signals live

- **Linter rules:** settings → Eventide Quill → Linter → "AI detection" group — "Contrast patterns" and "Meta-narrative cues" toggles (both default on, and both respect the linter mode's AI gate: switch the mode to "Prose rules only" and they go quiet).
- **Dashboard:** Manuscript dashboard → "AI-tell density" section, with the sentence-opening-variety footnote beneath it.
- **Analysis prompt:** one honest metrics line, included automatically in every manuscript-analysis report (interactive or queued).

All three surfaces are deterministic: no AI calls, no network requests, and nothing about your manuscript leaves your machine because of them.
