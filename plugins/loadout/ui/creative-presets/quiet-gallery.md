---
id: quiet-gallery
name: Gallery
theme: light (dark alt)
ambition: polished
needs3d: optional
---

# Gallery

> **Vocabulary, not a template.** Take this preset's mood, craft and signature moves. Never reuse its section list as the site's structure; invent the structure from the person. Every frame is held to `ui/art-direction.md`, built with `ui/creative-craft.md`, and benchmarked against the references below.

**One line:** calm, slow and confident. The work hangs like pieces in a gallery with wall labels, lots of space and images that reveal slowly. It's the opposite of loud, and that's the point.

## Fits / avoid
- **Fits:** designers, photographers, architects, senior engineers and product people whose work speaks for itself. Premium clients. Anyone who said "calm", "premium" or "minimal".
- **Avoid when:** the person has few strong visuals (empty gallery walls look worse than a list), or wants energy and fun.

## Big idea
Restraint as luxury. One project at a time, given a whole "wall". Every piece has a wall label (title, year, "medium" = role + stack, a short caption). Space and slowness do the work.

## Structure
1. **Entrance**: name and one line, small, in the center of an otherwise empty first screen. A thin line slowly draws down as a scroll cue (no "scroll down" text).
2. **Rooms**: each project is a room. A large framed image (or a short silent loop) sits off-center, with the wall label beside it. Rooms alternate left and right.
3. **Catalogue (`/work`)**: an index of all pieces as a quiet list with small thumbnails.
4. **Piece page (`/work/:slug`)**: a sequence of large images with short captions between them, like walking through a show.
5. **About**: an "artist statement" (3 short paragraphs) and a small CV list (years · places).
6. **Contact**: "Enquiries", with the email, location and CV.

## Signature moves
- **Slow reveal:** images reveal with `clip-path: inset(0 0 100% 0) → inset(0)` over 1200ms `cubic-bezier(.65,0,.35,1)`, while the image inside scales 1.08 → 1.
- **Wall labels:** a small sans-serif block (title in italic serif, then year, medium, caption) aligned to the image's baseline.
- **View cursor:** over images, the cursor becomes a 72px disc reading "VIEW" (blurred backdrop, ink text).
- **Inertial calm:** smooth scroll (Lenis `lerp 0.08`). Page transitions cross-fade over 600ms.

## Palette (default: "white cube")
- bg `#f7f6f3`, text `#1b1b1a`, muted `#6b6a66`, hairlines `#1b1b1a` at 12%
- One optional quiet accent `#2f5d50` (deep green) used only for links on hover and focus. Otherwise monochrome.
- **Alt: Black box:** bg `#101010`, text `#ecebe7`, muted `#8d8b86`.
- Checked: `#1b1b1a/#f7f6f3` 16.0, `#6b6a66/#f7f6f3` 5.0, `#2f5d50/#f7f6f3` 6.9, `#ecebe7/#101010` 16.0, `#8d8b86/#101010` 5.6.

## Type
- Display: **Cormorant** (300, italics for titles) or **Gloock**. Sizes are modest: 40–72px.
- Text: **Hanken Grotesk** 15px/1.65 for labels, 17px for statements.
- Small caps style for labels: 11px uppercase, tracking .12em.

## Motion
- `cubic-bezier(.65,0,.35,1)` for reveals (1000–1200ms) and `cubic-bezier(.33,1,.68,1)` for hovers (400ms).
- Nothing moves faster than 300ms, and nothing bounces.
- Images get a subtle parallax (max 6% of height).

## Layout
Huge margins (10vw on the sides at 1440). One image per viewport in rooms. A 12-column grid, but most of it stays empty. Nav: the name top-left and `Work · About · Enquiries` top-right at 13px.

## Work presentation
Rooms on the home page, plus a catalogue list. A private project hangs as an empty frame with a wall label reading "Private commission · details on request".

## 3D assets (optional)
If the person has a physical or 3D practice, one hero object can sit on a plinth in the entrance under soft studio light (a rendered loop or a light GLB). Otherwise none.

## Phone
Margins drop to 20px and images go full width. Wall labels sit under the images. The view cursor is off, and reveals are shortened to 700ms.

## Reduced motion
No clip reveals or parallax. Images and text are simply present. Cross-fades are shortened to 150ms.

## Stack hints
React + Vite + Tailwind, Lenis, and Motion or plain CSS. Image optimization matters most (AVIF/WebP, blur-up placeholders). No WebGL unless the 3D hero is chosen.

## Study (references from `ui/creative-refs/LIBRARY.md`)
`immersive-g.com`, `unseen.co`, `locomotive.ca`. Take craft, not layout.

## Hero key frame (the bar for this vocabulary)
Subject: one framed piece hung off-center at ~60% of the viewport height, lit by a **soft spotlight pool** on the wall (radial gradient, center 15% brighter) with a real floor shadow under the frame. Type: the wall label baseline-aligned beside it, with the title in light italic serif at 40px. Atmosphere: wall texture 3%, a faint gradient where the wall meets the floor. Motion: clip reveal 1200ms in-out with the image scaling 1.08 → 1; idle parallax ≤ 6%.

## Clichés to beat
A masonry grid of everything at once. Grey-on-grey text that fails contrast. "Minimal" meaning just empty and unfinished. Carousels.

## Remix knobs
White cube vs black box. The serif. Room order. Whether there's one hero object on a plinth.
