# Work history

Newest first. Add an entry every time the site changes.

---

## 2026-12-03: Merged the whole site into one file

**Why:** to deploy and update by uploading a single file to Vercel.

**What changed**
- The 5 pages (`index`, `about`, `contact`, `useful-info`, `404`) are now one `index.html`.
  - One shared header and footer instead of five copies.
  - Each page is a `<main data-page="...">` block. A small script shows the right one based on the address
    (`/#/about`, `/#/contact`, `/#/useful-info`; unknown → 404 page).
  - The browser-tab title, the Google description and the highlighted menu item change with the page.
- `styles.css`, `site.js` and `embla-carousel.umd.js` are now inside the file.
- The services pop-up text moved to an easy-to-find `SITE_SERVICES` block (section 6), one field per line.
- Images are embedded as base64 at the bottom of the file (section 9).
  - `as-logo-wide-v6.png` shrunk from 2048px/422KB to 640px/54KB (it displays at ~224px).
  - Favicon shrunk to 192px. The other logo and the two portraits are unchanged.
  - `favicon.png` and `as-logo.png` were the same image.
- Removed `vercel.json` (the clean-URL setting isn't needed for a single file).
- Final file size: ~680KB.

**Checked**
- The text of every page matches the old version exactly (same words, same number of HTML elements).
- All JavaScript passes a syntax check. No references to the old separate files remain.
- Not yet checked in a real browser. Before going live, click through all pages, the menu,
  the services carousel and pop-up, on desktop and on a phone.

**Known differences from the old site**
- Old addresses `/about`, `/contact`, `/useful-info` now give Vercel's 404 unless the optional
  `vercel.json` from README is added. New addresses are `/#/about` etc.

**Backup:** the previous multi-file version is in `archive/multi-file-version-2026-12-03/`.

---

## Before 2026-12-03: Static rebuild from Lovable
- The site was converted from the Lovable project into plain HTML/CSS/JS (5 pages, Tailwind CSS compiled once,
  Embla carousel). Contact form shows a thank-you message only. Hero video still loads from Lovable.
