# Design system

## Direction

A premium editorial identity for a software-engineering and AI company. Confident, spacious typography and a precise charcoal/fog layout lead; RELYQON’s original monochrome logo carries the visual identity, with small signal-red and pixel-notation accents supporting it. The site moves from a clear engineering proposition through services and working principles into the user-specified projects and a direct contact path.

## Palette

- Charcoal `#242424`: hero, navigation, services, contact, and footer.
- Fog white `#F2F0EA`: light content sections and the portfolio announcement.
- Cream `#E8D8B5`: primary actions and selected dark-surface emphasis.
- Signal red `#D94343`: highlights, focus outlines, and small section details.
- Stone gray `#85827D`: large non-text marks, separators, and supporting rules. Use charcoal/fog text on light backgrounds and fog/cream on dark backgrounds.
- The only supplied logo is an unchanged black-background JPEG. Luminance masking removes its black field visually in the site; no transparent/vector source is present, and the favicon uses the original JPEG.

## Typography

- A modern system sans-serif stack serves as both the distinct display face and readable interface/body face; no remote font or font download is required.
- Display headings use a measured scale, tighter tracking, balanced line wrapping, and generous surrounding space.
- Courier is reserved for occasional portfolio/technical annotation, not brand copy or section headings.

## Components and layout

- A restrained sticky charcoal navigation bar shows the supplied original logo asset beside the RELYQON typographic name.
- The two-column charcoal hero pairs the requested proposition and actions with the unmodified raster logo. A horizontal clip-path reveal and masked red sweep animate the actual image; no vector paths are fabricated.
- Fog, charcoal, and cream sections alternate to create a calm editorial rhythm.
- Services use matching inline line-icons, accessible single-open detail panels, and fine-rule list rows.
- “Why RELYQON” uses accessible native disclosure rows rather than a generic card grid.
- Our Projects uses text-led external link cards for the three supplied project names and URLs. No project imagery, descriptions, or results were supplied; the Muslim download stays disabled until its official release URL is provided.
- The contact form validates and prepares a `mailto:` draft; visitors review and send messages in their own email app.
- The same original logo is used in the footer and as the favicon; contact and navigation remain visible at every breakpoint.

## Motion and accessibility

- One sequenced hero moment reveals the raster symbol, fades in the RELYQON text lockup, and passes a restrained masked red highlight; a single ambient line drifts into place.
- The hero alone adds faint scanlines and grain, slow low-opacity flicker, one brief pixel-band reveal, and a restrained red signal glow. Reduced motion disables the flicker and pixel effect.
- Sections and project/service lists reveal once on entry; mobile navigation and service panels animate their state changes, and project marks respond subtly to hover.
- `prefers-reduced-motion` removes decorative movement while keeping content and controls available.
- Preserve semantic headings, a skip link, visible keyboard focus, native menu/service disclosures, associated input labels, validation feedback, and a live contact status.
- Supply intrinsic logo dimensions; keep all imagery local and the page free of external asset requests.
- At tablet and mobile widths, stack content and collapse navigation without horizontal scrolling.
