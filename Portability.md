# Portability

Eventide Quill keeps its own state — settings, saved conversations, queue jobs — inside Obsidian's plugin data folder, which never syncs with your vault. Two command-palette commands move that state between machines and vaults: **"Quill: Export plugin data (backup)"** and **"Quill: Import plugin data (restore)"**.

Your manuscripts are never at risk: a backup only ever touches Quill's own plugin data, never your notes.

## What a backup contains

The export is a single JSON file built from a fixed allowlist of plugin-data roots — nothing else is ever included:

| Root | What it is |
| --- | --- |
| `data.json` | All settings, including provider API keys |
| `co-writer-sessions/` | Saved co-writer chats — see [Co-writer and tools](Co-writer-and-tools) |
| `feedback-queue/` | Queue jobs (status + snapshots; the reports themselves live in the vault) — see [Reviews and feedback queue](Reviews-and-feedback-queue) |
| `dashboards/` | Reserved in the bundle format; per-manuscript dashboard data actually lives in your vault (below) |
| `fandom-cache/` | Cached Fandom pages — see [Lorebook](Lorebook) |
| `writing-goals.json` | Daily goal ledger, streaks, focus sessions — see [Manuscript dashboard](Manuscript-dashboard) |

The bundle stamps a schema version, an export timestamp, and the plugin id, so an import can reject files that aren't Quill backups or were made by a different plugin. Roots that don't exist on disk are simply absent from the bundle, and a fresh install with nothing to export produces a valid, empty bundle. Files that can't be read during export are skipped rather than failing the whole backup. There are no settings for any of this — just the two commands.

## What it deliberately leaves out

- **Plugin code.** `main.js`, `manifest.json`, and `styles.css` are never bundled — install or update the plugin the normal way, then restore your data on top.
- **Your vault.** Notes, manuscripts, the per-manuscript dashboard files (`quill-data.json` next to each manuscript), the embedding caches (one `quill-embeddings.json` per indexed folder), and archived feedback reports all live **in the vault itself**. They travel with your vault's own sync or backup automatically and are not duplicated in the bundle — which also means a restored bundle alone is not a whole-library backup.

## Exporting

Run **"Quill: Export plugin data (backup)"**, pick a destination (default name `eventide-quill-backup.json`), and the bundle is written into your vault as readable, pretty-printed JSON. Overwriting an existing file asks for confirmation first. The success Notice carries the one caveat that matters: **the backup contains API keys in plaintext** — store it as carefully as you would a password.

## Importing

Run **"Quill: Import plugin data (restore)"**, point it at a backup file, and Quill validates it — shape, schema version, plugin id — before showing a confirmation that spells out the cost: **this overwrites the plugin data the bundle covers, and cannot be undone**; export first if unsure.

Import is overwrite-per-file, not a wipe: each file in the bundle replaces its counterpart (missing parent folders are created), and anything on disk the bundle doesn't mention is left alone. Afterwards Quill reloads your settings and provider connections immediately; a Notice reminds you to reload the plugin (disable + enable, or restart Obsidian) so saved conversations and the queue appear.

Bundles are treated as untrusted input. Entries with absolute paths, `..` path traversal, or empty paths are refused, and non-string entries are skipped rather than written — a crafted backup cannot write outside the plugin data folder. These checks (and the export/import round-trip) are covered by the plugin's own test suite.

## When to use it

Moving to a new machine, copying your setup into a second vault, or snapshotting before an experiment you might want to undo. Restore into the same plugin version where practical: the schema version check rejects bundles from incompatible formats rather than half-applying them.

A typical vault-copy workflow: copy or sync the vault folder itself (notes, manuscripts, embedding caches, dashboard files come along on their own), then export on the old machine and import the bundle in the new vault to carry the settings and sidecar state across.

## Problems?

- For installation and setup, see the [README](https://github.com/EventideMiles/eventide-quill#readme).
- If an import rejects a file you believe is valid, open an [issue](https://github.com/EventideMiles/eventide-quill/issues) and include the file's `schemaVersion` and `pluginId` values — not the file itself, since it contains your keys.
