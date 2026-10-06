# Attachment metadata

Eventide Quill can scan the image attachments in your vault for hidden embedded metadata and strip it out without touching the image itself. You'll find it under the **Lorebook tab → Hygiene** sub-tab. Nothing runs in the background — the scan happens only when you click the button, and nothing is modified until you confirm it.

> [!NOTE]
> Introduced in Quill 2.3.0.

## Why it matters

Writers ship manuscripts, share reference packs, and post art publicly. A character reference photo pulled from a camera roll can carry the GPS coordinates of where it was taken; a PNG exported from an editor can carry your name, the software version, and edit history. If you distribute vault excerpts, share attachment folders, or publish images from your worldbuilding, that metadata travels with them. The Hygiene view lets you see exactly what's embedded and remove it in place, without re-exporting anything by hand.

## What images carry

Photos and exported graphics often arrive with more than pixels. Depending on the file format and the software that saved them, an attachment can embed:

- **Exif metadata** (JPEG, and PNG's `eXIf` chunk) — camera model, lens, exposure settings, timestamps, and sometimes GPS coordinates of where the photo was taken. Screenshots and editor exports can carry the software name and the machine's local paths.
- **XMP packets** (Adobe's metadata format) — editing history, ratings, captions, and workflow tags.
- **C2PA content credentials** — provenance manifests (the "is this AI-generated or camera-original" labels) stored as JUMBF boxes. Quill flags these distinctly so you can decide whether you want to keep the provenance chain; stripping them removes that record.
- **IPTC / Photoshop blocks** — caption, credit, and publication metadata stored by Adobe software.
- **PNG text chunks** — arbitrary key/value text (`Comment`, `Author`, `Description`, …) plus compressed and international-text variants, and a last-modified timestamp chunk.
- **Comments** — free-text notes inside JPEG files.

## What the scanner does

Click **Scan attachments** and Quill inventories every image attachment in the vault (png/jpg/jpeg are checked; other formats like webp and gif are counted but reported as not-yet-checked). Each readable file gets a byte-level walk:

- Flagged files are listed with one chip per finding, showing the metadata kind and how many bytes it occupies. C2PA findings are visually distinct. Hover a chip for a plain-language detail line — for PNG text chunks, the embedded key names (like `Comment` or `Author`) are decoded so you can see *what* was written, not just that something was.
- Clean files collapse into a single "N attachments clean" line.
- Files larger than 50 MB are skipped with a visible note rather than read into memory.
- Files that fail to read show the error on their card.

A count badge on the Hygiene sub-tab shows how many files are still flagged after the most recent scan, and the hint line remembers when you last scanned.

## What Strip does

Stripping removes the metadata blocks listed above and rewrites the file with everything else **byte-for-byte identical**:

- Image pixels are untouched — the picture looks exactly the same.
- Critical image data (sizes, palettes, quantization tables, Huffman tables, the compressed scan) is copied verbatim.
- **ICC color profiles are never removed.** They're reported if present, but stripping preserves them, so colors don't shift after a strip.
- JPEG entropy-coded data after the SOS marker is never read or rewritten.

Stripping is offered per file, or in bulk via **Strip all flagged**. Because a rewrite bypasses Obsidian's file recovery, every strip — including the bulk one — asks for confirmation first, naming the file and the bytes it's about to remove. After a strip, Quill re-inspects the file from disk and updates its row, so a "clean" verdict reflects the actual rewritten bytes. This is a true one-way operation: keep your own backup if the metadata itself matters to you (for C2PA provenance in particular, stripping is the point).

## Malformed files are left alone

If an attachment is truncated or structurally broken — a failed download, a partially synced file — the scanner refuses to touch it rather than risk making it worse. Broken files show no findings and strip as a no-op; they are never partially rewritten.

## Honest scope

This tool targets **files you added to the vault yourself** — reference photos, downloaded art, camera imports. It does **not** mean your AI workflow is leaking metadata: every image that passes through Quill's AI surfaces (pasted into the co-writer, returned by a tool, attached to a lore entry) is re-encoded through the browser's canvas on arrival, and that re-encode already drops all embedded metadata.

Notes are never touched: the scanner reads binary image attachments only — no markdown, no frontmatter, no `.obsidian` config. There are no settings to configure; the surface exists only when you open it.

## Limitations

- Only png/jpg/jpeg are parsed today. WebP, GIF, and BMP attachments are inventoried and counted, but reported as not-yet-checked rather than silently ignored.
- Files over 50 MB are never read — strip them through an external tool if needed.
- Stripping is all-or-nothing per file: you can't cherry-pick individual Exif fields (keep the timestamp, drop the GPS). If you need field-level control, use a dedicated Exif editor, then let the Hygiene scan confirm the result.

