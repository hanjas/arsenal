# Creative reference library

The user doesn't need to know any references. **The creative-designer picks them** from this list to match the person's feel, visitors and ambition, then studies them live before pitching. References set the **quality bar and the craft vocabulary** (light, material, motion, type-in-image, density). They are never a layout or content template.

## Rules
- **Take craft, never content.** Study how frames are lit, layered, typed and timed. Never copy a reference's layout sequence, copy text, logo, characters, 3D models, imagery or sound.
- **Study live; notes can be stale.** Sites change. Open each one, capture it, and trust what you see over the notes below. If a site is down or no longer matches its note, skip it and pick another.
- **Captures are for study only.** Save them under `<feature-dir>/ui/refs/`. They are never published or shipped with the site; tell `/plan` to suggest git-ignoring that folder for public repos.
- **Mix references.** Each direction anchors on 1–2 references, and ideally different directions use different ones.
- **The bar, not the ceiling.** The goal is a frame that would sit comfortably next to these, while saying something only this person could say.
- If a site needs a click to enter (sound prompt, "enter" button), click once. Don't sign up or submit anything.

## Library

| Site | Kind | Study it for | Fits |
|---|---|---|---|
| `activetheory.net` | studio, immersive WebGL | A full scroll-world: glass refraction, iridescent hero objects, per-section color grade, glyph-decode micro-type, velocity-reactive nav, fluid distortion, quiet DOM chrome. **A measured study exists:** `studies/activetheory.md`. | immersive-journey, any `wow` |
| `igloo.inc` | company site, immersive | Crystalline / ice materials, a cold, controlled palette, HUD-style micro-type, cinematic scroll pacing, and sound design used with restraint. | immersive-journey, blueprint-lab, `wow` |
| `lusion.co` | studio | Soft, tactile 3D with playful physics, clean light compositions, confident simple type, and fast, physical motion. | arcade-cartridge, kinetic, playful `wow` |
| `oryzo.ai` | product site by a studio | Product-film style 3D: one hero object, studio lighting, material close-ups, and scroll-driven camera choreography. | any direction with a single hero object |
| `bruno-simon.com` | personal portfolio | A portfolio as a playable toy world: physics, a driving metaphor, and toy-like materials. | arcade-cartridge, playful `wow` |
| `henryheffernan.com` | personal portfolio | A 3D room with a working computer whose screen *is* the OS portfolio. Diegetic UI. | terminal-os, arcade-cartridge |
| `messenger.abeto.co` | interactive experience | A small, charming 3D world with stylised materials and soft light. Personality through tiny details. | arcade-cartridge, playful |
| `shopify.com/editions/winter2024` | product release site | Many high-craft 3D scenes, one per feature: material-rich objects, strong composition, and a consistent art direction across dozens of frames. | any `wow`; how to keep many scenes consistent |
| `unseen.co` | studio | Liquid / soft 3D forms, gradient light, and smooth transitions between scenes. | quiet-gallery (3D), immersive |
| `immersive-g.com` | studio | Luxury-grade WebGL: restrained palettes, cinematic camera, and premium material work. | quiet-gallery, immersive |
| `makemepulse.com` | studio | Immersive scroll storytelling and transitions between scenes. | immersive-journey |
| `resn.co.nz` | studio | Playful interactive experiments and surprising cursor / physics interactions. | kinetic, arcade |
| `basement.studio` | studio | Bold dark aesthetic, loud type, and confident 3D accents. | kinetic-brutal, terminal-os |
| `cuberto.com` | studio | Cursor craft (magnetic, contextual verbs), bold motion UI, and video-led cases. | kinetic-brutal, polished tier |
| `locomotive.ca` | studio | Smooth-scroll editorial pacing, large type, and image reveals. | editorial-type, quiet-gallery |
| `14islands.com` | studio | Playful but tidy motion, illustration plus WebGL accents. | polished tier, playful |
| `darkroom.engineering` | studio | Tight motion engineering, smooth scroll, and crisp developer-grade polish. | terminal-os, polished |
| `aristidebenoist.com` | personal portfolio | WebGL image transitions, typographic motion, and minimal chrome. | editorial-type, quiet-gallery |
| `dennissnellenberg.com` | personal portfolio | Big type, magnetic buttons, smooth page transitions, and a strong personal tone. | kinetic, editorial |
| `robin-noguier.com` | personal portfolio | 3D-presented work (cards/objects in space) with simple, legible UI. | immersive (lighter), gallery |
| `poolsuite.net` | web app | A retro OS as a brand world: windows, sound, and a playful UI system. | terminal-os, arcade |
| `linear.app` | product site | Dark precision: subtle glow, crisp hairlines, and dense but calm UI. The "quiet chrome" standard. | terminal-os, blueprint-lab, UI chrome for any |

## How to study a reference (5–10 minutes each)
1. Open it with the Playwright MCP at 1440×900, with WebGL on (see `art-direction.md` §5). Wait for the loader.
2. Capture 4–6 frames: the first view, 2–3 mid-scroll moments, one detail or interaction state, and one phone view (390×844). Save them to `<feature-dir>/ui/refs/<site>/`.
3. **Look at each capture** and write craft notes in `<feature-dir>/ui/REFS.md`, one block per site:
   - **Subject**: what the focal object is and how much of the frame it fills.
   - **Light & material**: the rig and the surfaces you can see.
   - **Depth**: what's in the foreground, mid and background.
   - **Type**: families if you can read them (use `browser_evaluate` on `getComputedStyle` for DOM text), scale contrast, and how type meets the image.
   - **Color**: 4–6 sampled hexes with roles.
   - **Motion**: what moves on scroll, hover and idle, with rough timings.
   - **Chrome**: how quiet the UI is.
   - **Steal this craft**: 2–3 techniques to adapt.
   - **Don't copy**: the layout, words or assets that belong to them.
4. If the browser or network isn't available, use the notes above plus `studies/*.md`, and say so in `REFS.md`.
