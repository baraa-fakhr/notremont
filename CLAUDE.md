# NOTREMONT — standing instructions

Read this at the start of every session and follow it.

## What this repo is

Everything Claude needs to write NOTREMONT video ads, static ads and native ads, and the rules it has learned from Baraa's feedback. It follows the same layout and workflow as the Estella repo (`baraa-fakhr/estella-gout`). Don't mix NOTREMONT research or rules with Estella's or Glinur's.

**Product:** The Ascent Duffel Bag, a monogram PU leather duffel in 9 colourways (see `product/The Ascent Duffel Bag - Product Info.md`). Who it's for and the problem it solves: not decided yet. Add them here once they are.

| Folder | What's in it |
|---|---|
| `product/` | Product page and landing page captures |
| `research/` | Market research, avatar and audience docs, hook research, winning-ad breakdowns |
| `quote-banks/` | VoC quote banks (raw customer language, with source IDs) |
| `mechanisms/` | UMP/UMS docs, one per mechanism. The locked one is marked `LOCKED` in its file name |
| `rules/` | `NOTREMONT Video Ad Rules.md`, the video rulebook built from Baraa's feedback (V-rules) |
| `scripts/` | One working doc per video ad, plus final scripts |
| `statics/` | `NOTREMONT Statics Rules.md` (S-rules) and `batches/` (one Brief & Quote Bank and one Log per batch, plus the batch index). `statics/scratch/` holds downloads and is never committed |
| `natives/` | `NOTREMONT Native Ad Rules.md` (N-rules), and one folder per native ad: the original winner, each version, and a `Test Plan.md` |
| `books/` | Reference notes. This repo is public, so no book PDFs or paid course material go here |
| `.claude/skills/` | The NOTREMONT workflow skills (to be added once the product and research are in) |

## Rules from feedback

- Before writing any video ad copy, read `rules/NOTREMONT Video Ad Rules.md` and check every draft against it. Do the same with the statics and native rulebooks for statics and natives.
- When Baraa gives feedback that applies beyond the one ad, save it as a new rule in the right rulebook, in the format at the top of that file, and commit it.
- A rule only comes from Baraa's feedback or a decision he locked. Claude's own suggestions aren't rules unless he confirms them.

## Static ads

- Next batch number is in `statics/batches/_Batch index.md`. Add a row when a batch starts and update it when it's done.

## Naming

- Every new ad: `{Execution ID}_{format}_{DDMM}`, e.g. `01-i1_SCROLL_0201`.

## Keeping the repo in sync

- **Start of every session:** pull the latest changes before reading anything.
- **Commit straight to main** (no branches or pull requests) whenever a rule is saved, a stage or beat is locked, or a doc changes. Use a short message saying what changed, e.g. `Rule V-01: hooks name the problem`. Push right after committing.
- **If a push fails because of a conflict,** pull, merge by hand keeping both sides' content (never drop a rule), and push again.
- **Never commit** passwords, API keys, videos or large images. Creatives live in Google Drive.
- **This repo is public.** Anyone can read it. Keep out private customer data, ad account numbers, and paid or copyrighted material (book PDFs, course frameworks).

## Presenting copy in chat

- Always give ad copy (natives, scripts, hooks, static copy) inside a fenced code block, so it has a copy button.
- Inside that block, put one blank line between every line: each new line starts after one empty line.

## File formats

- Prefer `.md` for anything Claude edits. Keep original PDFs and .rtf files next to their `.md` versions (in a private repo only).
- When reading a doc, use the `.md` version if one exists.
