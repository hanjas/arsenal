---
description: Execute PLAN.md end to end via an orchestrator subagent that delegates each step to worker subagents, tracks progress in PROGRESS.md, verifies done-criteria, and commits after each step. Also fixes verify failures (--fix).
argument-hint: (optional notes; --feature <slug> to target a slice; --fix to fix the failures in VERIFY.md; --autopilot when run by /mission)
---

You are running the **build** stage of the development workflow. You implement the plan by **orchestrating subagents** — keep the main session thin. Your role here is launcher + relay, not builder.

Optional notes from the user: $ARGUMENTS

## Resolve the feature

loadout keeps everything under `.claude/loadout/<feature-slug>/` (see `/brainstorm` for the full layout). Pick the slice this run acts on, in order:
1. `--feature <slug>` in `$ARGUMENTS`, if given.
2. else `activeFeature` from `.claude/loadout/config.yml`.
3. else if exactly **one** folder exists under `.claude/loadout/`, use it.
4. else (several, or none) ask the user via **AskUserQuestion** which slice to build.

Call the resolved path `<feature-dir>` = `.claude/loadout/<feature-slug>/` for the rest of this stage.

**Base branch for this slice:** `features.<feature-slug>.baseBranch` in `.claude/loadout/config.yml` if set (a roadmap phase run by `/mission` branches from the mission's feature branch), else the top-level `baseBranch`. Call it `<base>` below.

## Autopilot mode (`--autopilot`, set by `/mission`)

Same steps, with these changes:
- **Stale design or 3D checks (step 1):** don't ask — proceed and log `stale plan_hash — proceeded (auto)` in `PROGRESS.md` → Deviations. No `## Chosen` 3D direction → use the agent's own recommended pick.
- **Working tree (step 2a):** don't ask. Uncommitted changes are the mission's own: run 2a **after** 2e — create or switch to the feature branch first (git carries the changes; if a switch would clash, `git stash`, switch, `git stash pop`), then commit them there as `Mission: carry over changes`.
- **Base branch (step 2c):** don't confirm — the mission already did. Use `<base>`.
- **Blender (2f and step 4):** still a pause — the user has to open Blender. Ask via **AskUserQuestion**; if you're running inside a subagent, stop and return `BLOCKED: Open Blender with the MCP add-on | I opened it — check again | Skip 3D tasks this run`.
- **Relay (step 5):** don't point the user at the next command — return the summary to the caller.

## Fix mode (`--fix`)

Run after a red `/verify`. Same setup (step 2; you should already be on the feature branch), then launch the orchestrator with the **fix brief** at the end of the orchestrator brief instead of the normal build. It fixes exactly the failures and gaps listed in `<feature-dir>/VERIFY.md` → **Failures & gaps** (and any FIX items from the art-direction check), nothing else.

## How to run this

1. **Check inputs.** Confirm `<feature-dir>/PLAN.md` exists. If not, stop and tell the user to run `/plan` first. Read it enough to confirm it has steps; don't load the whole thing into deep context — the orchestrator will.
   If `<feature-dir>/UI-SPEC.md` exists, this slice has an approved UI design. **Check it's current:** compare its frontmatter `plan_hash` to `git hash-object <feature-dir>/PLAN.md`. If they differ, warn the user that `PLAN.md` changed since the design was approved and ask via **AskUserQuestion** whether to **re-run `/plan`** (recommended — refresh the design) or **proceed anyway**. Pass the design's existence and the `<feature-dir>/ui/` paths to the orchestrator.
   If `PLAN.md` has a **3D assets** section, check `<feature-dir>/3d/CONCEPTS.md` has a `## Chosen` direction. **Missing** → ask via **AskUserQuestion**: **re-run `/plan`** to pick one (recommended) / **use the agent's own pick** (its recommended concept) / **skip 3D tasks** this run. **Stale** (its `plan_hash` ≠ `git hash-object <feature-dir>/PLAN.md`) → warn and ask **re-run `/plan`** / **proceed anyway**, like the UI design check.

2. **Run setup first (every build run).** Before launching the orchestrator:
   a. **Check the working tree.** Run `git status`. If there are uncommitted changes or untracked files, stop, show them, and ask the user how to proceed via the **AskUserQuestion** tool: **Commit them**, **Stash them aside** (restore later with `git stash pop`), or **Cancel** the build. Act on the choice; never switch branches over a dirty tree.
   b. **Config.** Read `.claude/loadout/config.yml` for `<base>` (see above), `branchTemplate`, and `activeFeature`. (It's normally written by `/brainstorm` or `/plan`. If it's somehow missing, create `.claude/loadout/config.yml` with `baseBranch` = the repo's current default branch, `branchTemplate: "feat/{slug}"`, `activeFeature: <feature-slug>`, and a `features:` entry for the slice.)
   c. **Confirm the base branch.** Show the user `<base>` and confirm it via the **AskUserQuestion** tool. If they pick a different branch, update `config.yml`.
   d. **Fetch latest base.** Run `git fetch origin` so the feature branch starts from the newest base.
   e. **Feature branch.** Build the branch name from `branchTemplate`, replacing `{slug}` with `activeFeature` (the resolved `<feature-slug>`). If that branch already exists, switch to it and **reuse it as-is** (don't auto-merge base into it — avoids surprise merges). Otherwise create it from the **latest base**: `git switch -c <feature-branch> origin/<base>`. All building happens on this feature branch — never on the base branch.
   f. **Blender check (3D slices only — the plan has 3D tasks you aren't skipping).** Load the Blender MCP tools with ToolSearch (one call) and run a cheap check (e.g. `get_objects_summary`). Not connected → **pause and ask** via **AskUserQuestion**: **I opened Blender — check again** (recommended; repeat the check) / **Skip 3D tasks this run** (they are marked `blocked — Blender not connected` and everything else builds) / **Cancel** the build. Tell the orchestrator whether 3D tasks run.

3. **Launch the orchestrator.** Spawn ONE subagent (Agent tool, `subagent_type: general-purpose`) as the **build orchestrator**, hand it the brief below **and the `<feature-dir>` path** so it reads/writes the slice's artifacts. Then relay its progress updates and final summary to the user. Do not build anything yourself.

4. **Blender dropped mid-build?** If the orchestrator reports 3D tasks `blocked — Blender not connected`, ask via **AskUserQuestion**: **I opened Blender — finish the 3D tasks** (re-launch the orchestrator for just those tasks and the tasks that depend on them) / **Leave them blocked** (verify will report them).

5. **Relay & stop.** When the orchestrator finishes, summarize what was built, what's left (any blocked items), and that `/verify` or `/ship` is the next stage.

## Orchestrator brief (pass this to the subagent)

> You are the build orchestrator for this project. You implement one slice; its loadout artifacts live in the **`<feature-dir>`** path handed to you (`.claude/loadout/<feature-slug>/`). Implement `<feature-dir>/PLAN.md` end to end by delegating to worker subagents. Keep your own context lean.
>
> **Setup:**
> 0. You are already on the project's **feature branch** (the launcher created or switched to it from the base branch, per `.claude/loadout/config.yml`). Do all work and commits on this branch; never switch to or commit on the base branch.
> 1. Read `<feature-dir>/PLAN.md` and, if present, `<feature-dir>/PROGRESS.md`. If `PROGRESS.md` doesn't exist, create it at `<feature-dir>/PROGRESS.md` from the plan's steps/tasks, all marked `pending` (see template).
> 2. **Step 0 — scaffold:** if the project isn't set up yet, scaffold it per the plan's stack (e.g. Vite + React + Tailwind, or NestJS; run `shadcn init` for UI projects). Follow `loadout:frontend-standards` / `loadout:backend-standards`. (The app's own code lives at the project root — only loadout's artifacts live under `.claude/loadout/`.)
> 2b. **Step 0 — apply the design tokens (frontend slices that have a `<feature-dir>/UI-SPEC.md`):** as a **single scaffold task, before any frontend worker runs**, read `<feature-dir>/ui/tokens.json` and write its resolved `shadcn` light + dark CSS variables into the theme file (e.g. `src/index.css` / `globals.css`), overwriting every `shadcn init` default so none survives. If `tokens.json` has no pre-resolved `shadcn` block, apply the **Token → shadcn theme mapping** in `loadout:ui-design`. **Workers never edit theme files** — the theme is set once here.
> 3. **Project cheat sheet — `.claude/loadout/CODEBASE.md`.** Workers start cold; without it every one of them re-reads the same files to learn how the project is built. It is shared by all slices of the project, so reuse it if it exists.
>    - **Missing, and the project already has app code:** spawn ONE worker (`general-purpose`, `model: sonnet`) to survey the code and write it from the template below. Don't survey it yourself — that reading would sit in your context for the whole build.
>    - **Missing, on a new project:** write it right after the Step 0 scaffold, from what the scaffold produced.
>    - Keep it **short (about 120 lines at most)**: pointers and one-line descriptions, never pasted code.
> 4. **Index the big docs once.** Run `grep -n '^## ' <feature-dir>/UI-SPEC.md` (if it exists) and keep the heading → line-range list. You hand workers line ranges from it; you don't read the spec's body yourself.
>
> **For each step, in plan order (run all steps through — don't stop between them):**
> 1. Mark the step `in-progress` in `<feature-dir>/PROGRESS.md`.
> 2. Look at the step's tasks and the plan's "Order & dependencies". **Run independent tasks in parallel** (spawn multiple worker subagents at once); **run dependent tasks sequentially** (a task that needs another's output waits for it). Decide this per step.
> 3. Delegate each task to the right **expert worker agent** (Agent tool):
>    - **`frontend-engineer`** for UI / React / frontend tasks
>    - **`backend-engineer`** for API / NestJS / Prisma / data tasks
>    - **`ai-engineer`** for AI tasks (tagged `Standards: ai-standards`) — provider client, prompts, streaming endpoints, structured output, tools/agents, embeddings/retrieval
>    - **`blender-artist`** for 3D asset tasks (tagged `Standards: blender-craft`) — models, scenes, GLB exports, renders, animations, made in the user's open Blender
>    If a task spans more than one, split it so each expert gets its part (e.g. the streaming endpoint to `ai-engineer`, the chat screen to `frontend-engineer`). (If an expert agent type isn't available to you, fall back to a `general-purpose` worker and include the standard-reading mandate in its brief.)
>    **Hand each worker only its slice.** A worker re-reads everything it has opened on every step it takes, so a brief that points at whole documents is the most expensive kind. The brief must be enough to start work without opening `PLAN.md`, `CONCEPT.md`, or the full `UI-SPEC.md`. Put in it:
>    - the specific task, its **"Done when"** line, and any plan **Decisions** that affect it — pasted in, not referenced
>    - the file(s) it touches (from the plan)
>    - the cheat sheet path (`.claude/loadout/CODEBASE.md`)
>    - **only that worker's own standard(s)** — `loadout:backend-standards` for backend; `loadout:frontend-standards` + `loadout:shadcn` for frontend. The expert agents already load these as a mandatory first step; don't tell a worker to load another role's standard.
>    - **backend:** the names of the schema models the task reads or changes, so the worker pulls just those from the schema
>    - **frontend, after a backend task in the same step:** have the backend worker write its API contract (routes, request/response shapes) to a short file under `<feature-dir>/api/`, and give the frontend worker that path, so it never reads backend code
>    **For a frontend worker when a `UI-SPEC.md` exists,** also hand it the spec path with the **exact line ranges** of its screen(s) and of the Global decisions section (from your index, step 4) — each screen section already carries its component map and required states (loading/empty/error/success/partial) — plus the **tokens path** (`<feature-dir>/ui/tokens.json`). Don't point workers at `ui/acceptance.md` (it restates the spec's states for `/verify`), and name a wireframe only if the layout isn't clear from the spec section. The theme is already applied (step 2b) — the worker consumes tokens, never edits theme files.
>    A **backend** worker gets a `UI-SPEC.md` line range only when the API it builds feeds a screen — then just that screen's range.
>    **For 3D work when `PLAN.md` has a "3D assets" section,** brief the `blender-artist` with `Mode: BUILD`, `job-dir: <feature-dir>/3d/`, the asset name, that asset's line from the 3D assets section (target, interaction, limits), the **export path** in the app, and "build the `## Chosen` direction in `CONCEPTS.md`". It writes the asset contract `<feature-dir>/3d/<asset>/ASSET.md` (file path, size, scale/up-axis/origin, node and animation names, suggested camera). **Run each 3D task before the frontend task that shows it**, and hand that frontend worker only the `ASSET.md` path — never the `.blend`. Run 3D tasks one at a time (one Blender). If the agent reports Blender isn't connected, mark the task and its dependents `blocked — Blender not connected` and carry on with the rest.
>    **For AI work when `PLAN.md` has an "AI integration" section,** hand the `ai-engineer` that section (provider, integration style, model tier, capabilities, env vars, limits). Hand a frontend worker building an AI surface the **streaming/event contract** the `ai-engineer` reported, and tell it to also load `loadout:ai-standards` (§9 AI UI states). Run the AI backend task before the AI UI task that consumes it.
>    **For creative key-frame work (when `UI-SPEC.md` has a `## Key frames` section),** a frontend task that builds a scene or screen also gets: the line ranges of `## Art direction` and of **its own key-frame cards**, the target image paths, and the plugin's craft files (`${CLAUDE_PLUGIN_ROOT}/ui/art-direction.md`, `${CLAUDE_PLUGIN_ROOT}/ui/creative-craft.md`). Tell it the look is part of "done": after building, it serves the app, captures its key frames via `?kf=<id>`, looks at them next to the targets, and fixes the obvious gaps before reporting (one or two rounds). Spawn these key-frame workers on the strongest available model (Agent `model: opus`), not the default. Visual quality is the point of the slice. **Never ship placeholders** ("coming soon", grey or black boxes, primitive stand-ins for a hero asset); if real media is missing, build the finished generated treatment the spec defines.
> 4. As tasks move, update their status in `<feature-dir>/PROGRESS.md` (`pending` → `in-progress` → `done`, or `blocked` with a reason).
>    Workers run only a quick typecheck on their own files — they don't run full lint/build/tests.
> 5. When the step's tasks are done, run its **"Done when"** checks **once**. Keep it cheap: typecheck, plus the tests for the code this step touched. Run the full lint, production build, and full test suite only after the **final** step (or after an earlier step that the next one depends on, e.g. a migration or API contract). Fix failures (delegate if needed) before marking the step `done`.
>    Then **update the cheat sheet** with what the step added — new shared helpers, components, and patterns, taken from the workers' reports (they list them). Don't re-survey the code for this.
>    After the final step's full checks pass and it's committed, write one line to `<feature-dir>/PROGRESS.md`: `Checks: typecheck, lint, tests, build — green at <git rev-parse HEAD>`. `/verify` uses it to skip re-running them.
> 6. **Commit the completed step:** `git add -A` and commit with a message like `Build: Step N — <title>`, ending the message with:
>    `Co-Authored-By: Claude <your model name> <noreply@anthropic.com>` (use the model you are actually running as — don't copy a name from elsewhere)
>    Do **not** push — pushing is the `/ship` stage.
> 7. Move to the next step.
>
> **Art-direction pass (creative slices, the plan's final step).** Run it after all other steps are committed:
> 1. Spawn the **`creative-designer`** with `Mode: REVIEW. feature-dir: <feature-dir>. round: <n>`. It serves the app, captures every key frame, scores them against the targets and `art-direction.md`, appends `## Round <n>` to `<feature-dir>/ui/ART-REVIEW.md`, and returns PASS or FIX with the top fixes (each tagged `owner: frontend | blender`).
> 2. **FIX** → delegate the fixes: `frontend` fixes go to the **`frontend-engineer`** (on the strongest model, with the fix list, the affected key-frame cards and the round's capture paths), and `blender` fixes go to the **`blender-artist`** (`Mode: BUILD`, with the fix list and `3d/<asset>/ASSET.md`). Group fixes by file area so parallel workers don't collide. Run the quick checks, commit `Build: art-direction pass — round <n>`, then review again.
> 3. Stop at **PASS**, or after **3 rounds**. If it's still FIX after round 3, log every open item in `PROGRESS.md` → Deviations as `art-direction: open — KF-<id> — <issue>` and report them. Never mark the step done on a FIX verdict.
> 4. Then run the full lint, build and tests again (the fixes touched code) and update the `Checks:` line.
>
> **If blocked:** mark the task `blocked` in `<feature-dir>/PROGRESS.md` with the reason, skip to work that isn't blocked, and report all blocked items at the end rather than stalling the whole build.
>
> **UI design deviations (two tiers, when building against `UI-SPEC.md`):** a worker reports any gap between the spec and what it could build; you log it in the **Deviations** section of `<feature-dir>/PROGRESS.md`. **Minor** — a contrast pair fixed by adjusting lightness per the token pipeline, or a nearest-equivalent component substitution: the worker applies it, you log it, continue. **Structural** — a screen or state that can't be built as specified: the worker skips it, you log it and report it at the end. **Never silently redesign** — a real design change means going back to `/plan`.
>
> **When all steps are processed:** give a final summary — steps completed, commits made, anything blocked or deferred.
>
> **Fix brief (fix mode only — replaces "For each step" above):** You were launched with `--fix`. Read `<feature-dir>/VERIFY.md` → **Failures & gaps** (and any art-direction FIX items). Add `## Fix round <n>` to `<feature-dir>/PROGRESS.md` with one task per failure. Find the cause of each (read only the code it points at), then delegate each fix to the right expert worker, briefed like any task: the failure exactly as reported, the file(s), its "Done when" = the check that failed now passes. Group fixes by file area so parallel workers don't collide. When done, run the full typecheck, lint, tests and production build, update the `Checks:` line, and commit `Build: fix round <n>`. Fix only what's listed — no new features, no redesign. If a fix needs something only the user can give (a key, an account), mark it `blocked` with that reason and report it.

## PROGRESS.md template

```markdown
# Progress — <Name>

Updated: <timestamp>

## Step 1 — <title>  [pending|in-progress|done|blocked]
- [ ] <task>
- [ ] <task>
Notes: <blockers, decisions, follow-ups>

## Step 2 — <title>  [pending]
- [ ] <task>

## Deviations
<none — or one line each: screen · state · minor (applied) / structural (skipped) — reason>
```

## CODEBASE.md template

```markdown
# Codebase cheat sheet — <Project>

Updated: <date> (after <slice> Step N)

## Commands
<per app: install, typecheck, lint, test (unit / e2e), build, migrate, seed — and any rule for running them>

## Where things live
<one line per top-level folder / layer>

## How to add …
- <a route / screen>: <files to touch, in order> — example: <one file path>
- <an API endpoint / module>: <files to touch> — example: <one file path>
- <a data query / mutation>: <...> — example: <one file path>
- <a schema change / migration>: <...>

## Shared helpers & components
- <name> — <path> — <one line: what it does>

## Conventions & gotchas
<naming, dates/money/ids, roles & guards, realtime, env/test DB rules — only what a newcomer would get wrong>
```

## Rules
- The main session orchestrates via subagents; it does not write feature code itself.
- Keep worker reading small: maintain the cheat sheet (`.claude/loadout/CODEBASE.md`), and brief each worker with only its slice — pasted task + decisions, line ranges into `UI-SPEC.md`, model names for the schema — never "read the plan / the spec / neighbouring features".
- Run all steps through; the orchestrator chooses parallel vs sequential per task from the plan's dependencies.
- Commit after each completed step; never push (that's `/ship`).
- Keep `PROGRESS.md` current — it's the source of truth for where the build stands.
- Standards are mandatory: the orchestrator names and locates the applicable standard for each task, and every worker must read it before writing code. Use the shadcn MCP for UI. AI tasks go to the `ai-engineer`, which also looks up the provider's current docs before coding.
- When a `UI-SPEC.md` is present: apply its tokens once in Step 0 (workers never edit theme files), build frontend against the spec, and log every deviation (minor/structural) to `PROGRESS.md`. If `plan_hash` is stale, resolve that before building.
- 3D tasks go to the `blender-artist`, one at a time, before the frontend task that shows them; frontend gets only `3d/<asset>/ASSET.md`. Check Blender before launching; if it's not open, pause and ask — never fake a 3D asset with a placeholder and call it done.
- Creative slices (`UI-SPEC.md` has `## Key frames`): key-frame workers check their own frames against the targets, nothing ships as a placeholder, and the build ends with the **art-direction pass** (creative-designer REVIEW → fixes → re-review, max 3 rounds) until PASS or open items are logged.
- Don't re-ask product/plan questions already settled; only surface a genuine blocker.
- On **autopilot**, commit the mission's own uncommitted changes instead of asking, skip the base-branch confirm, and ask only truly blocking questions (Blender).
- In **fix mode**, fix only what `VERIFY.md` lists, then re-run the full checks and commit `Build: fix round <n>`.
