---
description: Turn CONCEPT.md's "Build first" slice into a detailed, step-by-step implementation plan (PLAN.md). Runs its own technical clarifying round (or answers it itself on autopilot), then writes the plan. No code.
argument-hint: (optional notes; --ui / --no-ui to force or skip the UI design step; --ai / --no-ai to force or skip the AI integration questions; --3d / --no-3d to force or skip the 3D design step; --creative / --no-creative to force or skip the creative designer for portfolios; --feature <slug> to target a slice; --autopilot when run by /mission)
---

You are running the **plan** stage of the development workflow. You turn the agreed concept into a concrete, step-by-step implementation plan — and nothing more. Do **not** write code or scaffold the project. That is the `/build` stage.

Optional notes from the user: $ARGUMENTS

## Resolve the feature

loadout keeps everything under `.claude/loadout/<feature-slug>/` (see `/brainstorm` for the full layout). Pick the slice this run acts on, in order:
1. `--feature <slug>` in `$ARGUMENTS`, if given.
2. else `activeFeature` from `.claude/loadout/config.yml`.
3. else if exactly **one** folder exists under `.claude/loadout/`, use it.
4. else (several, or none) ask the user via **AskUserQuestion** which slice to plan.

Call the resolved path `<feature-dir>` = `.claude/loadout/<feature-slug>/` for the rest of this stage.

## Autopilot mode (`--autopilot`, set by `/mission`)

Same steps, but you make the calls instead of the user. Everything below in "How to run this" still applies except:
- **Clarifying round (step 2):** don't ask. For each question you'd have asked, pick the answer yourself from — in order — `CONCEPT.md`, the roadmap's **Shared decisions** (the phase `CONCEPT.md` links it), earlier phases' `PLAN.md` Decisions, `.claude/loadout/CODEBASE.md` and the existing code, the standards' defaults, and recall. Write each in **Decisions** as `topic → choice (auto: why)`.
- **Ask only what's truly blocking** — something only the user can give and a guess would be wrong or costly: a secret or API key, an account, a paid-provider choice with no default, or a real fact about the person (creative slices: never invent projects, roles, links or contact details). Ask it via **AskUserQuestion**; if you're running inside a subagent, stop and return `BLOCKED: <question> | <option A> | <option B> …` instead.
- **Creative about-you (step 2):** fill what you can from recall and `CONCEPT.md`; choose feel / wow level / theme yourself from the concept; ask only for missing real facts (as above). Skip the "save to recall" offer.
- **Creative direction (2b):** take the agent's recommended direction. Still look at its key frames yourself and re-spawn PITCH once if they're flat or empty against `art-direction.md`. Write `## Chosen` with `(auto)`.
- **Plan approval (step 4):** don't wait for a thumbs-up. Self-check the plan (every "Build first" item has a step, every step has a "Done when", order makes sense) and persist it.
- **UI design (step 6):** you approve it. Review the designer's summary against the slice (every screen and state covered, tokens resolved); if something is clearly missing, re-spawn once with that feedback; then persist.
- **3D concept (6b):** take the agent's recommended concept; write `## Chosen` with `(auto)`. Blender not connected is a blocking question (the user has to open it).
- **Later phases of a roadmap stay consistent.** If an earlier phase of the same roadmap already has them, **reuse, don't redesign**: tell the designer to keep that phase's `ui/tokens.json`, archetype/preset (and the creative `## Chosen` direction) and only design this phase's new screens; reuse the earlier `3d/CONCEPTS.md` `## Chosen` direction for new 3D assets. Skip the creative pitch (2b) and the 3D pitch (6b) when a chosen direction exists.
- **Stop (step 7):** don't tell the user to run `/build` — return to the caller with the paths.

## How to run this

Work conversationally, across turns. Keep context light — this stage only produces `PLAN.md`.

1. **Read the input.** Read `<feature-dir>/CONCEPT.md` if it exists, and **plan only its "Build first" slice** — ignore the "Later" list except to avoid design dead-ends. If there's no `CONCEPT.md`, plan from whichever of these you have, in order:
   - A **change description** given directly (in `$ARGUMENTS`, or handed over by `/mission` on its change track). This is a modification to an existing repo — there's no concept to read; plan the change itself. The scaffold (`.claude/loadout/<feature-slug>/` + `config.yml`) has already been ensured by the caller, so don't re-create it; just read enough of the existing codebase to scope what the change touches, and plan that. No `CONCEPT.md` is required or written.
   - A **pasted concept**: run the **shared scaffold step** from `/brainstorm` now (derive the slug, create `.claude/loadout/<feature-slug>/` + `config.yml`, offer the `CLAUDE.md` seed), write the pasted concept to `<feature-dir>/CONCEPT.md`, and continue planning its "Build first" slice.
   - **Nothing** (no `.claude/loadout/` folder and no description/paste): stop and tell the user to run `/brainstorm` first (or `/mission`).

2. **Clarifying round — always, one question at a time.** Regardless of what brainstorm covered, run your own round of **technical / implementation** questions using the **AskUserQuestion** tool, **one question per call**, each with 2–4 suggested options (the user can pick "Other" to type their own). Wait for each answer before the next. Ask only questions that materially change the plan — never re-ask product/scope questions already settled in `CONCEPT.md`. Typical topics:
   - Auth approach (e.g. JWT vs session vs none for now)
   - Database choice + hosting (Postgres vs MongoDB; local vs hosted)
   - Key libraries / patterns where there's a real fork (state management, data fetching, validation)
   - API shape or integration details
   - Anything ambiguous that affects structure or order
   Record every answer as a decision.

   **AI integration questions (AI slices only).** Decide whether they apply:
   - Read `.claude/loadout/config.yml` → `features.<feature-slug>.ai.mode` if present. `always` → ask; `never` → skip; `auto` (default/absent) → ask **only if the slice involves AI** — the concept/change mentions an LLM, AI, chat or assistant, agents, generation, summarization, classification, embeddings, semantic search, or RAG, or the codebase already has an AI module in scope. `--ai` in `$ARGUMENTS` forces it on; `--no-ai` forces it off.
   - **If they apply,** add these to the same one-at-a-time round (skip any the concept or existing codebase already answers — e.g. a provider SDK already in `package.json`):
     - **Provider** (e.g. Anthropic, OpenAI, Google, self-hosted)
     - **Integration style** — provider's official SDK directly (recommended default) vs. a framework (LangChain, Vercel AI SDK, …) and why
     - **Capabilities** the slice needs (multiSelect): streaming chat, structured output, tool use / agent loop, embeddings + retrieval (RAG)
     - **Limits** — per-user rate limit and max input/output size, if not obvious from the concept
     Don't ask the user for an exact model ID — record the model *tier* if they care (e.g. "fast/cheap" vs "most capable"); the build looks up the current ID from the provider's docs.

   **3D questions (3D slices only).** Decide whether they apply:
   - Read `.claude/loadout/config.yml` → `features.<feature-slug>.3d.mode` if present. `always` → ask; `never` → skip; `auto` (default/absent) → ask **only if the slice needs 3D content** — the concept/change mentions 3D, a 3D model/object/scene, GLB/glTF, three.js / React Three Fiber, WebGL, a product viewer/configurator, a 3D hero, or a rendered image/animation made in 3D. `--3d` in `$ARGUMENTS` forces it on; `--no-3d` forces it off.
   - **If they apply,** add these to the same one-at-a-time round (skip any the concept already answers):
     - **The 3D assets** — what each one is and where it shows (e.g. "hero object on the landing page", "rotating product in the viewer")
     - **Target** per asset — real-time on the page (GLB) / pre-rendered image or video / both
     - **Interaction** — static, auto-rotate/loop animation, scroll-driven, user can orbit/drag, configurable parts
     - **Limits** — e.g. "fast on mobile" (defaults: ≤ 2 MB GLB, ≤ 100k tris per hero), or a video length/size
     - **Feel** — mood/brand words, must-keep colours or shapes, references

   **About-you questions (creative slices only).** Decide whether this is a creative slice:
   - Read `.claude/loadout/config.yml` → `features.<feature-slug>.ui.designer` if present. `creative` → yes; `standard` → no; `auto` (default/absent) → yes **only if the slice is a portfolio, personal site, personal-brand page, or a showcase for one person or a small studio**. `--creative` in `$ARGUMENTS` forces it on; `--no-creative` forces it off. If the UI design step is off (`ui.mode: never` / `--no-ui`), it's off too.
   - **If it applies,** learn about the person. Most people have no reference and don't know what design they want, so **never ask them for a reference or a style**. Ask about *them*, and the creative designer brings the ideas.
     a. **Look first.** Search **recall** (`search_memory`: their name, role, projects, preferences) if available, and read `CONCEPT.md`. Show a short "Here's what I know about you" list (5–8 lines).
     b. **Ask only what's missing**, in the same one-at-a-time round (AskUserQuestion, options drafted from what you found, and "Other" is always there):
        - **What you do**: a one-line headline (offer 2–3 drafts from recall/concept).
        - **Projects to show**: multiSelect from the projects you found. Then ask which of them are **private / NDA** (shown by name + high-level description only).
        - **Who visits most**: clients / recruiters & hiring managers / peers & award juries / a mix.
        - **Feel** (multiSelect, up to 2): calm & premium / bold & loud / playful / techy & precise.
        - **How big a wow**: *Wow* (3D, heavy motion, longer build) / *Polished* (strong motion, no 3D) / *Simple & fast*.
        - **Light or dark**: dark / light / no preference (the designer decides).
        - **Contact & links** to show: email, socials, CV file. Ask in plain text if recall doesn't have them.
        - **Optional, last:** "Is there any website you love the look of? Skip if none; I'll bring award-level references myself." Never push for one.
        - **Things to show off**: anything visual they own that could become a material or subject (photos, sketches, paintings, music, products, a logo, a city they love). Ask in plain text, once. These make the world personal.
        If a project has no one-liner, year, role or link in recall/concept, ask once in plain text: "Paste anything about these projects: one line each, links, years."
     c. **Write `<feature-dir>/ui/PROFILE.md`**: name, headline, location(s), visitors, feel, wow level, theme preference, projects (name · one-liner · year · role · stack · links · screenshot path if the repo has one · `private: true/false`), contact & links, anything they love or hate, and the source of each fact (`recall` / `concept` / `asked`). Include **only things that will be public on the site**; this folder may be committed.
     d. Offer once to save new lasting facts about the person to **recall** (`type: user`). Save only on a yes.

2b. **Creative direction (creative slices only).** The direction decides the stack and whether 3D is needed, so it's picked **before** the plan is drafted.
   - **Pitch — you own the gate (the agent can't talk to the user):**
     a. Spawn the **`creative-designer`** agent with `Mode: PITCH. feature-dir: <feature-dir>`. It loads `loadout:creative-design`, reads `ui/PROFILE.md`, **picks and studies 3–5 award-level references itself** (from the plugin's library, plus any site the user named), and returns 3 directions (safe / bold ← recommended / wild). Each direction has 4–6 **key frames**: a real preview at `<feature-dir>/ui/directions/<X>/index.html` (three.js for 3D) and captured frames `kf-*.png` it has already looked at and fixed. This takes a while; tell the user it's studying references and rendering previews.
     b. **You present.** Look at the key-frame images yourself (Read them) so your summary is honest. Then show each direction short (name, tier, big idea, why it fits them, signature moment, effort, hero assets) with its **key-frame image paths** and preview path. Offer to open the previews in the browser (`open` on macOS, `xdg-open` on Linux) and do it on a yes. Ask via **AskUserQuestion**: A / B / C (the agent's pick first, marked Recommended). The user may type a mix or changes ("B but light", "A's type with C's world"). If they want new ideas, or if *you* judge that a direction's frames look empty, flat or dated against `${CLAUDE_PLUGIN_ROOT}/ui/art-direction.md`, re-spawn in PITCH mode with that feedback before asking.
     c. **On a pick, persist:** add `## Chosen` at the bottom of `<feature-dir>/ui/DIRECTIONS.md` with the letter, name and any user notes. If the repo is or may become public, suggest adding `.claude/loadout/*/ui/refs/` to `.gitignore` (reference captures are for study only).
   - **Follow-ups the direction raises:** if the chosen direction lists **hero assets** (every `wow` direction does), treat the slice as a 3D slice; hero assets are required, not optional, and can't be replaced with procedural primitives. Ask any 3D questions not already answered by the direction (it already names the assets, feel and key frames, so usually only limits). Ask any technical question it raises (e.g. a WebGL library). Same one-at-a-time round.

3. **Apply the standards.** Use `loadout:frontend-standards` and `loadout:backend-standards` for project structure, file layout, and conventions, so the plan's file hints match how the code will actually be organized. For AI slices also apply `loadout:ai-standards`: plan the `src/ai/` module, the env vars (key + `AI_MODEL`), the streaming contract, the mocked-client tests, and the AI UI states, and tag those tasks `Standards: ai-standards` so `/build` routes them to the `ai-engineer`.
   For 3D slices: plan one task per asset tagged `Standards: blender-craft` (routed to the `blender-artist`), naming the export path in the app (e.g. `public/models/<asset>.glb`, or `public/media/` for renders). Plan the frontend task that shows it **after** it, tagged `frontend-standards` (its §10 covers 3D on the web). Fill the plan's **3D assets** section.
   For creative slices: plan the frontend work **scene by scene / key frame by key frame** (not as generic "sections"), include the `?kf=<id>` deep-link task early (reviews depend on it), and end with a final step **"Art-direction pass"**. Its Done when: "creative-designer REVIEW verdict PASS: every key frame ≥ 4.0, no criterion < 3, no frame-rule failure (max 3 review rounds)".

4. **Draft a detailed step-by-step plan** (see template) and show it inline for the user's thumbs-up. Each step breaks into tasks, each task names the **file(s)** it touches and the step has a **"Done when"** check. Note the **order/dependencies** between steps and which **standards** apply.

5. **On approval, persist the plan.**
   - Write the plan to **`<feature-dir>/PLAN.md`**.
   - **3D slices:** write/merge a `3d:` block into `features.<feature-slug>.3d` in `.claude/loadout/config.yml` (`mode`, `assets` — name + target each).
   - **AI slices:** write/merge an `ai:` block into `features.<feature-slug>.ai` in `.claude/loadout/config.yml` (`mode`, `provider`, `integration`, `capabilities`) and save the provider/integration choice to **recall** (`type: decision`, `importance: 3`, `project_ref` = the concept name) if available.
   - Save a short summary to **recall** via `save_memory` (`type: project`, `title`: "<name> — plan", `importance: 4`, `project_ref` = the concept name) if recall is available; skip silently if not.

6. **UI design step (frontend slices only).** Decide whether to run it:
   - Read `.claude/loadout/config.yml` → `features.<feature-slug>.ui.mode` if present. `always` → run; `never` → skip; `auto` (default/absent) → run **only if the slice touches frontend** (UI files, routes, or components in scope, or the plan/concept mentions screens/pages). Skip backend-only work and small tweaks that reuse existing patterns. `--ui` in `$ARGUMENTS` forces it on; `--no-ui` forces it off.
   - **If skipping:** say so in one line and go to step 6b.
   - **Bring your own design:** if the user supplied a Figma link or screenshots (in `$ARGUMENTS` or the feature's `ui.references`), tell the designer to skip wireframing and extract the spec from those.
   - **Pick the designer.** Creative slice (step 2) → the **`creative-designer`** with `Mode: SPEC`. It designs from the chosen direction in `ui/DIRECTIONS.md`, frame by frame, with `## Art direction`, `## Key frames` (each with a target image and checks) and the `?kf=<id>` rule. When presenting it for approval, show the key-frame targets again next to the screen list. Otherwise → the **`ui-designer`**.   - **Run the designer — you own the approval gate (it can't talk to the user):**
     a. Spawn the chosen designer agent (Agent tool) with the "Build first" slice from `PLAN.md`, the `<feature-dir>` path, any reference, and the feature's `ui.*` config (plus `Mode: SPEC` for the creative designer). The ui-designer loads `loadout:ui-design`, and the creative-designer loads `loadout:creative-design`. Each drafts the design and **returns a summary + paths**.
     b. **You present** that summary and the wireframe paths to the user and collect feedback. On change requests, **re-spawn** the designer with the feedback (it loops over wireframes + spec only). Repeat until the user approves.
     c. **On approval, persist:** confirm the designer wrote `<feature-dir>/UI-SPEC.md` and `<feature-dir>/ui/{tokens.json, acceptance.md, wireframes/*.html}`. Stamp `UI-SPEC.md`'s frontmatter `plan_hash` = `git hash-object <feature-dir>/PLAN.md`. Write/merge the `ui:` block into `features.<feature-slug>.ui` in `.claude/loadout/config.yml` (`mode`, `designer` (`creative` / `standard`), `archetype`, `preset`, `direction` (creative only), `references`, `designSystem`). Save the archetype/preset (or creative direction) choice to **recall** (`type: decision`, `importance: 3`, `project_ref` = the concept name) if available.

6b. **3D design step (3D slices only — when the plan has a 3D assets section).** The visual idea is picked now, so `/build` can run without stopping.
   - **Check Blender.** Load the Blender MCP tools with ToolSearch (one call) and run a cheap check (e.g. `get_objects_summary`). Not connected → tell the user to open Blender with the MCP add-on and ask via **AskUserQuestion**: *I opened it — check again* / *Skip 3D pitch for now* (the plan keeps its 3D tasks; re-run `/plan` later to pick the idea). Don't block the rest of the plan.
   - **Brief.** Write `<feature-dir>/3d/BRIEF.md` from the 3D answers (job, viewer & moment, target, interaction, limits, feel, must keep, references) — one block per asset, plus the slice's UI tokens/palette if `UI-SPEC.md` exists so the 3D matches the app. **Creative slices:** each asset block also carries its `## Hero assets` entry from `UI-SPEC.md`, the **key frames it serves** (frame cards + target image paths), the light rig and material library from `## Art direction`, and the reference craft notes path (`ui/REFS.md`). The blender-artist's 3 concepts must all fit those key frames.
   - **Pitch — you own the approval gate (the agent can't talk to the user):**
     a. Spawn the **`blender-artist`** agent with `Mode: PITCH. job-dir: <feature-dir>/3d/`. Each of its 3 concepts is one **visual direction covering every asset** in the slice, so they look like one family.
     b. **You present** the 3 concepts short (name, tier, one-line idea, why it fits) and ask via **AskUserQuestion**: A / B / C (agent's pick first, marked Recommended). The user may type a mix or changes. If they want new ideas, re-spawn with their feedback.
     c. **On a pick, persist:** record it under `## Chosen` at the bottom of `<feature-dir>/3d/CONCEPTS.md` (with any user notes) and stamp its frontmatter `plan_hash` = `git hash-object <feature-dir>/PLAN.md`. Don't edit `PLAN.md` here (it would make the UI design's `plan_hash` stale) — the plan's 3D section already points at `3d/CONCEPTS.md`.
   - **Remind:** tell the user to have Blender open when `/build` runs.

7. **Stop.** Tell the user the plan (and the UI design / 3D concept, if they ran) is saved, name the paths, and that `/build` is the next stage. Do not start building.

## PLAN.md template

```markdown
# Plan — <Name>

## Source
From CONCEPT.md — "Build first" slice.

## Decisions
<each technical decision from the clarifying round: topic → choice>

## AI integration
<AI slices only — omit otherwise. Provider · integration style (SDK / framework) · model tier · capabilities (streaming, structured output, tools, RAG) · env vars · streaming/event contract · limits (rate, input/output size) · live smoke test flag>

## 3D assets
<3D slices only — omit otherwise. Chosen direction: see `3d/CONCEPTS.md` → `## Chosen`. Per asset: name · where it shows · target (GLB / render / video) · interaction · limits (tris, MB, texture size, length) · export path in the app>

## Steps

### Step 1 — <title>
- <task>
    · <file or module it touches>
- <task>
    · <file or module it touches>
- Done when: <concrete, checkable criteria>
- Standards: <frontend-standards / backend-standards / ai-standards / blender-craft — any that apply>

### Step 2 — <title>
- ...

## Order & dependencies
<which steps must come before which, and why>

## Risks / open questions
<anything that could trip up the build>

## Status
Plan created <date>. Ready for /build.
```

## Rules
- Plan only the **Build first** slice; never the full vision.
- Always run the clarifying round via AskUserQuestion, one question at a time — but don't re-ask what `CONCEPT.md` already answers. On **autopilot**, answer it yourself, log every choice in Decisions, and ask only truly blocking questions; you also own every approval (plan, UI design, creative direction, 3D concept).
- For AI slices (per `ai.mode` / `--ai` / `--no-ai`), include the AI integration questions, fill the plan's **AI integration** section, and apply `loadout:ai-standards`. Never pin an exact model ID in the plan.
- No code, no scaffolding of the app — only the plan (the `.claude/loadout/` scaffold is fine to create when a concept was pasted).
- Don't write `PLAN.md` or save to recall until the user approves the drafted plan (the one exception: about-you facts the user said yes to saving in step 2d).
- Run the **UI design step** (ui-designer agent) for frontend slices per the feature's `ui.mode` / `--ui` / `--no-ui`. The agent drafts and returns; **you** own its approval gate (present, collect feedback, re-spawn until approved) — never let it converse with the user directly. Persist `UI-SPEC.md`, the feature's `ui:` config, and `plan_hash` only after approval.
- For creative slices (portfolios / personal sites, per `ui.designer` / `--creative` / `--no-creative`), ask the about-you questions (recall first; a reference is optional, never required), write `ui/PROFILE.md`, and run the **creative direction** pitch (the designer studies references itself and shows key frames) before drafting the plan. Then the `creative-designer` (not the `ui-designer`) writes the UI design frame by frame, and the plan ends with an **Art-direction pass** step. `wow` directions require Blender hero assets. **You** own both gates.
- For 3D slices (per `3d.mode` / `--3d` / `--no-3d`), include the 3D questions, fill the plan's **3D assets** section, and run the **3D design step**: the `blender-artist` pitches 3 directions and **you** own the pick. Never let it talk to the user directly.
- Keep it concise and concrete.
