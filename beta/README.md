# Photo Report BETA (v1.3.1-beta, 2026-11-10)

Test copy of the app. **Link:** https://dsen-261021-1302.github.io/photo-report/beta/

The main app at `/photo-report/` is not changed by anything in this folder.

## What's new
- **Binder / manual pages** report type (CEO Battery Training Binder project).
  - Tab list from the Dynasty VRLA Complete Catalog Binder 41-6222 (ToC 41-6978, Rev 0/08/02, plus front matter). Forms Don marked missing on 2026-11-10 show crossed out.
  - **📷 Next page** keeps the tab and form and counts the page up. **📷 New document** starts at page 1.
  - Flags: Markup / handwriting, Poor print, Divider / tab, Back is blank.
  - Edge check: warns when paper touches a frame edge (page may be cut off).
  - Photo size: Standard (2000 px) or Full res (4000 px) for faint or tiny print.
  - Sends **HTML only** (every photo + report.json); Save PDF still available.
  - report.json adds `binder` and per-photo `tab`, `form`, `page`, `flags`, `width`, `height`, `quality.paper_at_edge_pct`.
- Opens offline after **3 seconds** of no network answer (weak signal).

## Kept separate from the main app
- Own photo storage (IndexedDB `sp-photo-report-beta`): beta reports never show in the main app and vice versa.
- Own offline cache (names start `beta-`); it never deletes the main app's cache.
- On first open, if the main app's offline handler served the beta page, the beta puts the main page back in the main cache.

Promote to main only when Don says so.

## v1.3.1-beta (2026-11-10)
- "This photo is" banner at the top of each binder photo: form, title, page, and the next document in the tab.
- New document now takes the next form in the tab automatically (button shows which one).
- Previous doc / Skip doc buttons move the current photo to the right document if a label slid.
- Tab list no longer strikes out forms missing from the first binder copy (the second copy is complete).
