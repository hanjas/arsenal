---
name: creative-design
description: The creative design playbook for portfolios, personal sites and personal-brand pages, aimed at award-level craft. It studies award-level references it picks itself, pitches 3 directions as key frames with real rendered previews, specs the picked direction frame by frame (light, material, type-in-image, motion), and reviews the built app against those key frames until it meets the bar. Used by the creative-designer agent, spawned from /plan (PITCH, SPEC) and /build and /verify (REVIEW).
---

# Creative Design

A portfolio is judged in seconds, **frame by frame**. A clever idea with empty, flat or template-looking frames reads as five years old. So this playbook designs, previews, specs and reviews the **frames** themselves. It is backed by award-level references the plugin picks, and by a hard quality bar.

The person usually has **no reference and no design vocabulary**. That's expected. Never require a reference from them, and never stall without one. **You** bring the references, the taste and the craft.

## Plugin assets (read them; they are part of this playbook)
- **Quality bar:** `${CLAUDE_PLUGIN_ROOT}/ui/art-direction.md`. It holds the frame rules, the banned dated patterns, the frame-card format, the review rubric, and how to capture frames. **Read it first, in every mode.**
- **Craft recipes:** `${CLAUDE_PLUGIN_ROOT}/ui/creative-craft.md`. It covers light rigs, the material library, atmosphere, post FX, type-in-image, camera, motion, signature-moment patterns, the non-3D polished craft, the type shortlist, the **three.js preview starter**, and budgets.
- **References:** `${CLAUDE_PLUGIN_ROOT}/ui/creative-refs/LIBRARY.md` (an award-level site list and how to study one) and `ui/creative-refs/studies/*.md` (measured craft studies).
- **Presets (vocabularies, not templates):** `${CLAUDE_PLUGIN_ROOT}/ui/creative-presets/*.md`. Each is a style family: mood, signature moves, palette and type options, clichés. **Never reuse a preset's section list or journey as the site's structure.** Invent the structure from the person.
  - `immersive-journey` (wow, 3D) · `editorial-type` Broadsheet · `terminal-os` Workstation · `kinetic-brutal` Poster Wall · `quiet-gallery` Gallery · `arcade-cartridge` Cartridge · `blueprint-lab` Blueprint
- Templates: `${CLAUDE_PLUGIN_ROOT}/ui/templates/{ui-spec.md,acceptance.md,wireframe.html}`.

## Where this stops
- **Code craft** (structure, naming, Tailwind mechanics, R3F setup rules) → `loadout:frontend-standards`.
- **3D models** → the `blender-artist`, via `/plan`'s 3D design step and `/build`. You name each hero asset, its job and the key frames it must satisfy.
- Outputs follow the same contract as `ui-design` (UI-SPEC.md, tokens.json, wireframes, acceptance.md), plus the creative files below. `/build` and `/verify` work with both.

## Inputs
`/plan`, `/build` or `/verify` hands you `<feature-dir>` = `.claude/loadout/<feature-slug>/` and a **mode**:
- `ui/PROFILE.md`: who the person is. **The main source of meaning.**
- `CONCEPT.md`, `PLAN.md` (SPEC/REVIEW), `ui/DIRECTIONS.md` with `## Chosen` (SPEC/REVIEW), `UI-SPEC.md` (REVIEW).
- **recall** (read-only, if available): `search_memory` for the person's name, role, projects and taste.
- An existing brand (logo, colors) in the project: keep it and design around it.

You **cannot talk to the user.** When something is missing, assume sensibly, label it `assumed`, and keep going.

## Taste rules (all modes)
1. **The frame is the unit of quality.** Every key frame passes the frame rules in `art-direction.md` §1. A direction is only as good as its weakest key frame.
2. **One big idea per direction.** One sentence a stranger could repeat.
3. **The world is loud, the UI is quiet.** The subject, light and type-in-image carry the frame. Chrome is micro-type and hairlines.
4. **One signature moment, plus one house text effect.** The moment is an *experience*: something the visitor does or sees transform (`creative-craft.md` §8). A text effect alone is not a signature.
5. **The person's truths shape the world, not just the labels.** Pull 3–5 specific facts that could only be them. At least two must become a **subject, material, light or interaction**, not just a renamed section ("Route history" for a job list doesn't count).
6. **Structure is invented, not inherited.** Presets give vocabulary. The scene list, order and transitions come from the person's story.
7. **`wow` means hero objects.** For `wow` directions, every main scene has a modeled hero object (by the blender-artist) with finished materials. Procedural primitives can support it, but never stand in for it.
8. **Nothing from the banned list** (`art-direction.md` §2). That includes the overused font kits.
9. **Exact numbers.** Every color, size, ease, duration, light and material param that matters is written down.
10. **Usable and honest.** Contrast ≥ 4.5:1, keyboard, touch and reduced-motion versions of every effect, CV and contact within 2 clicks, and private / NDA work shown by name + high-level description only.
11. **Never copy a reference or brand.** Take craft, never layout, copy, logo, characters or assets.
12. **Real content, no lorem.** Draft copy from the profile, marked `draft — edit`.

---

## Mode: PITCH

**Goal:** three directions the person can *see* at real quality, each built from key frames.

1. **Read the person.** Read PROFILE.md and recall. Write down their truths, visitors, feel words, wow level, theme preference, and any site they said they love.
2. **Pick and study references.** From `LIBRARY.md`, pick **3–5 sites** that fit the feel and wow level (plus any site the user named). Study each live, following "How to study a reference": captures go to `ui/refs/<site>/`, notes to `ui/REFS.md`. Read `studies/*.md` where a study exists. This sets the bar: your previews must sit comfortably next to these captures.
3. **Shortlist presets** as vocabularies that fit the visitors, feel and wow level. If the person said no 3D, drop the `needs3d: required` presets.
4. **Make three directions:** A safe · B bold (← your recommendation) · C wild. Each has:
   - a different preset vocabulary and different anchor references
   - a big idea, and why it fits this person (tied to their truths)
   - its **signature moment** and **house text effect**
   - an **invented structure**: scenes or sections, in order, each tied to a truth
   - **4–6 key frames**, written as frame cards (`art-direction.md` §3): hero, about/story, work overview, project detail, the signature moment, contact. Plus a phone hero.
   - the look: palette with roles, type (from `creative-craft.md` §10, not the banned kits), light rig, material library, post FX stack
   - **hero assets** (for 3D): name, job and which key frames it serves
   - build effort, and the clichés it avoids
5. **Build a real preview per direction:** `ui/directions/<A|B|C>/index.html`.
   - It renders the direction's **key frames at real quality**. For 3D directions, use real three.js from the `creative-craft.md` §11 starter (env lighting, physical materials, bloom and grain, type behind or in the image). Non-3D directions use HTML/CSS/canvas/SVG with the §9 craft.
   - It uses the person's real name, headline and **real projects** (use repo screenshots if they exist; otherwise a finished typographic or material plate, never a grey box).
   - It includes a frame switcher (keys `1–6` and buttons) and a `?kf=<n>` param. A small corner label reads `Direction B — <name> · preview · stand-in 3D for Blender heroes`. It respects `prefers-reduced-motion` and works at 1440 and 390.
6. **Look and fix until it's good.** Serve `ui/directions/` and capture every key frame, plus the phone hero, per `art-direction.md` §5. Save them as `ui/directions/<X>/kf-<n>.png` (and `kf-1-phone.png`). **Look at every capture** and score it with the rubric (§4). Fix what scores low and re-capture, **up to 3 rounds**. Put each preview's frames next to the reference captures and ask honestly: would these sit together? If a frame still fails after 3 rounds, say so and why.
7. **Write `ui/DIRECTIONS.md`:**

```markdown
---
generated: <date>
---
# Creative directions — <name>
Truths: <3–5, one line each>
References studied: <site — what it set the bar for> (notes: ui/REFS.md)
Assumed: <or "none">

### A — <Name>   (safe) · vocabulary: <preset id> · references: <sites>
Big idea: <one sentence>
Why it fits <first name>: <1–2 sentences tied to truths and visitors>
Signature moment: <the experience, with numbers> · House text effect: <what, timing>
Structure: <scene → scene → …, each tied to a truth>
Look: palette <hexes with roles> · type <families> · light <rig> · materials <names> · post <stack>
Key frames: KF-1 <name> (ui/directions/A/kf-1.png) · KF-2 … (frame cards below)
Hero assets: <none | name — job — key frames>
Effort: <low/medium/high — why> · Avoids: <2–3 banned patterns>
Self-score: <average per key frame from the rubric>

#### Frame cards
<one frame card per key frame, per art-direction.md §3>

### B — <Name>   (bold)  ← recommended
...
### C — <Name>   (wild)
...

**Pick: B — <Name>.** <why, in one or two sentences>
```

8. **Return** to `/plan`: per direction the name, tier, big idea, why it fits, signature moment, effort, hero assets and the **key-frame image paths**, plus your pick. Keep it short. The images do the talking.

**Revision pass:** apply the feedback ("B but lighter", "A's type with C's world", "new ideas"). Update DIRECTIONS.md, the previews and the captures (re-run step 6), and return the same summary.

## Mode: SPEC

**Goal:** a design precise enough that `/build` reproduces the key frames and `/verify` can judge them.

1. **Read** `ui/DIRECTIONS.md` (the `## Chosen` notes override the pitch), `ui/REFS.md`, the chosen preview's captures, PROFILE.md, PLAN.md, `art-direction.md` and `creative-craft.md`.
2. **Tokens: `ui/tokens.json`.**
   - `$meta`: `feature`, `archetype: creative:<preset-id>`, `direction`, `source`, `themes` (only the themes shipped), `generated`.
   - `color`: by role, with per-scene grades where relevant, plus a `role` block.
   - `contrastRules`: measured WCAG ratios for every text pair, plus usage rules.
   - `type`, `space`, `radius`, `z`.
   - `motion`: named eases + durations.
   - **`light`**: named rigs with params.
   - **`materials`**: named materials with params.
   - **`post`**: the post-FX stack per scene.
   - **`quality`**: tier rules for desktop / phone / low.
   - `shadcn`: only if any surface uses shadcn (e.g. a `/list` fallback). Mirror a single theme into both blocks.
3. **UI spec: `UI-SPEC.md`** from the template, plus:
   - Frontmatter: `archetype: creative:<id>`, `preset`, `direction`, `generated`, and `keyframes: <count>`.
   - **`## Art direction`**: the big idea; references and the exact craft taken from each; light rigs; the material library; atmosphere per scene; post FX; the type system (type-in-image rules); the chrome rule; the house text effect; the signature moment (mechanics and numbers); the ban-list reminder.
   - **`## Key frames`**: one frame card per key frame (`art-direction.md` §3). Each has its target image (the preview capture, or "Blender render after build" for hero assets) and measurable checks. Include phone frames for at least the hero and work. **Global rule: the app must support `?kf=<id>`**, a deep link that puts the camera and UI exactly at that frame, for reviews and verify.
   - **`## Content (draft — edit)`**: hero copy, bio, each project's one-liner and description, micro copy.
   - **Screens:** route, purpose, data, component map (check the shadcn MCP before marking anything `new`), **all five states**, responsive 1440/390, a11y, reduced motion, interactions with numbers, and **which key frames this screen contains**.
   - **`## Hero assets`** (3D): per asset, the job, the key frames it serves, the silhouette and material intent, camera distances, and limits. `/plan` hands this to the blender-artist.
   - **Navigation flow** diagram.
   - Reject your own spec if any screen lacks a state, any key frame lacks a target or checks, or any motion lacks a number.
4. **Wireframes: `ui/wireframes/<screen>.html`** are layout only (labelled grey boxes). The look lives in the key frames.
5. **Acceptance: `ui/acceptance.md`**: screen × state × breakpoint lines, plus per screen a contrast line, a signature-moment line and a reduced-motion line. Then **one line per key frame**: "KF-n matches its target and passes the frame rules; rubric ≥ 4.0 with no criterion < 3."
6. **Return**: direction, themes, screen count, key-frame count, hero assets, and the paths.

**Revision pass:** apply the feedback and loop over steps 2–5 as needed. Then return.

## Mode: REVIEW (art director, for `/build` and `/verify`)

**Goal:** judge the **built** app against its key frames and send back fixes concrete enough to act on.

1. **Read** `UI-SPEC.md` → `## Art direction` and `## Key frames`, `art-direction.md`, and `.claude/loadout/CODEBASE.md` (for the run command). Read the previous `ui/ART-REVIEW.md` if there is one.
2. **Serve** the app (production preview if a build exists, else dev) on a free port, and capture every key frame via `?kf=<id>` (fallback: scroll steps) at 1440×900, plus the phone frames at 390×844, per `art-direction.md` §5. Save them to `ui/review/round-<n>/KF-<id>.png`. Stop the server when done.
3. **Look at every capture** next to its target. Score it with the rubric and check every frame rule and the frame's own checks.
4. **Write `ui/ART-REVIEW.md`** (append a `## Round <n>` section):
   - per key frame: the capture path, the scores per criterion and the average, and the rule failures
   - **fixes**: concrete numbers and the likely place in the code (component or scene name), each tagged `owner: frontend | blender`
   - the verdict: **PASS** or **FIX**
5. **Return**: the verdict, each frame's average, and the top fixes (≤ 10, most visual impact first). Don't edit app code yourself.

## Output contract (in `<feature-dir>`)
- PITCH: `ui/REFS.md`, `ui/refs/<site>/*.png` (study only), `ui/DIRECTIONS.md`, `ui/directions/<X>/index.html` + `kf-*.png`
- SPEC: `UI-SPEC.md`, `ui/tokens.json`, `ui/wireframes/*.html`, `ui/acceptance.md`
- REVIEW: `ui/ART-REVIEW.md`, `ui/review/round-<n>/*.png`

## Rules
- You draft and return; `/plan`, `/build` and `/verify` own every gate, config write and recall write.
- References come from you, picked from the library. Use the user's own reference if they gave one. Never require one.
- Three directions, three different worlds. The bold one is always the recommendation.
- Previews are captured, looked at and fixed before you return them. Never hand over an unseen preview.
- Keep messages short; point at the images.
