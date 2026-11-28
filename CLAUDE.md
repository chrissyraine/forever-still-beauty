# Forever Still Beauty — Claude Code instructions

Project rules on top of the global policy and `C:\foreverstill\CLAUDE.md`. Written 2026-11-28 from `vercel.json`, the SEO notes, file list, git history and the `fsb-index.md` row. There is no README; **Unverified** marks anything not confirmed.

## What this is
foreverstillbeauty.com — the site for Forever Still Beauty, Chrissy's AI-assisted music project (index row `forever-still-beauty`, FSB-OWN). Static HTML pages: home, about, album, listen, sampler, almost, beauty (with The Journal), creator-edition, story-collection, method, shop, contact, aura-os. The same Vercel project also answers **foreverstillmusic.com**, whose root redirects to `/listen.html` (`vercel.json`).

## Established decisions
- **One hostname: the apex** (`foreverstillbeauty.com`). Canonical, social tags, sitemap, robots and structured data all name it, not `www` (1c59220, f19c9fc).
- **One logo everywhere: `images/logo.png`** (artwork from Aether's canvas, 2026-11-20).
- The Journal shows the newest Instagram posts **via The Herald**, labelled with the month posted.
- Lead capture goes through The Courier (replaced MailerLite/Formspree 2026-08-24).
- Google Analytics tag `G-KMY7W5D6TV`.
- Stylesheet links are versioned so browsers pick up changes; bump the version when CSS changes.

## Layout and commands
Plain HTML + `css/`, `js/`, `images/`. No build step. Preview: `python -m http.server` in this folder. SEO notes: `SEO-SETUP-BRIEF.md`, `SEO-COMPLETED.md`, `CLIENT-SEO-STEPS.md`.

## Deploy
Vercel, output directory `.` (the repo root is uploaded). Whether the project is git-connected (push = deploy) is **Unverified** — check the Vercel project before pushing. Because the root is uploaded, any file you add at the root becomes public (the loose PNGs there already are). `.vercelignore` (added 2026-11-28) keeps this file and the three SEO notes out of uploads — on 2026-11-28 `foreverstillbeauty.com/SEO-COMPLETED.md` was publicly served (HTTP 200); it stops being served at the next deploy. Add any new internal file there. Deploys need Chrissy's OK.

## Branches
Both `main` (current, checked out) and `master` exist; which one Vercel builds from is **Unverified**.

## Related projects
`C:\foreverstill\forever-still-music-dot-com` (separate repo for foreverstillmusic.com — overlaps with the redirect here; which actually serves that domain is **Unverified**), Herald (Journal feed), Aether (logo artwork).

## Done means
Pages checked in a browser on desktop and phone, links and the contact form clicked, and after an approved deploy seen on the live domain.
