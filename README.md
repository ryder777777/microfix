# MicroFix

Free, in-browser checks for the three things that quietly break catalogs and subtitle files.
**Nothing you paste leaves your browser** — no upload, no signup, no tracking.

**Live:** https://ryder777777.github.io/microfix/

## What it does

### 1. GTIN / UPC / EAN validator
Paste one code per line. It checks the length (8 / 12 / 13 / 14) and the mod-10 check digit,
and when a code fails it tells you the **corrected** code to try. This catches the
swapped-digit typos that make a scanner reject a perfectly good barcode.

### 2. Duplicate SKU finder
Normalises case, spaces, dashes, underscores and leading zeros, then groups the rows that are
the same product written twice — the usual result of merging a supplier feed with your own shop
export. It reports which lines to delete.

### 3. SRT / WebVTT timing checker
Parses the cues and reports: end-before-start, zero-length cues, overlapping cues, gaps over
five seconds, and cues above 25 characters/second (the usual readability ceiling).

## Guarantees

- Runs entirely client-side. Open the page with the network disconnected and it still works.
- Deterministic rules, no model in the path: the same input always produces the same output.
- The free tools stay free.

## Paid work

If the set is too big to paste — a 5,000+ row supplier feed, a recurring weekly sweep, or a
batch of hundreds of subtitle files — the same rules are run across the full set and you get a
row-level report:

- **$54** — one catalog pass, same day
- **$29/month** — weekly monitor
- **$40** — subtitle batch, up to 200 files

Email `sahilridder@gmail.com` with the file or a link.

## Local use

It is one file. Download `index.html` and open it — that is the whole app.

MIT licensed.
