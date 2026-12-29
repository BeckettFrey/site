# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal site for beckettfrey.com: a single static page with no build step, dependencies, or tests. `CNAME` indicates GitHub Pages hosting, so pushing to `main` deploys. To preview, open `index.html` directly or run `python3 -m http.server` from the repo root.

## Structure

Everything lives in `index.html`: inline `<style>`, markup, and one small inline `<script>`. Keep it that way; don't split into separate files or add a framework.

- **Layout**: a two-column grid (`.frame`). On the left, `.video-panel` holds the hero video (`hero.mp4`, with `poster.jpg` as the poster frame) under a scrim, plus the name block and social icons. On the right, `.info-panel` holds the About, Projects, Experience, and Education sections and the resume bar (`.resume-dock`, sticky at the bottom of the window on desktop). Below 880px the columns stack and the page scrolls. On desktop the body is `overflow: hidden` and only the info panel scrolls.
- **Hero positioning**: `.name-block` and `.socials` are left-aligned at the bottom of `.video-panel` (`justify-content: flex-end`), over the calm foreground of the frame so the title doesn't cross the subject. This is tuned to the current `hero.mp4` crop, so recheck it if the video changes.
- **Theme**: colors come from `:root` vars (`--accent`, `--ink`, `--ink-soft`, `--rule`). The font is `'Nunito'`, but no webfont is loaded, so it renders as `system-ui` unless Nunito is installed locally.
- **Content entries**: Experience and Education use `.entry` (quiet year column, bold `.title`, plain `.org` lines). Projects use `.entry.project` (single column, linked title, bullets).

## Resume links

The resume PDF isn't in this repo. It's built in the separate `beckettfrey/latex-resume` GitHub repo.
- **View** (`.resume-view`) points to the jsDelivr CDN URL. The script appends a `?v=` query param bucketed to 6-hour windows, which works around jsDelivr's 7-day browser cache.
- **Download** (`#resumeBtn`) points to raw.githubusercontent.com. The script fetches it as a blob and saves it as `beckettfrey_resume_MM-DD-YY.pdf`. If the fetch fails, it opens the URL in a new tab instead.

## Content conventions

- Escape `&` as `&amp;` in content (the existing entries do this).
- External links use `target="_blank" rel="noopener"`.
- The hero video credit (`.credit`, Joe Clark) is required attribution. It's intentionally near-invisible until hover, so don't remove it.
