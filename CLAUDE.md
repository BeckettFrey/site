# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal site for beckettfrey.com: a single static page with no build step, dependencies, or tests. `CNAME` indicates GitHub Pages hosting, so pushing to `main` deploys (about a minute; browsers cache files for 10 minutes). `_config.yml` keeps `CLAUDE.md` and `PRODUCT.md` out of the published site. `PRODUCT.md` holds the product brief: who the site is for and what it should feel like. To preview, run `python3 -m http.server` from the repo root.

The design goal is elegance through simplicity. Prefer removing to adding, and don't restyle or restructure the page unless asked.

## Structure

Everything lives in `index.html`: inline `<style>`, markup, and one small inline `<script>`. Keep it that way; don't split into separate files or add a framework. The only other assets are `hero.mp4`, `poster.jpg`, the icons (`favicon.svg`, `favicon.ico`, `apple-touch-icon.png`), and the self-hosted fonts in `assets/fonts/`.

- **Layout**: a two-column grid (`.frame`). On the left, `.video-panel` holds the hero video (`hero.mp4`, with `poster.jpg` as the poster frame) under a scrim, plus the "Open to Projects" badge, the video credit, the name block and the social icons. On the right, `.info-panel` holds the About, Education, Experience, and Projects sections and the resume bar. Below 880px the columns stack. A one-line `<footer class="legal">` ("© year Beckett Frey LLC") sits in the frame outside the card: fixed in the bottom bar on desktop, below the card on mobile. The script keeps its year current.
- **Scrolling**: the document itself scrolls at every width. On desktop (≥881px) `.video-panel` is `position: sticky`, and fixed frame-coloured bars (`body::before/::after`) plus corner masks (`.frame::before/::after`) make the info panel look like it scrolls inside a fixed window.
- **Hero positioning**: the title is placed so it clears the subject in the video frame. At ≥881px `.name-block` is pushed down with `translateY(19vh)`. On mobile the name, role and icons form one group anchored to the bottom of the hero, in normal flow, so they can't collide on short, landscape or zoomed screens. The space under the icons (the panel's bottom padding) is kept a little larger than the space above them (`.socials` `margin-top`), and both are `clamp()`s on `vh`; the name and role font sizes are capped in `vw` so they shrink instead of wrapping, and below 360px the credit tucks under the badge. On tablets in portrait (600–880px wide and at least 700px tall) the name grows with the width, up to 72px. These values are tuned to the current `hero.mp4` crop, so recheck them if the video changes.
- **Theme**: the "Lakeside" palette, sampled from the hero footage, lives in `:root` vars: `--frame` (navy), `--accent` (warm paper), `--ink`, `--ink-soft`, `--red` and `--red-deep` (reserved for the resume button and link underlines), `--slate` (section labels), `--rule`, `--radius`. The font is Nunito, a self-hosted variable font (`assets/fonts/*.woff2`, weights 400–800, latin subset preloaded).
- **Content entries**: Education and Experience use `.entry` (year column + details). Projects use `.entry.project` (single column, linked title).

## Hero video

- **Tint**: the darkening is a flat 30% black layer in `.hero-scrim`, not a CSS `filter` on the `<video>`. A filter on the video leaves the panel's rounded corner unpainted in Chrome. Until the poster paints, `.video-panel` shows a six-stop vertical gradient sampled from `poster.jpg` (the average colour at 0/20/40/60/80/100% of its height), so a load or reload fades in at the photo's brightness instead of flashing from a flat colour. Resample the stops if the poster changes.
- **File**: `hero.mp4` is H.264, 720p, no audio, with the index at the front. Its timeline must start at 0: a leading empty edit (even 41 ms) shows as a flash each time the loop restarts on iPhone. After re-exporting, check with `ffprobe` that `start_time` is `0.000000`.
- **Autoplay**: the `<video>` has `muted loop playsinline` but deliberately no `autoplay` attribute; the script starts it with `play()`. The script skips that for visitors whose device asks for reduced motion (`prefers-reduced-motion: reduce`), so they keep the still poster. Phones can still refuse to start it (iOS Low Power Mode, a hot phone, or Settings → Accessibility → Motion → Auto-Play Video Previews turned off); the poster then stays up, which is the intended fallback. With the `autoplay` attribute, iOS draws a play button over the video in Low Power Mode, and that button can't be hidden with CSS, so don't add the attribute back. Don't add anything that retries or forces playback.

## Search and sharing

The `<head>` carries the title, description, canonical URL, Open Graph tags and a JSON-LD block (WebSite name plus Person: role, university, GitHub and LinkedIn). Keep these in sync with the name, role and profile links on the page.

`favicon.svg` is a ringed circle with "BF", traced from the GitHub profile logo and coloured from the palette (navy fill, red ring, paper letters). The letters are outlines, not text, so it needs no font. `favicon.ico` (16/32/48px) and `apple-touch-icon.png` (180px, on a navy square) are rendered from it for browsers that don't accept SVG icons, such as Safari and every iPhone browser; regenerate both if the SVG changes.

## Resume links

The resume PDF isn't in this repo. It's built in the separate `beckettfrey/latex-resume` GitHub repo.
- **View** (`.resume-view`) points to the jsDelivr CDN URL. The script appends a `?v=` query param bucketed to 6-hour windows, which works around jsDelivr's 7-day browser cache.
- **Download** (`#resumeBtn`) points to raw.githubusercontent.com. The script fetches it as a blob and saves it as `beckettfrey_resume_MM-DD-YY.pdf`. If the fetch fails, it opens the URL in a new tab instead.

## Content conventions

- Escape `&` as `&amp;` in content (the existing entries do this).
- External links use `target="_blank" rel="noopener"`, in the info panel and in the hero (the GitHub and LinkedIn icons, the video credit). The email links are `mailto:` and stay as they are.
- The hero video credit (`.credit`, Joe Clark) is required attribution. It's intentionally small and discreet, so don't remove it.
