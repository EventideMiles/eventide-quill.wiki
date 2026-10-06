# Privacy and network

Eventide Quill sends nothing anywhere on its own. The complete map is on this page; the same inventory is rendered in-app under **Settings → Eventide Quill → Welcome → "Privacy & network tools"**, with the master toggles next to it.

## The short version

- Your manuscript text reaches exactly one destination: the AI provider *you* configure, when *you* trigger an AI surface. Point Quill at a local model and your manuscript never leaves your machine.
- The only other outbound requests Quill can make are the eight research/image tools in the table below. Each sits behind a named settings toggle; the Fandom ones additionally require an allowlist entry.
- There is no telemetry, no analytics, no crash reporting, no update check, and no Quill server. Keys and settings stay on your machine.

## What never leaves

A large share of Quill runs entirely without AI or network, always:

- The prose linter and its rules, including the AI-tell signals (see [AI-tell heuristics](AI-tell-heuristics)).
- The manuscript dashboard: word counts, pacing, readability, the flow score, writing goals and streaks (see [Manuscript dashboard](Manuscript-dashboard)).
- Lorebook scanning — entries, coverage gaps, relationships, image galleries (see [Lorebook](Lorebook)).
- The attachment-metadata scan and strip (see [Attachment metadata](Attachment-metadata)).

There is no telemetry. The plugin makes no analytics, crash-reporting, or version-check calls — the only network code in the source is the provider layer and the tools in the table below, which you can verify the same way this page was written: by searching the source for its HTTP calls.

Your settings, API keys, and Quill's own sidecar files (saved co-writer sessions, the feedback queue, the Fandom cache, the writing-goals ledger) live inside your vault, under the plugin's hidden data folder (`.obsidian/plugins/eventide-quill/`) — never on a Quill server, because there isn't one. One corollary worth knowing: if your sync solution copies `.obsidian`, those files sync with it. Diagnostics are dev-build only: the "Enable debug logging" toggle exists solely in development builds (release builds strip the code entirely), and it logs to the developer console, never over the network.

## What can leave, and when

| Request | Goes to | Gate |
| --- | --- | --- |
| Chat, embeddings, image calls | Your configured provider endpoint | You trigger an AI surface (review, co-writer, transform, AI lint fix); the provider and model are yours to configure — see [Providers and local models](Providers-and-local-models) |
| `fetch_url` | Any web page the model (or you) specify | "Network tools" |
| `fandom_lookup` / `fandom_page` | A Fandom wiki API | Fandom reachable (below) |
| `fandom_image` | A Fandom wiki API | Fandom reachable **and** "Image tools" |
| `wikipedia_lookup` / `wikipedia_page` | `{lang}.wikipedia.org` (language from "Wikipedia language") | "Network tools" |
| `wikipedia_image` | `{lang}.wikipedia.org` + `upload.wikimedia.org` | "Network tools" **and** "Image tools" |
| `fetch_image_url` | Any image URL | "Image tools" |

Every tool row exists only while the **"Co-writer tool use"** master switch is on, and only the tools listed can produce a request — what the tools do is on [Co-writer and tools](Co-writer-and-tools). All the gating toggles default **on**, but the Fandom allowlist defaults **empty**, and an empty allowlist means Fandom never fires — so out of the box, `fetch_url`, the Wikipedia tools, and `fetch_image_url` can reach the web, and Fandom cannot. You restrict per tier rather than enabling per tier. MediaWiki-family requests are rate-limited locally (a minimum gap between calls per host), and if a site answers HTTP 429, Quill reads its `Retry-After` header and tells the model to wait rather than hammering.

## The network and image toggles

**"Network tools"** (Lorebook settings page, default on) gates `fetch_url` and both Wikipedia text tools, plus the *live* path of the Fandom tools. Turn it off and those tools stop answering entirely — the only web path that can remain is `fetch_image_url`, which follows the image toggle below, and any Fandom pages you already cached (next section).

**"Image tools"** (default on) gates `fetch_image_url` plus the two wiki image tools. Images fetched this way are downscaled before delivery, and the toggle has no effect unless a vision-capable chat model or a dedicated image model is configured. Note the cross-toggle cases in the table: `fandom_image` needs Fandom reachability *plus* image tools, and `wikipedia_image` needs *both* the network and image toggles — there is no cached path for Wikipedia.

Two related toggles stage content locally instead of sending anything, so they aren't rows in the table: **"Memories"** gates the tools that write memory markdown in your vault (see [Memories](Memories)), and **"Agent image attachments"** gates the coach's ability to *propose* image attachments — proposals land in the approval queue and only become files when you approve.

The toggles appear in two settings places, with slightly different labels: the Lorebook settings page is where they live permanently ("Co-writer tool use", "Network tools", "Fandom wikis", "Fandom page cache", "Image tools", "Wikipedia language"), and the Welcome page's "Privacy & network tools" section repeats the master switches ("Co-writer tools", "Network research tools", "Image tool") next to a plain-language inventory of what each outbound tool does. Either copy controls the same underlying setting.

## The Fandom cache

Fandom has its own consent structure, in three layers:

1. **Allowlist.** "Fandom wikis" takes comma-separated subdomains (`starwars, memory-alpha`). An empty list with **"Allow any wiki"** off — the defaults — means Fandom is disabled everywhere: no tools are registered at all. "Allow any wiki" lifts the restriction to every Fandom wiki; enabling it shows a warning, because the model then chooses its own sources.
2. **The cache.** With **"Fandom page cache"** on, lookups are saved locally and repeats skip the network. **"Sync fandom wiki cache"** bulk-downloads an allowlisted wiki (rate-limited, cancelable) so the material is available offline.
3. **Consent at sync time.** Once a wiki is cached, those pages answer locally *even with "Network tools" off* — populating the cache was the network act, and the toggle no longer hides data you already chose to store. A cache miss in that mode answers "not in cache" and never falls through to a live request. The **"Cached wikis"** rows show each wiki's size and last-sync time with a clear action; the cache itself lives in the plugin data folder described above, on your machine.

Wikipedia is deliberately not cached — every Wikipedia request needs the network toggle on.

## Keys, settings, and diagnostics

API keys go in each provider card (password-masked) and are stored in Obsidian's plugin settings on your machine; local providers need none. Nothing about your keys, settings, or manuscript is included in any outbound request except the ones the table above names. If a network tool misbehaves, the fastest check is this page's truth table against your toggles — and if something in the table looks wrong for a request you saw, please [open an issue](https://github.com/EventideMiles/eventide-quill/issues) with the tool name and the toggle states.

A note on method, since this page makes strong claims: they describe the source as it ships, and the "nothing else phones home" statement is a negative claim you can re-verify — every HTTP call in the plugin's source lives in the provider transport or the tools in the table, and a search of the source for its HTTP primitives finds nothing outside those files. If a future version adds a network path, it belongs in this table, and this page is the place to check for it.
