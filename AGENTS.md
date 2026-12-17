# AGENTS.md

ashwire.ai, the Ashwire Labs site. Plain HTML, CSS and SVG in `site/`, no build step, no dependencies. This repo is public: nothing private goes in it.

## Commands
```bash
python3 -m http.server -d site 8080        # preview at http://localhost:8080
```
Deploy: every push to `main` publishes `site/` to GitHub Pages through `.github/workflows/pages.yml`, usually within a minute. Nothing else to run. Agents cannot change Pages or DNS settings; Stephen does those clicks (DNS is at GoDaddy, steps in `DEPLOY.md`).

## Layout
| Path | Purpose |
| --- | --- |
| `site/index.html` | Landing page: mission, values, Cinderbox "first up" |
| `site/cinderbox/index.html` | Cinderbox product page |
| `site/cinderbox/privacy/`, `site/cinderbox/trust/`, `site/cinderbox/legal.css` | Privacy policy and trust page. The Cinderbox app links to these exact URLs (`src/links.js`), so never move them. Each claim must match what the app does today |
| `site/style.css` | Shared styles and font faces for `/` and `/cinderbox/`; page-only rules stay inline |
| `site/assets/`, `site/brand/`, `site/favicon.svg` | Circuit phoenix mark; `assets/fonts/` holds the self-hosted fonts |
| `DEPLOY.md` | One-time Pages and DNS setup |

## Mission test (higher wins a conflict)
1. Protect the person's data. 2. Human first. 3. Does what it says, honest about limits. 4. Time back. 5. Lean.

## Code style
- Read the surrounding markup and match it: semantic HTML, CSS custom properties from `:root`, inline SVG for the mark, no frameworks or scripts unless the page cannot work without them.
- Smallest change that fully solves the ask. No drive-by restyling or reformatting.
- Build DOM with `textContent`, never `innerHTML` with data.
- Every image has alt text; text meets contrast on the dark ground; the page works at phone width without horizontal scroll.
- No filler comments, no AI watermarks or model names in markup or commits.
- Never put the server address or login commands in the repo; the repo is public.
- Keep the project copy at `ashwire/ashwire.ai/index.html` in step when `site/index.html` changes.

## Copy
- The founder section on `/` is intended. Leave its wording alone unless Stephen approves the change first (set 2026-12-17). Elsewhere, credit only "Datahead".
- Mission first, plain and human. Avoid forced phoenix, fire or forge wording and robotic phrasing; the phoenix is the logo and how Ashwire builds, not a story.
- Ashwire builds many kinds of apps. Cinderbox is first, not the only one, and the site is not privacy-only.
- Never say "only app", "firewall", "hardware-locked" or "anonymous" about Cinderbox until each is true (set 2026-10-27).
- Approved headline: "Use whatever AI you like. You decide what it gets to know about you." Reuse that voice.
- Every claim must be true today. Say what exists, not what is planned.

## Brand
Ground `#14121A`, ember `#FF5A2C`, flare `#FF2E88`, wire `#2DE2E6`, smoke `#8E8A9C`. Fonts on `/` and `/cinderbox/`: Space Grotesk (display) and IBM Plex Sans (body), self-hosted as woff2 in `site/assets/fonts/` (OFL licenses beside them) and declared in the shared `site/style.css`; those pages make no outside requests. The privacy and trust pages still load Chakra Petch, IBM Plex Sans and IBM Plex Mono from Google Fonts.

## Testing
Open the page in a browser at phone and desktop width before committing. Click every link. Check the SVG renders. There is no automated suite.

## Git
- One logical change per commit, imperative subject under 72 characters, saying why.
- Work on the branch you were given; open a PR to `main`. Merging publishes, so the PR is the review.
- Re-read your own diff as a reviewer before pushing.

## Boundaries
**Always**: keep the site dependency-free and static.
**Ask first**: new pages, forms, analytics, third-party scripts, any new outside request, any copy that mentions a product that is not shipped.
**Never**: add a sign-up form or email capture (there is no outside service yet; sign-ups stay "coming soon"); add tracking or ads; commit keys, personal data or anything about the MUD server.

## Ship
- **Status:** live
- **Reaches:** the public at https://ashwire.ai.
- **Version:** the commit. There are no version files.
- **Changelog:** the Ship log.
- **Deploy doc:** `DEPLOY.md`, one-time setup only.
- **Checks:** none after merge. Merging publishes, so the owner's "merge" is the word.
- **You do:** nothing.
- **Verify:**
  - The newest `github-pages` deployment has the `main` commit and state `success`.
  - These answer 200: `/`, `/cinderbox/`, `/cinderbox/privacy/`, `/cinderbox/trust/`.
  - Tap list, only when a page's look changed: open it on the phone and check there's no sideways scroll.
- **Rollback:** a PR that restores `site/` from the commit that was live before. `ship` opens it on the owner's word, and the owner's tap on Merge republishes the old site in about a minute.

## Done means
Page checked in a browser at both widths, links work, copy rules above hold, `site/` and the project copy match.

## Keeping this file current
When you learn something a future agent would otherwise get wrong (a command that changed, a mistake made twice, a rule Stephen set), add one line here in the same PR as the work. Remove lines that are no longer true. Keep the file under about 150 lines.
