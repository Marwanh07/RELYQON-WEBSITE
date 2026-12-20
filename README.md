# RELYQON

The official RELYQON website is a responsive, dependency-free static page for software engineering, web development, and AI solutions.

## Run locally

Open `index.html` directly or serve the repository root with a static file server. There is no package installation or build step.

The contact form validates entries in the browser and prepares a `mailto:` draft addressed to `relyqon@gmail.com`. Visitors review and send the message in their own email app; no message is submitted to a backend.

## Projects and assets

The Our Projects section links the three supplied project cards to their owner-provided share URLs, without invented descriptions, screenshots, or results. The Muslim Download button remains disabled because no official release URL or downloadable file was supplied.

`assets/relyqon-logo.jpg` is the unchanged supplied logo source. It is a black-background JPEG rather than a transparent or vector logo; CSS luminance masking removes the black field visually in the page, but the original file and JPEG favicon remain unchanged.

## Files

- `index.html` — semantic content, SEO metadata, services, projects, and accessible form
- `styles.css` — brand tokens, responsive layouts, logo reveal, and reduced-motion-aware transitions
- `script.js` — mobile navigation, active section state, scroll reveals, service accordion, and email draft handoff
- `assets/relyqon-logo.jpg` — supplied RELYQON logo source
- `PRODUCT.md` and `DESIGN.md` — confirmed product facts, asset constraints, and visual/motion system
