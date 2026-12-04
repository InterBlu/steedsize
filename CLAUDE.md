# SteedSize: project rules for Claude Code

SteedSize is a free web tool that tells horse owners what rug their horse needs, using live local
weather and the horse's profile. The founder, Francesca, is not a developer. Explain things in
plain English, take small steps, and say what you are about to change before you change it.

## How this site is built
- Plain static HTML, CSS and JavaScript. One file per page, with inline `<style>` and `<script>`.
  No build step, no npm, no framework.
- Hosted on Vercel, deployed from this GitHub repo (`vercel.json` sets `cleanUrls: true`).
- Weather: Open-Meteo forecast + Nominatim reverse geocoding. No API keys.
- Everything lives flat at the repo root. Do not move files into folders: pages reference the
  logo as `steedsize-nav-logo.png` (relative path, no leading slash).
- This is a public static site: every file in the repo root can be opened at its URL. Never put
  private notes, business plans or secrets in this repo.

## Current release: v43
Files: `index.html` (rug check + size guide), `about.html`, `blog.html` (The Yard),
`shop.html`, `privacy.html`, `profile.html` (horse profiles), and three blog posts
(`steedsize-blog-rug-weights.html`, `steedsize-blog-autumn-rugging.html`,
`steedsize-blog-measuring.html`), plus `steedsize-nav-logo.png`, `sitemap.xml`, `robots.txt`,
`vercel.json`.

v43 changed only the nav, on all 9 pages:
- The text logo and CSS BETA badge became an image: `<img src="steedsize-nav-logo.png" class="nav-logo-img">` (34px tall).
- Nav background is `rgba(245,230,204,0.94)` (the `--gold-pale` colour, matching the logo badge).
- Nav links are `var(--mud)`, 14px, with hover `var(--bark)`.
Do not undo these. Older notes that describe a dark nav are out of date.

## Working rules
1. Never work directly on `main`. Make a branch for each change (for example `v44-fix-footer`),
   open a pull request, and let Francesca check the Vercel preview link before anything is merged.
2. Tag each release in git as `v43`, `v44`, and so on. Do not create zip files or `_v2` copies of
   pages. Git history is the version history.
3. Run this checklist before calling any change done, and report the results:
   - `node --check` on every `<script>` block in every HTML file
   - script tags balanced, every file ends with `</html>`, nothing truncated, no `netlify.app` left in
   - the checks that match the change (carousel, modal, profile nudge, and so on)
   - `rugFromTemp` is byte-identical to the previous version unless the change is deliberately to rug logic
   - `index.html` and `shop.html` rug logic stay in parity
   - only the intended files changed (show the git diff summary)
4. Every page keeps `<meta name="color-scheme" content="light">` in the head. Add it to any new page.
5. Do not reintroduce: `display:none` on the About photo on mobile; any Netlify references.
6. Profiles are stored in the user's browser only (localStorage keys `steedsize_horses`,
   `steedsize_active`; photos in IndexedDB). Any new profile copy must say this, and the
   Export/Import backup pair must stay together.

## Brand
Fonts: Cormorant Garamond (headings, italic for emphasis) and Outfit (body and UI).
```
--cream:#F5F0E8   --warm-white:#FAF8F4   --mud:#3D2E1E   --bark:#6B4F3A
--gold:#C4923A    --gold-pale:#F5E6CC    --sage:#7A8C6E   --sage-pale:#E8EDE4
--mist:#B8C4BE    --alert:#A0422A        --alert-pale:#FAE8E0
```
Buttons are pill-shaped (`border-radius:50px`). Inputs are 16px so iOS does not zoom.

## Rug logic (important)
- The live site uses `rugFromTemp` (BETA-based). Treat it as locked: change it only when Francesca
  explicitly asks, and show the before/after.
- A new rule set is being reviewed by a vet and is NOT in this repo yet. It lives in a separate
  test build. When it is integrated, it must use only what the review sheet defines:
  - 26°C and above: No rug
  - 15 to 25°C, stabled: No rug. Turned out: Fly Rug
  - Below 15°C: not defined yet (do not guess; show "Not defined yet")
  - No wind, rain or running-temperature "nudges", and breed, age and weight change nothing yet.
  If you are asked to integrate it, ask for the test files first rather than rebuilding from memory.

## Open questions for Francesca (ask before acting)
- `sitemap.xml` uses `https://steedsize.com/`, but the intended domain is `steedsize.co.uk`.
- `robots.txt` says `Disallow: /` and every page has a `noindex` meta tag. That is right while
  pre-launch, but the site will not appear in Google until both are changed.
