---
id: immersive-journey
name: Immersive Journey
theme: dark
ambition: wow          # wow | polished | simple
needs3d: required
---

# Immersive Journey

> **Vocabulary, not a template.** Take this preset's mood, craft and signature moves. Never reuse its section list as the site's structure; invent the structure from the person. Every frame is held to `ui/art-direction.md`, built with `ui/creative-craft.md`, and benchmarked against the references below.

**One line:** the whole site is one continuous real-time 3D scroll journey through connected scenes. You scroll *through* the person's world, not down a page.

## Fits / avoid
- **Fits:** builders and creative developers who want the site itself to be the proof of craft. Award juries, studios, people hiring creative developers.
- **Avoid when:** the person wants it built fast, the content is mostly long text, or the visitors are mainly recruiters on phones who need a CV in 10 seconds. (A `/list` fallback helps, but the main experience is heavy.)

## Big idea
One WebGL canvas holds every scene. A single scroll value from 0 to 1 moves the camera through them, with shader blends at each boundary. When you scroll past the end, the footer loops seamlessly back to the start. Real DOM is used only where people click: nav, filters, detail text, contact.

## Example journey (shows the level of craft; do NOT reuse this scene list — invent one from the person)
1. **Loader**: a circle-masked glyph grid whose characters swap to the real load percent. The counter decodes (`//7 → /87 → >>>`). It tracks real assets (GLB, textures, fonts).
2. **Portal**: the person's mark (a 3D object) inside a thick glass ring, with drifting particles and a small "SCROLL DOWN" in 3D text.
3. **About**: huge 3D type (a 2–3 word headline, one word per line) passes *behind* the glass ring and refracts. A short bio column sits to the side.
4. **Work**: a 3D centerpiece (a column, tree, orbit…) with rounded glass project cards orbiting it. A DOM filter pane sits bottom-left. Clicking a card flies it to center at `/work/:slug`.
5. **A personal chamber**: one scene that only this person could have, for their side projects, tools, research or a hobby (e.g. "the lab" for a toolmaker, "the studio" for a musician).
6. **Contact**: a frosted glass overlay with a location hero (e.g. "CITY ↔ CITY"), email + copy, socials and the CV.
7. **Footer loop**: an RGB-split echo of the mark, then back to the portal.

## Signature moves
- **House "decode" text effect:** characters resolve left to right while the unresolved tail shows random digits. Step 30ms per char, 100ms stagger between lines. Used for every DOM label entrance. The accessible text is always the final text.
- **Velocity glitch nav:** a nav pill `WORK ——— CONTACT` whose labels scramble into digits in proportion to scroll speed, and settle within 300ms of stopping.
- **Project tint:** the nav glow tweens to each project's `uiColor` (1500ms) when a project opens.
- **Mouse fluid distortion** over the final composite, plus per-section color grade, bloom, film grain and vignette. Never flat.

## Palette (default: "teal void")
- Void `#0b1112` → `#121b1e` → `#21363b`; panel `#111111`
- Text `#ffffff`, body `#eeeeee`, link `#c6c6c6`, meta `#aaaaaa`, dim `#888888` (only on backdrops ≤ `#1a212a`)
- Signal cyan `#00ffff` (focus ring), ice `#7dc2f0`, fresnel `#b4e0e3`
- Work iridescence `#b38aff` `#c64dff` `#422ea3`, lavender `#9ca5ff`, spark `#0bed90`
- **Alt palettes:** *Ember* (warm black `#0e0b09`, amber signal `#ffb000`, body `#f3e9dc`, meta `#a89a8a`, copper iridescence `#ff7a45 #c2410c`); *Aurora* (`#070b14` void, mint `#3df5c9`, violet `#8b5cf6`, rose `#ff6fae`).
- Checked: `#ffffff/#0b1112` 19.0, `#c6c6c6/#0b1112` 11.1, `#aaaaaa/#0b1112` 8.2, `#00ffff/#111111` 15.1, `#ffb000/#0e0b09` 10.7.

## Type
A squared techno-grotesk, uppercase everywhere: **Chakra Petch** (OFL). Alternates: **Oxanium**, **Tomorrow**, **Unbounded** (display only). Body 14px/1.5 (13px under 768px), nav 12px with tracking .08em, micro 10.5px. In 3D, the hero type is 0.5u with line height 1.1 and the bio 0.075u with line height 2.

## Motion
- `workInOut` `cubic-bezier(.29,.05,.06,.92)`: big moves and color blends, 1500ms.
- `dom` `cubic-bezier(.17,.4,.02,.99)`: DOM transitions, 400–800ms.
- Lenis inertial scroll feeds one 0→1 progress value. Phone multiplier 0.5. URL follows the scroll (`/` ↔ `/work` ↔ `/work/:slug`).
- The loader fades out over 500ms `easeInCubic`, the portal fades in over 5s, and the nav fades in 2s after that.

## Layout
Nav pill top-right (40px insets), 240×48, `#111111` with a 1px rim at 20% white and a tinted glow. The filter pane is bottom-left, max-w 450, with `mix-blend-mode: color-dodge` on desktop. The detail column is bottom-left with a 60vw card centered. Every DOM text block over the canvas gets a local gradient scrim.

## Work presentation
Rounded glass cards (frosted shader over a still or video loop) with a 3D title. Filter by tags. Detail shows title, year / client / role, stack, a 4–6 line description, underlined links and `<- CLOSE`. Private / NDA projects show name + high-level description only, with a badge and a generated texture.

## 3D assets (for the blender-artist)
The mark (≤40k tris), the work centerpiece (≤100k), and the personal chamber (≤80k), all as one family. Draco GLB.

## Phone
Nav moves to top-center (160×32). The filter pane sits at the bottom with a scrim and no blend mode. The detail becomes a bottom sheet, and contact stacks. Particles are reduced and fluid is off on the low tier.

## Reduced motion / no WebGL
Auto-route to a static, accessible `/list` page with the same content (shadcn is fine there). A hidden DOM mirror of all links serves screen readers and SEO.

## Stack hints
React + Vite + R3F + drei + postprocessing, Lenis + Zustand, Draco/KTX2.

## Study (references from `ui/creative-refs/LIBRARY.md`)
`activetheory.net` (see `creative-refs/studies/activetheory.md`), `igloo.inc`, `oryzo.ai`, `shopify.com/editions/winter2024`. Take craft, not layout.

## Hero key frame (the bar for this vocabulary)
Subject: the person's mark (Blender hero, chrome + deep-blue inner steps) inside a thick transmission ring (thickness 1.4, ior 1.45, CA 0.05), filling ~40%, right of center. Type: the 2–3 word headline in 3D type sits *behind* the ring, so it bends as the camera arcs 8°. Light: studio chrome rig + an ice rim (intensity 4) from behind-right. Atmosphere: fog `#0b1112` density 0.08, dust in 3 size bands, a soft radial glow behind the ring. Post: bloom 0.8 / threshold 0.85, grain 0.06, vignette 0.7. UI: the nav capsule only. Motion: enter fades over 5s; idle ring rotation 0.05 rad/s; mouse parallax 2°.

## Clichés to beat
A floating laptop or astronaut. A generic particle galaxy as the hero. Three.js "planet" spinning in the corner. Scroll-jacking with no URL sync. Copying a known studio's logo, ribbon or column shapes.

## Remix knobs
Which centerpiece form (column / tree / orbit / city). What the personal chamber is. The palette family. The house text effect (decode / split-flap / stencil-spray). The location hero copy.
