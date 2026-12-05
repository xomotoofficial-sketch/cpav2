# Abed Sawalhi | CPA & Law: website

**The whole website is one file: `index.html`.**
CSS, JavaScript, the carousel library, the logos and the photos are all inside it.
There's nothing to install or build.

## Project folder

| Path | What it is | Upload to Vercel? |
|---|---|---|
| `index.html` | **The website** (all 5 pages) | ✅ Yes. This is the only file |
| `README.md` | This guide | ❌ No |
| `HISTORY.md` | Log of all changes we made | ❌ No |
| `archive/` | Old versions kept as backup | ❌ No |
| `.gitignore` | Tells git to skip macOS `.DS_Store` files | ❌ No |

## Deploy / update on Vercel
1. Vercel → your project → **Deployments**, or create a new project. Framework preset: **Other**.
2. Upload **only `index.html`**.
3. To update the site later: edit `index.html`, then upload it again.

## Page addresses
All pages are inside the one file, so the addresses use `#/`:

| Page | Address |
|---|---|
| Home | `/` |
| About | `/#/about` |
| Contact | `/#/contact` |
| Useful info | `/#/useful-info` |
| Anything unknown | shows the 404 page |

> The old site used `/about`, `/contact`, `/useful-info`. With a single file, those old links
> show Vercel's "404 Not Found" page. If old links have been shared, see "Optional" below.

## How to edit `index.html`
Open it in VS Code. The file is split into sections. Search (Cmd+F) for `=====` to jump between them:

| # | Section | What to edit there |
|---|---|---|
| 1 | HEAD | Home page title, Google description, fonts |
| 2 | STYLES | The design. A long one-line block: **don't edit by hand** |
| 3 | HEADER | Top menu (shared by all pages) |
| 4 | PAGE: HOME / ABOUT / CONTACT / USEFUL INFO / 404 | The content of each page |
| 5 | FOOTER | Bottom of every page (phone, email, links) |
| 6 | SITE SETTINGS | **Services pop-up text** (`SITE_SERVICES`) and **page titles** (`SITE_PAGES`) |
| 7 | CAROUSEL LIBRARY | Don't edit |
| 8 | SITE SCRIPT | Menu, carousel, pop-up, page switching |
| 9 | IMAGES | Logos & photos stored as text (very long lines, at the bottom) |

### Common edits
- **Change text on a page:** find the text with Cmd+F and change it.
- **Phone / email:** search for `0507141177`, `+972507141177` and `abed@as-sawalhi.com`, and change every match.
- **Rename a service:** the title appears in the header menu, the mobile menu, the home carousel and
  `SITE_SERVICES`. Search for the old title and change every copy.
- **Service pop-up details:** edit the `intro`, `items` and `body` fields in `SITE_SERVICES` (section 6).
- **Replace a photo or logo:** convert the new image to a base64 "data URL" (for example at
  https://www.base64-image.de) and paste it between the quotes of the right key in section 9
  (`logo-wide`, `logo`, `favicon`, `portrait-1`, `portrait-2`). Shrink big photos first (≈1600px wide max),
  or the file gets heavy.
- **Hero video:** it still loads from the old Lovable project (search `hero-office.mp4`).
  A video is too big to put inside the file. When the new video is ready, upload it to a file host
  that gives a direct `.mp4` link (for example Vercel Blob; a YouTube link won't work here) and paste the link into `src="..."`.

### Things to know
- **Styles:** section 2 only includes the Tailwind classes the site uses now. If you add a *new* class
  (e.g. `text-pink-500`) it may have no effect, because it isn't in the compiled styles. Reusing classes that
  already appear in the file always works.
- **Contact form:** it only shows a "thank you" message and doesn't send the details anywhere.
- **Fonts** (Heebo, Frank Ruhl Libre, Cormorant Garamond) load from Google Fonts, so the site needs internet
  for them. Everything else is in the file.

## Optional: make the old `/about`-style links work
Add a second small file named `vercel.json` next to `index.html` when you deploy:
```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```
The page already understands `/about`, `/contact`, `/useful-info` when served this way.
Skip this if you want to keep uploading exactly one file.

## Backup to GitHub
```bash
cd ~/Desktop/dev/as-sawalhi-website
git init
git add .
git commit -m "Website backup"
# create an empty repo on github.com, then:
git remote add origin https://github.com/<your-user>/as-sawalhi-website.git
git branch -M main
git push -u origin main
```
After each later change: `git add . && git commit -m "what changed" && git push`. Also add a line to `HISTORY.md`.
