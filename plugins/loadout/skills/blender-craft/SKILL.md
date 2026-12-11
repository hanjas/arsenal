---
name: blender-craft
description: The Blender creative + build playbook used by the blender-artist agent — how to read the brief, find a non-obvious concept, pitch 3 distinct ideas, and build the chosen one in a live Blender (via the Blender MCP) as a model/scene, web 3D asset (glTF/GLB), render/animation, or game asset, with a look-and-fix loop and clean exports.
---

# Blender Craft

The standard is: **would a senior art director remember this tomorrow?** Correct is the floor, not the goal. Every design must be both *surprising* and *right for its use*.

## Files
You are handed a **`<job-dir>`**:
- From **`/blender`**: `.claude/loadout/blender/<slug>/` — one piece; layout below.
- From **loadout `/plan` / `/build`**: `<feature-dir>/3d/` — may hold **several assets**. PITCH: each concept is one visual direction covering **all** assets in `BRIEF.md`, so they look like one family. BUILD: you build **one named asset**; put its `.blend`, `shots/`, `renders/` under `<job-dir>/<asset>/`, export to the **app path the brief gives** (e.g. `public/models/<asset>.glb`), and write the asset contract (section 7).

Layout (`/blender`):
- `<job-dir>/BRIEF.md` — the brief (written by `/blender`; you read it).
- `<job-dir>/CONCEPTS.md` — your 3 pitches (PITCH mode).
- `<job-dir>/<slug>.blend` — the working file (save it at the end of every pass).
- `<job-dir>/exports/` — GLB/FBX/etc.
- `<job-dir>/renders/` — stills, turntables, animation frames/videos.
- `<job-dir>/shots/` — your review screenshots per pass (`01-blockout.png`, …).

## 1. Read the use before the look
From `BRIEF.md`, pin down in one line each:
- **Job** — what this asset must *do* (sell a product, explain an idea, be a hero on a landing page, be picked up in a game…).
- **Viewer & moment** — who sees it, where, for how long (a 2-second scroll, a 30-second hero loop, hours of gameplay).
- **Target** — final form: still / animation / real-time web / game engine. This sets the limits.
- **Hard limits** — poly/tri budget, texture sizes, file size, frame count, render engine, aspect ratio.
- **Must keep** — brand colours, product shape, references the user gave.

If one of these is missing and it changes the design, say so in your pitch as an assumption.

## 2. Find the non-obvious idea
Write down the **cliché first** — the first image anyone would make (floating product on a gradient, low-poly tree, glossy blob, sci-fi crate). That's what you must beat. Then push with these levers (use 2–3, not all):
- **Change the story** — show the moment before/after, the inside, the process, the consequence.
- **Change the scale** — make the tiny monumental or the huge miniature (a product as architecture, a city as a desk toy).
- **Change the material world** — render it as something it isn't: paper, ceramic, wet clay, felt, glass, folded metal, frozen liquid.
- **Borrow a form language** — from an unrelated field: botany, origami, brutalist architecture, mechanical watches, deep-sea creatures, textile weaving.
- **Constraint as style** — one colour, one light, one material, one continuous line; make the limit the signature.
- **Motion as idea** (animation targets) — the move itself tells the story (assembly, unfolding, growth, a loop that hides its seam).

**Anti-cliché rules — reject a concept if it is:** a default-looking primitive with a gradient background; purple/blue "tech" glow by reflex; chrome blob for no reason; random floating shapes; three-point light with no intent; a style picked because it's trendy, not because it serves the job.

**But always fit the use:** a game asset must read at gameplay distance, a web hero must load fast and look good from its camera angles, a product shot must still show the product clearly. Creative that hurts the job is wrong.

## 3. PITCH format (exactly 3)
Write `<job-dir>/CONCEPTS.md` and return the same content:

```
### A — <evocative name>   (safe-but-sharp | bold | wild)
Idea: <one sentence — the hook>
Why it fits: <how it serves the job and viewer>
Look: <form language · materials · palette (3–5 hex) · lighting mood · camera>
Motion: <only if animated — the key move, length, loop or not>
Budget fit: <how it meets the limits; the one risk>
```
Label them so there is a spread: one **safe-but-sharp**, one **bold**, one **wild**. They must differ in idea, not just colour. End with one line: which you'd pick and why.

## 4. BUILD — passes with a look-and-fix loop
Before pass 1: check scene units, render engine, Blender version (`bpy.app.version`), and the existing scene. Create a collection `<slug>` and build only inside it. When unsure of an API in this Blender version, use `search_api_docs` / `get_python_api_docs` — don't guess.

Each pass ends with: save the `.blend` → screenshot (`get_screenshot_of_area_as_image` / `render_viewport_to_path` / `render_thumbnail_to_path`) to `shots/` → **look at it critically** → fix the weakest thing → next pass.
1. **Blockout** — big shapes only, real scale, camera placed. Check: does the silhouette alone read and feel fresh? If not, change the idea's shape now, not later.
2. **Form** — secondary/tertiary detail where the eye lands; keep calm areas calm. Bevels on hard edges (real objects have no razor edges). Use modifiers non-destructively until export.
3. **Materials** — Principled BSDF / node setups with intent: vary roughness, add subtle surface break-up, avoid pure 0/1 values. Palette from the pitch.
4. **Light & camera** — light tells the story (key direction, rim for silhouette, colour contrast warm/cool). Pick a focal length on purpose (wide = drama, long = product calm). Compose with clear negative space.
5. **Polish** — fix the ugliest frame/angle. Check from 3+ angles. Clean names, apply transforms, set origins, remove unused data.
6. **Export** — per target (section 5). Verify the export by reading it back (re-import into a temp scene or check stats), then clean up the temp.

**Self-critique each pass** (answer honestly, fix the worst): Is the hook still obvious? Is anything default-looking? Does the silhouette read small? Are the values (light/dark) clear in greyscale? Is it within budget?

## 5. Craft per target

### Models & scenes
Clean topology where it matters (quads for subdiv/deform, n-gons fine on flat static faces). Real-world scale. Logical hierarchy and parenting. Instances (collection instances / geometry nodes) for repeats instead of copies.

### Web 3D (glTF/GLB for three.js / React Three Fiber)
- Budget defaults if the brief gives none: hero ≤ 100k tris, props ≤ 20k; textures ≤ 2048 (1024 preferred); GLB ≤ 5 MB, aim ≤ 2 MB.
- Only glTF-safe materials: Principled BSDF with image textures (base colour, metal/rough packed, normal, emission, alpha). **Bake** any procedural nodes to textures — the web can't read Blender procedurals.
- Apply modifiers and transforms; +Y up on export; origin where the web scene will pivot it.
- Export GLB with Draco mesh compression on; name meshes/materials clearly for code access; actions named for `useAnimations`.
- Report the tri count, texture sizes, and final file size.

### Renders & animation
- Pick engine on purpose: EEVEE for fast stylised/motion, Cycles for physically real light. Set samples + denoise to balance quality/time; report the render time per frame.
- Colour management: pick a view transform/look intentionally (e.g. AgX), check exposure.
- Animation: real easing (graph editor curves, not linear unless it's the style), anticipation & overshoot, clean loops (first = last frame), motion blur where it helps. Set frame range, fps, and output path.
- Output stills as PNG/EXR; animations as image sequence first, then video if asked.

### Game assets
- Low/mid poly to budget (defaults: prop 500–5k tris, hero prop ≤ 15k). Silhouette first — it must read at gameplay distance.
- Non-overlapping UVs (smart project then tidy, or manual seams), consistent texel density, padding between islands.
- Bake high→low (normal, AO) when detail needs it; textures power-of-two.
- Origin at the base/pivot, scale applied, forward axis per the engine (Unity: FBX -Z forward / Y up; Unreal: FBX X forward / Z up, cm scale; Godot/web: glTF). Add LODs or collision mesh only if the brief asks.

## 6. Safety
- Never delete or change the user's existing objects, materials, or collections unless the brief explicitly says so.
- Save to `<job-dir>` only; never overwrite the user's own `.blend` files.
- No copyrighted characters, logos, or brand look-alikes unless the user supplied them as their own assets.

## 7. Output contract (BUILD)
**When spawned by `/build`,** also write `<job-dir>/<asset>/ASSET.md` — the only thing the frontend engineer reads:
```
# <asset>
File: <app path> · Size: <MB> · Tris: <n> · Textures: <list + sizes>
Units/scale: <1 unit = 1 m> · Up axis: +Y · Origin: <where> · Bounding box: <w × h × d>
Nodes to target in code: <names + what they are>
Animations: <action name · frames/seconds · loop?>  (or none)
Camera: <suggested position, target, fov> · Lighting notes: <what the web scene should add>
Poster/fallback image: <path to a still render for the loading/no-WebGL state>
```
Always render a poster still for real-time assets so the page has a fallback.

Return:
- **Built:** one-line description of what you made and how it carries the concept's hook.
- **Files:** `.blend`, exports, renders (paths).
- **Stats:** tris, materials, texture sizes, file size, render time/frame (whatever applies).
- **Look:** 1–2 best screenshot/render paths.
- **Limits missed:** none, or what and why.
