# Art direction — the quality bar for creative slices

Used by the `creative-designer` in all modes (PITCH previews, SPEC key frames, REVIEW of the built app), by frontend workers building key frames, and by `/verify`.

A site feels premium or dated **frame by frame**. A great one-line idea does not save an empty frame. So every creative slice is designed, built and judged as a set of **key frames**: the exact screens a visitor sees at the moments that matter.

---

## 1. Frame rules (every key frame must pass all of them)

1. **One focal subject.** There is one clear star: an object, a piece of type, an image. It is the brightest, sharpest or most detailed thing in the frame.
   - `wow` tier: the subject fills **25–60%** of the frame area.
   - `polished` tier: **15–50%**.
   - A thin line, a grid, or a small icon is not a subject.
2. **Depth in three layers.** Foreground (something close: particles, a blurred edge, a glass rim, a crop), the subject, and an atmosphere (fog, light falloff, gradient, haze, texture). **No flat, empty area larger than ~35% of the frame** without a depth cue. Darkness is fine; *dead* darkness is not.
3. **Designed light.** A key light plus a rim/edge highlight on the subject. Chrome, glass and metal get an environment to reflect (studio lightformers or an HDRI). Nothing is lit by a single default light.
4. **Finished materials.** No default grey `MeshStandardMaterial`, no unlit boxes, no raw noise planes standing in for art. Every surface has a decided roughness, metalness or transmission, and a color.
5. **Type is composed with the image.** Big type is *part of the picture*: inside the 3D, behind or through glass, aligned to the subject, masked by it, or set as a graphic at scale. **Never a generic text card pasted on top of a background.**
6. **Quiet chrome.** Navigation and utility UI are small and calm (micro-type, hairlines). The world is loud; the UI is quiet.
7. **Readable, always.** Body text sits on a calm area made with a **soft** local gradient, never a hard-edged box. **Nothing crosses text**: no lines, particles or objects run through copy. Contrast ≥ 4.5:1 (large ≥ 3:1).
8. **Each frame is new.** The next key frame changes at least two of: subject, camera angle, scale, color temperature, layout side. No repeated section template ("same card, new title" ×6).
9. **It moves on purpose.** Every key frame states what happens on enter, on idle and on exit, with numbers.
10. **No placeholders.** No "coming soon", "hanging soon", "TBD", "lorem", empty frames, grey or black boxes, stock-icon stand-ins, or duplicated labels. If real media is missing, design a finished generated treatment (e.g. a rendered material swatch, a typographic plate) instead.
11. **Phone is re-composed, not shrunk.** At least the hero and the work key frames have a phone version with its own composition. The subject stays on screen.

## 2. Banned: dated and generic patterns (2018–2023 defaults)

Any of these in a pitch, spec or build is a **fail**, unless the direction deliberately subverts it and says how.

- A **left text card in a dark box** over a 3D/hero background, repeated per section.
- **Pills everywhere**: pill nav + pill buttons + pill tags + pill badges together. A filled accent "View project →" CTA on every section.
- A **glowing neon line on a grid floor** (Tron / synthwave), or wireframe grid planes as "the world".
- A **camera on rails through an empty scene**, where scroll just moves through darkness.
- **Gradient mesh / aurora blur blobs** as the hero. Glassmorphism cards for everything. Bento grids.
- A **project grid of rounded thumbnails with tag chips** as the whole work section.
- **Fade-up-on-scroll for every block** (opacity 0→1, y 20→0) as the only motion.
- **Particle galaxy, floating astronaut, laptop mockup, low-poly globe, spinning torus knot** heroes.
- **Typewriter hero, "Hi, I'm X 👋", skill bars or percentages, a tech-logo wall, a job timeline** as a main section.
- **Overused font kits as the default:** Inter, Inter Tight, Instrument Serif, Space Grotesk, Poppins, Montserrat, DM Sans, Syne, Satoshi, Clash Display, General Sans, and **mono "kicker" labels above every block** (`01 · ABOUT`). Use a typeface because it fits this person, never because it's the safe choice.
- **Primitive stand-ins shipped as art**: noise planes, default spheres/boxes, and procedural blobs where the spec promised a modeled object.
- Copying a reference's **layout, copy, logo, characters or assets**. Take craft, not content.

## 3. Frame card (how a key frame is written)

```markdown
### KF-03 — <name>                         (route `/work` · progress 0.55 · `?kf=KF-03`)
Target: ui/directions/B/frame-3.png   (or: "Blender render after build: 3d/<asset>/poster.png")
Subject: <what it is> · fills ~40% · placed right-of-center, cropped by the bottom edge
Camera: <lens / FOV, height, angle, distance; what moves it>
Light: key <dir, color, intensity> · rim <dir, color> · env <lightformers / HDRI> · fog <color, near/far>
Materials: <named materials from the spec's material library, with the 2–3 params that matter>
Atmosphere: <foreground layer> · <background layer> · post FX <bloom threshold/intensity, grain, CA, vignette, grade>
Type: <what text, where, how it relates to the subject (behind the glass / masked / aligned)> · size · font
UI visible: <nav state, any controls>
Motion: enter <what, ms, ease> · idle <what, period> · exit <what>
Phone (390): <how it re-composes>
Checks: subject fill 30–50% · no element crosses the headline · no flat area > 35% · …
```

## 4. Review rubric (REVIEW mode and `/verify`)

Score every captured key frame 1–5 on each line. Judge the **settled** frame (wait for fades). Ignore low frame rates caused by software rendering.

| Criterion | 5 looks like | 1 looks like |
|---|---|---|
| Composition | Clear focal point, intentional crop, balanced negative space | Things floating at random, a big dead area |
| Focal subject | Rich, finished, unmistakably the star | Missing, tiny, or a primitive |
| Light & material | Rim light, reflections, believable surfaces | Flat default lighting, grey or unlit surfaces |
| Type craft | Type and image composed together; crisp hierarchy | A generic card pasted on top |
| Atmosphere & depth | Three layers, fog/light falloff, grain | A flat background |
| Polish | No bugs, overlaps, clipping, placeholders or duplicate labels | Visible glitches or unfinished bits |
| Originality | Nothing from the ban list; feels like this person | Reads as a template |

**Pass:** every frame averages **≥ 4.0**, no criterion is below **3**, and no frame rule (§1) fails. Anything else needs fixes. Every fix is **concrete**: what to change, by how much, and where (e.g. "move the subject 12% left; raise the rim light to 2.5; replace the box scrim with a 40% radial gradient; drop the duplicate title").

## 5. Capturing key frames (for previews and reviews)

- Serve the files (`python3 -m http.server <port>` for previews; the app's dev or preview command from `.claude/loadout/CODEBASE.md` for builds). Use a free port and stop the server when done.
- Use the **Playwright MCP** bundled with loadout. If it isn't available, use a small Node script with Playwright. Launch Chromium with WebGL on (`--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --ignore-gpu-blocklist`), `reducedMotion: 'no-preference'`.
- Built apps expose **`?kf=<id>`**, a deep link that puts the camera and UI exactly at that key frame (required by every creative spec). Without it, scroll with the mouse wheel in steps and wait 2s per step.
- Wait for loaders and fades to finish (up to ~8s under software rendering) before each shot. Save at 1440×900 and, for phone frames, 390×844.
- **Look at every screenshot** (read the image). Never score a frame you didn't look at.
