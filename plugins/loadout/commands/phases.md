---
description: Split a big concept into ordered, shippable phases. Writes a roadmap (also the live progress tracker) plus one small CONCEPT.md per phase. Run it on its own, then run all phases with /mission --roadmap <slug> (or one at a time with /mission --feature <phase>). /mission also calls it on autopilot after a brainstorm. Works from any source — a loadout CONCEPT.md, a teardown output, a PRD, or a pasted doc. No planning, no code.
argument-hint: "<path to the big concept, or paste it> (optional — --feature <slug> to use that feature's CONCEPT.md, --status to refresh an existing roadmap)"
---

You are running the **phases** stage. The user has a concept that is **too big for one mission**. Your job: split it into **ordered phases**, each small enough for one `/mission` run, and write a ready-to-use `CONCEPT.md` for every phase. Nothing more.

Do **not** plan tasks, write code, or start `/mission`. Run on its own, it stops after writing the roadmap and the user runs the phases. `/mission` also calls it on autopilot (see **Autopilot mode** below).

Input (may be empty): $ARGUMENTS

## Autopilot mode (`--autopilot`, called by `/mission`)

`/mission` calls this right after a brainstorm, with `--autopilot --feature <slug> --mission-branch <branch>`. Same steps, with these changes:
- **Step 1:** the source is `.claude/loadout/<slug>/CONCEPT.md`. Don't ask which one. Use `<slug>` itself as `<concept-slug>` (don't derive a new one), so the roadmap, the mission branch and the concept folder share one name.
- **Step 2:** don't ask clarifying questions — decide yourself from the concept, the code and the standards, and write each choice in the roadmap's **Shared decisions** as `topic → choice (auto: why)`. Ask only if it's truly blocking (something only the user can give) — then stop and return `BLOCKED: <question> | <options>`.
- **Size check first.** If the whole concept fits in **one** phase by the sizing rule in Step 3, write nothing and return exactly **`SINGLE`**. Mission then runs it as one slice.
- **Step 4:** no approval. Show the table and the sizing paragraph as information, then write the files.
- **Step 5:** don't offer the `CLAUDE.md` seed. In each phase's `features:` entry also write `baseBranch: <mission-branch>`, so the phase branches from and merges back into the mission branch. Set the roadmap's **Mission branch** line to `<mission-branch>` and its **Base** line to the concept's `features.<slug>.baseBranch` (or the top-level `baseBranch`).
- **Step 6:** don't print commands or stop — return exactly **`ROADMAP <roadmap path>`**.

## Step 1: Find the big concept

Use the first that applies:
1. A **file path** in `$ARGUMENTS` → read it (any format: `CONCEPT.md`, `REPORT.md`, PRD, spec, notes).
2. **Pasted text** in `$ARGUMENTS` → use it as is.
3. `--feature <slug>` → read `.claude/loadout/<slug>/CONCEPT.md`.
4. Nothing given → look for candidates: `.claude/loadout/*/CONCEPT.md` and `.claude/teardown/*/{CONCEPT.md,REPORT.md}`. One found → confirm it with the user. Several → ask which one via **AskUserQuestion**. None → ask the user to paste it or give a path.

If the source has a folder of extra files next to it (e.g. a teardown's `rebuild/` with `features.md`, `data-models.md`, `api.yaml`, `flows.md`), read those too — they make better phases.

Derive `<concept-slug>`: short kebab-case name of the concept (e.g. "Acme Project Manager" → `acme-pm`). Keep it short; it prefixes every phase slug.

**If `.claude/loadout/roadmaps/<concept-slug>.md` already exists**, ask via **AskUserQuestion**: *Show status* (go to "Status mode") / *Re-split not-started phases only* / *Cancel*. Never redo phases that already have a `PLAN.md`.

## Step 2: Map the whole concept

Before splitting, list (in your head or a short draft, not to disk):
- **Capabilities**: every user-facing feature.
- **Entities**: the data models and how they relate.
- **Dependencies**: what needs what (e.g. "comments needs tasks", "everything needs auth").
- **Shared base**: things almost every feature needs (auth, app shell, layout, the core entity).

If something important is unclear and changes the split (e.g. "is multi-tenant needed from day one?"), ask it via **AskUserQuestion**, one question at a time, with 2–4 options. Ask only what changes the split.

## Step 3: Split into phases (working slices)

Rules for every phase:
- **Usable end to end.** UI + API + data together. After the phase ships, the user can try something real. Never a "backend only" or "frontend only" phase.
- **No setup-only phase.** Phase 1 is the thinnest useful slice that *includes* the shared base — e.g. "sign up, log in, and create/see projects", not "set up the project".
- **Builds only on earlier phases.** A phase may depend on any earlier phase, never a later one.
- **Sized for one mission.** You decide the size from the concept. Good rule of thumb for one phase: about 2–5 screens, about 3–12 endpoints, 1–4 new entities, and a plan of up to ~6 build steps. Split anything bigger. Merge tiny phases that can't stand alone.
- **Riskiest early.** Put the hard or uncertain parts (real-time, payments, AI, tricky integrations) as early as their dependencies allow, so surprises show up soon.
- **Nothing lost.** Every capability from Step 2 lands in exactly one phase, or in an explicit **Not planned** list.

## Step 4: Show the roadmap and get approval

Show it inline as a table plus one short paragraph on **how you sized phases and why**:

| # | Phase | What the user can do after it | Depends on | Size |
|---|---|---|---|---|

Then ask via **AskUserQuestion**: *Looks good — write it* / *Change it* (user says what: merge, split, reorder, move a feature). Loop until approved. Write nothing to disk before approval. (Autopilot: no approval — see above.)

## Step 5: Write the files (on approval)

Phase slug: `<concept-slug>-p<N>-<short-name>`, e.g. `acme-pm-p1-auth-projects`.

1. **Roadmap** → `.claude/loadout/roadmaps/<concept-slug>.md` (template below).
2. **One folder per phase** → `.claude/loadout/<phase-slug>/CONCEPT.md` (template below). Don't overwrite an existing `CONCEPT.md` without asking.
3. **Config** → `.claude/loadout/config.yml`:
   - If missing, create it the way `/brainstorm`'s shared scaffold step does (`baseBranch` from the repo's default branch, `branchTemplate: "feat/{slug}"`) and set `activeFeature` to phase 1.
   - If present, leave `activeFeature` as it is.
   - Add a `features:` entry per phase: `createdAt: <today>`, `roadmap: <concept-slug>`, `phase: <N>`.
   - Offer the `CLAUDE.md` seed the same way the shared scaffold step does (opt-in; never overwrite).
4. **Leave the source untouched.** Don't edit or move the big concept file.
5. **Recall** — if available, `save_memory` (`type: project`, `title`: "<concept name> — roadmap", `importance: 4`, `project_ref` = the concept name, content = phase list in one line each). Skip silently if not.

## Step 6: Hand off and stop

Print the phase list, then the two ways to run it:

```
Phase 1 — <name>
Phase 2 — <name>   (after phase 1)
...

All phases on autopilot:  /loadout:mission --roadmap <concept-slug>
One phase at a time:      /loadout:mission --feature <phase-slug>
```

Say where the roadmap is, and that `/loadout:phases --status` refreshes it. Then **stop**. Don't start a mission.

## Status mode (`--status`)

Find the roadmap (ask if several). For each phase folder, set its status from what's there:
- no `PLAN.md` → **pending**
- `PLAN.md`, `PROGRESS.md` missing or unfinished → **building**
- built, no `VERIFY.md` → **verifying**; red `VERIFY.md` → **fixing**
- green `VERIFY.md` → **verified**
- PR open (check `gh pr list --head feat/<phase-slug>`) → **shipped**; PR merged → **merged**

`/mission` uses the same statuses (plus `planning`) while it runs the phases.

Update the Status column in the roadmap, print the table, and name the **next phase to run** with its command. Report only — nothing else changes.

## ROADMAP template

```markdown
# Roadmap — <Concept name>

- **Source:** <path or "pasted">
- **Created:** <date>
- **Phases:** <M>
- **Base:** <the branch the final PR targets — set by /mission, or "—">
- **Mission branch:** <feat/<concept-slug>, or "—" until /mission runs it>
- **App:** <URL while /mission keeps it running, or "—">
- **Final PR:** <URL, or "—">

## Big picture
<3–5 lines: what the full product is>

## How phases were sized
<one short paragraph>

## Phases
| # | Phase | Slug | User can do after it | Depends on | Status | Fix rounds | PR |
|---|---|---|---|---|---|---|---|
| 1 | <name> | <slug> | <outcome> | — | pending | — | — |

Status: `pending → planning → building → verifying → fixing → verified → shipped → merged`. This table is the live progress tracker — `/mission` updates it as it runs and reads it to resume.

## Not planned
<capabilities left out on purpose, and why>

## Shared decisions
<things every phase must keep consistent: stack, auth style, naming, core entities>
```

## Phase CONCEPT.md template

Same shape as `/brainstorm`'s `CONCEPT.md`, so `/plan` and `/mission` read it as normal, plus a **Phase** section:

```markdown
# Concept — <Concept name>: Phase <N> — <phase name>

## Phase
- Phase <N> of <M> · roadmap: `.claude/loadout/roadmaps/<concept-slug>.md`
- Depends on: <earlier phase slugs, or "none">
- Done when: <1–3 user-visible checks>

## One-liner
<this phase in one sentence>

## Problem
<what this phase solves for the user>

## Users
<who uses it>

## Full vision
<2–4 lines on the whole product, for context only — see roadmap>

## Build first
<exactly this phase's scope — every feature, screen, and endpoint in it>

## Later
<what later phases cover (name the phase), plus anything explicitly out>

## Data model (sketch)
- Already exists (from earlier phases): <entities>
- New or changed in this phase: <entities and fields>

## Stack
- Frontend: <per frontend-standards — same for every phase>
- Backend: <per backend-standards — same for every phase>
- Database: <same for every phase>

## Key screens / surfaces
<only this phase's screens and API surfaces>

## Open questions
<only ones that matter for this phase>

## Status
Phase concept created <date>. Ready for /loadout:mission --feature <phase-slug> (or the whole roadmap with /loadout:mission --roadmap <concept-slug>).
```

## Rules
- Never start a mission yourself. Standalone, you stop after writing; on autopilot, you return `SINGLE` or `ROADMAP <path>` to `/mission`.
- Working slices only — every phase is usable end to end and ships on its own.
- Every capability goes in exactly one phase or in "Not planned". Nothing silently dropped.
- Approval before writing (skipped on autopilot). Never overwrite an existing `CONCEPT.md`, `PLAN.md`, or `CLAUDE.md` without asking.
- Same stack and shared decisions in every phase.
- No task planning, no code. Plain words, short sentences.
