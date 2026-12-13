# personal-branding — muhammadsaad.live

Personal brand + portfolio site for **Muhammad Saad**. Also hosts the **Privacy Policy** and
**Terms & Conditions** used for Google OAuth app verification (the YouTube/Analytics automation
apps — "autoblog", clipit-ai, rooxie tooling).

**Stack:** plain static HTML + CSS + vanilla JS. **No build step, no dependencies, no framework.**
Hosted on **GitHub Pages** with the custom domain `muhammadsaad.live`. Keep it that way — do not
add a bundler, npm, or a generator unless there's a real reason; it must stay directly servable.

## Structure
```
index.html            # home: hero, about, work, stack, contact
privacy.html          # Privacy Policy (Google API Limited-Use disclosure included)
terms.html            # Terms & Conditions
404.html              # GitHub Pages custom 404
assets/css/style.css  # the whole design system (one file)
assets/js/main.js     # theme toggle + mobile nav + scroll reveal (no deps)
assets/img/mark.svg   # monogram logo + favicon
assets/img/og.png     # social share card (1200x630, auto-generated placeholder)
assets/img/favicon.png# raster favicon fallback
CNAME                 # muhammadsaad.live  (GitHub Pages custom domain)
.nojekyll             # serve files as-is, skip Jekyll
```

## Local preview
```bash
cd personal-branding && python3 -m http.server 8080
# open http://localhost:8080
```

## Design system (keep edits consistent)
- **Fonts:** Fraunces (display serif, headings) + Inter (body). Loaded from Google Fonts.
- **Accent:** coral→amber gradient `#FF7A59 → #FFC14D`. All colors are CSS variables in
  `:root` (dark) and `:root[data-theme="light"]` at the top of `style.css`. Change tokens there,
  not inline.
- Dark is default; light theme + system-preference both supported; choice saved in localStorage.
- Respect `prefers-reduced-motion` (already wired). Mobile-first, 16px side gutters on small screens.

## Deploy (GitHub Pages)
1. Push this repo to GitHub (branch `main`).
2. Repo → **Settings → Pages** → Source: **Deploy from branch** → `main` / `/ (root)`.
3. Custom domain: `muhammadsaad.live` (the `CNAME` file already sets it).
4. DNS at the domain registrar (after buying `muhammadsaad.live`):
   - Apex `@` → four **A** records: `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153` (and/or the AAAA IPv6 equivalents).
   - `www` → **CNAME** → `<github-username>.github.io`.
5. In Pages, tick **Enforce HTTPS** once the cert provisions (can take a few minutes–hours).

## ⚠️ PLACEHOLDERS — fill these before going fully live
- **Social links** in `index.html` contact section: GitHub `https://github.com/` and LinkedIn
  `https://www.linkedin.com/` are generic — set to the real profile URLs.
- **Contact email** is `contact@muhammadsaad.live` everywhere. Set up email forwarding for that
  address (most registrars offer free forwarding), or swap it for a real inbox.
- **Bio / project copy** in `index.html` is grounded but general. Tighten with specifics
  (years, outcomes, real project links) and add/remove work cards as desired.
- **Client work** is described generically on purpose (no client names) — add real names/links
  only if those engagements are OK to show publicly.
- **og.png** is an auto-generated placeholder (PIL + DejaVu). Replace with a nicer branded card
  if wanted (1200×630).
- **Legal pages** (privacy/terms) are solid templates with a review note — read them against the
  exact data each app handles before submitting for OAuth verification. Not legal advice.

## Why the legal pages matter
Google OAuth app verification (to stop the 7-day token expiry on the YouTube/Analytics apps and
remove the "unverified app" warning) requires a public homepage + privacy policy on a domain you
own. That's the main functional reason this site exists. Homepage = `/`, privacy = `/privacy.html`.

## Shared memory
Cross-session context lives in the shared memory dir (same account):
`~/.claude/projects/-home-lm-Documents-saad-github-personnal-project-clipit-ai/memory/` →
see `personal_branding_site.md` and the `MEMORY.md` index. Update it when this project's state
changes materially.
