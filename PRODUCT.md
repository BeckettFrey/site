# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Prospective clients looking for a contract software engineer. They are people who know what needs to exist but can't build it themselves: non-technical founders with an idea, research labs with deep domain expertise and no software capacity, nonprofits and small businesses with a tool that needs building or maintaining. They usually come from a referral, LinkedIn, or GitHub and are deciding whether Beckett is worth contacting.

## Product Purpose

beckettfrey.com is Beckett Frey's personal site and contracting front door. Success is a visitor opening or downloading the resume. The About copy, experience, and projects earn that click; email is the follow-on contact channel once they have read it.

## Positioning

Beckett is a generalist who is deliberately good at learning new domains, and works for people who can't build their own software. The real track record behind that: NIH-funded speech-research tooling at the WISC Lab (Waisman Center, UW–Madison), with a paper accepted to Interspeech Show & Tell; volunteer engineering for EDGI; ML work at Hyperchess.ai; and published open-source tooling (shred-guard on PyPI, doc-weaver-agent).

## Operating Context

- Visitors read the page in one sitting, on desktop or phone.
- The resume PDF is built in the separate `beckettfrey/latex-resume` repo and served from jsDelivr (view) and raw.githubusercontent.com (download). It is never committed here.
- The site is hosted on GitHub Pages at beckettfrey.com, and pushing to `main` deploys it.

## Capabilities and Constraints

- The site stays one page: a static `index.html` with no framework or build step. This is binding.
- The hero video (`hero.mp4`, footage by Joe Clark) stays, along with its on-page credit linking to clarkjoe.com. This is binding.
- The contact channels are email, GitHub (BeckettFrey), and LinkedIn (beckettfrey).
- The "Open to Projects" status tells visitors whether Beckett is taking on contract work.

## Evidence on Hand

- Education: B.S. Computer Science, University of Wisconsin–Milwaukee, 2025, Dean's Honor List Fall 2024 & Spring 2025.
- Experience: Consulting and Development (2026), EDGI volunteer Software Engineer (2026), WISC Lab Research Intern (2025), Hyperchess.ai Junior ML Engineer (2024).
- Projects: AI Document Generation (doc-weaver-agent), Phonetic Research Application (VoxKit, NIH-funded, Interspeech Show & Tell), Data Security Tooling (shred-guard, which caught a real PII exposure before a lab repo went public).
- Media: `hero.mp4` and `poster.jpg`.
- There are no client testimonials, client logos, rates, or case-study write-ups. Don't invent them.

## Product Principles

1. Every element should move a prospective client toward opening the resume.
2. Proof over claims: show real projects and outcomes rather than adjectives.
3. Write for non-technical readers: plain language, no jargon they'd need to decode.
4. Stay small: one page, fast to load, nothing to maintain beyond the HTML.
