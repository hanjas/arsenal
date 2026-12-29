---
id: blueprint-lab
name: Blueprint
theme: dark (light "drafting paper" alt)
ambition: polished
needs3d: optional
---

# Blueprint

> **Vocabulary, not a template.** Take this preset's mood, craft and signature moves. Never reuse its section list as the site's structure; invent the structure from the person. Every frame is held to `ui/art-direction.md`, built with `ui/creative-craft.md`, and benchmarked against the references below.

**One line:** the portfolio as a set of technical drawings. Line-drawn diagrams, dimension lines that annotate real numbers, and projects presented as spec sheets with title blocks. Precise, nerdy and beautiful.

## Fits / avoid
- **Fits:** engineers, architects of systems, hardware / IoT makers, backend and platform people, anyone whose work is "how it's built". Technical hiring managers and CTO-level clients.
- **Avoid when:** the work is purely visual or brand-led, or the person wants warmth and play.

## Big idea
Show the thinking, not just the screenshots. Every project gets a drawing of how it works (a system diagram drawn as a blueprint), annotated with real numbers. The whole site is one drawing set: sheet 01, 02, 03…

## Structure
1. **Cover sheet**: the name in a big stencil-like title, a title block in the corner (`DRAWN BY · DATE · SCALE 1:1 · SHEET 01/<n>`), and a line-drawn version of the person's mark or initials.
2. **About sheet**: a short bio with dimension lines pointing at facts (e.g. a leader line to "9 products shipped", "Dubai ↔ India").
3. **Work index sheet (`/work`)**: a grid of drawing thumbnails, each with a sheet number and title.
4. **Project sheet (`/work/:slug`)**: a system diagram of the project (frontend ↔ API ↔ DB ↔ services) drawn on load, with callouts for key decisions, a spec table (role, year, stack, scale numbers), screenshots as "photo plates", and links. Revision marks (`REV B`) show what changed over time.
5. **Contact sheet**: a title block filled with email, socials and the CV as a "download drawing set (PDF)".

## Signature moves
- **Line-draw on enter:** every diagram draws its strokes with `stroke-dashoffset` over 1200ms `cubic-bezier(.65,0,.35,1)`; labels fade in after their line arrives (80ms stagger).
- **Crosshair cursor with live coordinates** (`X 0412 · Y 0188` in mono) on desktop. Over a callout it shows that callout's note.
- **Dimension lines:** real numbers (users, uptime, team size, years) are drawn as architectural dimensions with arrowheads and centered values.
- **Revision clouds:** a scalloped red outline marks the "latest change" on a sheet.

## Palette (default: "cyanotype")
- bg `#0b1d33`, grid lines `#7fb2ff` at 12% (major every 5 cells at 22%)
- text `#e8f1ff`, muted `#9fb4d0`, line `#7fb2ff`, annotation yellow `#ffcc4d` (callouts and focus), revision red `#ff6b5a`
- **Alt: Drafting paper:** bg `#f4f1e8`, ink `#1d2a3a`, muted `#5d6676`, line blue `#2a5bd7`.
- Checked: `#e8f1ff/#0b1d33` 14.9, `#9fb4d0/#0b1d33` 8.0, `#7fb2ff/#0b1d33` 7.9, `#ffcc4d/#0b1d33` 11.3, `#ff6b5a/#0b1d33` 6.1, `#1d2a3a/#f4f1e8` 12.9, `#5d6676/#f4f1e8` 5.1, `#2a5bd7/#f4f1e8` 5.2.

## Type
- **IBM Plex Mono** for labels, numbers and the title block (11–13px uppercase).
- **IBM Plex Sans Condensed** for headings (weight 600, 40–96px) and body (16px/1.6).

## Motion
- Draw-ons as above. Panels slide 12px and fade over 300ms `cubic-bezier(.2,.8,.2,1)`.
- No inertial scroll. Sheet changes act like flipping a drawing set: a 200ms wipe from the left.

## Layout
A visible 24px grid. Every page is a "sheet" with a 1px border inset 24px and a title block bottom-right (280×96). Nav sits inside the top border: `SHEETS: 01 COVER · 02 ABOUT · 03 WORK · 04 CONTACT`.

## Work presentation
Diagram thumbnails with sheet numbers. A private project gets a sheet stamped `RESTRICTED · NDA`, with a hatched-out diagram and only a high-level title and description.

## 3D assets (optional, for the blender-artist)
One wireframe / exploded-view model of the person's mark or a signature project, rendered as clean line art (Freestyle) or a light GLB shown in a wireframe material. ≤ 40k tris.

## Phone
Sheets become a single column. Diagrams are simplified to a vertical flow with zoom-on-tap. The crosshair is off, and the title block moves to the bottom of each sheet.

## Reduced motion
Diagrams render fully drawn, with no wipes and no crosshair animation.

## Stack hints
React + Vite + Tailwind, with hand-made inline SVG diagrams (or a generator from typed data). Motion is optional. No WebGL unless the 3D model is chosen.

## Study (references from `ui/creative-refs/LIBRARY.md`)
`igloo.inc` (cold HUD micro-type), `linear.app` (hairlines), `darkroom.engineering`. Take craft, not layout.

## Hero key frame (the bar for this vocabulary)
Subject: a full-sheet system diagram of the person's best project, filling ~50%, with **dimension lines carrying real numbers** and an inset viewport callout holding a slowly rotating wireframe 3D model of one part (optional Blender hero). Atmosphere: cyanotype paper texture 6%, a 24px grid at 12% (major lines 22%), a title block bottom-right. Type: Plex Sans Condensed 96px heading set on the sheet's baseline grid. Motion: strokes draw on over 1200ms in-out, labels fade in 80ms after their line arrives, and the crosshair shows live coordinates.

## Clichés to beat
Generic architecture diagrams with cloud vendor icons. A "blueprint" filter on stock photos. Tiny unreadable labels. Diagrams that don't match how the project really works.

## Remix knobs
Cyanotype vs drafting paper. The drawing type (system diagram / exploded view / floor plan / circuit). Which real numbers get dimension lines.
