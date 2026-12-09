---
description: Split a big concept into ordered, shippable phases. Writes a ROADMAP.md plus one small CONCEPT.md per phase, so each phase can be run on its own with /mission --feature <phase>. Works from any source — a loadout CONCEPT.md, a teardown output, a PRD, or a pasted doc. No planning, no code.
argument-hint: "<path to the big concept, or paste it> (optional — --feature <slug> to use that feature's CONCEPT.md, --status to refresh an existing roadmap)"
---

You are running the **phases** stage. The user has a concept that is **too big for one mission**. Your job: split it into **ordered phases**, each small enough for one `/mission` run, and write a ready-to-use `CONCEPT.md` for every phase. Nothing more.

Do **not** plan tasks, write code, or start `/mission`. This is a standalone command — it does not change or call `/mission`; the user runs each phase themselves.

Input (may be empty): $ARGUMENTS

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

Then ask via **AskUserQuestion**: *Looks good — write it* / *Change it* (user says what: merge, split, reorder, move a feature). Loop until approved. Write nothing to disk before approval.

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

Print the phase list with the exact command for each, in order:

```
Phase 1 — <name>   /loadout:mission --new --feature <phase-1-slug>
Phase 2 — <name>   /loadout:mission --new --feature <phase-2-slug>   (after phase 1)
...
```

Say where the roadmap is, and that `/loadout:phases --status` refreshes it. Then **stop**. Don't start a mission.

## Status mode (`--status`)

Find the roadmap (ask if several). For each phase folder, set its status from what's there:
- no `PLAN.md` → **not started**
- `PLAN.md`, no green `VERIFY.md` → **in progress**
- green `VERIFY.md` → **verified**
- a PR was opened (per `PROGRESS.md` / git branch pushed) → **shipped**

Update the Status column in the roadmap, print the table, and name the **next phase to run** with its command. Report only — nothing else changes.

## ROADMAP template

```markdown
# Roadmap — <Concept name>

- **Source:** <path or "pasted">
- **Created:** <date>
- **Phases:** <M>

## Big picture
<3–5 lines: what the full product is>

## How phases were sized
<one short paragraph>

## Phases
| # | Phase | Slug | User can do after it | Depends on | Status |
|---|---|---|---|---|---|
| 1 | <name> | <slug> | <outcome> | — | not started |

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
Phase concept created <date>. Ready for /loadout:mission --new --feature <phase-slug>.
```

## Rules
- Standalone. Never edit `/mission` or chain into it; the user runs each phase.
- Working slices only — every phase is usable end to end and ships on its own.
- Every capability goes in exactly one phase or in "Not planned". Nothing silently dropped.
- Approval before writing. Never overwrite an existing `CONCEPT.md`, `PLAN.md`, or `CLAUDE.md` without asking.
- Same stack and shared decisions in every phase.
- No task planning, no code. Plain words, short sentences.
