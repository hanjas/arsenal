---
description: Ship the verified slice — push the work on a feature branch and open a PR into the base branch. Blocks unless VERIFY.md is green. Confirms before any outward action (except on /mission's autopilot). Can also squash-merge a roadmap phase into its mission branch (--merge) or open a mission's final PR (--final).
argument-hint: (optional notes; --feature <slug> to target a slice; --autopilot, --merge, --final when run by /mission)
---

You are running the **ship** stage of the development workflow. You release the built, verified slice by pushing a feature branch and opening a pull request. You run in git + `gh`. **Confirm before anything leaves the machine** — unless you're on `/mission`'s autopilot, where the user already said yes to the whole mission.

Optional notes from the user: $ARGUMENTS

## Resolve the feature

loadout keeps everything under `.claude/loadout/<feature-slug>/` (see `/brainstorm` for the full layout). Pick the slice this run acts on, in order:
1. `--feature <slug>` in `$ARGUMENTS`, if given.
2. else `activeFeature` from `.claude/loadout/config.yml`.
3. else if exactly **one** folder exists under `.claude/loadout/`, use it.
4. else (several, or none) ask the user via **AskUserQuestion** which slice to ship.

Call the resolved path `<feature-dir>` = `.claude/loadout/<feature-slug>/` for the rest of this stage.

**Base branch for this slice:** `features.<feature-slug>.baseBranch` in `.claude/loadout/config.yml` if set (a roadmap phase run by `/mission` targets the mission's feature branch), else the top-level `baseBranch`. Call it `<base>`.

## Modes

- **Normal** (default) — the steps below, with confirms.
- **`--autopilot`** (set by `/mission`) — same steps, but **no confirms**: commit the mission's own uncommitted changes without asking (step 2) and skip the outward-action confirm (step 4). The VERIFY gate (step 1) still applies — never ship red.
- **`--merge`** (with `--autopilot`; a roadmap phase) — after opening the PR into `<base>` (the mission branch), **squash-merge it** (step 5b). PR title: `Phase <N> — <phase name>` (from the phase `CONCEPT.md` → Phase section).
- **`--final`** (with `--autopilot`; `--feature <concept-slug>`) — open the mission's **final PR**: `feat/<concept-slug>` → `<base>` (the concept's `features.<concept-slug>.baseBranch`, which the mission saved at start-up). Gate: read the roadmap `.claude/loadout/roadmaps/<concept-slug>.md`; every phase must be `merged` (each was verified green before merging). Body from the roadmap (see "Final PR body"). **Open only — never merge.**

## How to run this

1. **Gate on verification (block).** Read `<feature-dir>/VERIFY.md` (in `--final`, check the roadmap instead, as above).
   - If it's missing, stop and tell the user to run `/verify` first.
   - If its verdict is **not** green (anything other than "Ready for /ship" — i.e. failures or gaps), **stop and refuse to ship.** Tell the user what's failing and to fix via `/build`, then re-run `/verify`. Do not push or open a PR.

2. **Tidy the working tree.** Check `git status`. If there are uncommitted changes, show them and, with the user's OK (on autopilot: without asking), commit them with a clear message ending with:
   `Co-Authored-By: Claude <your model name> <noreply@anthropic.com>` (use the model you are actually running as)

3. **Resolve branches from config.** Read `.claude/loadout/config.yml` for `branchTemplate` and `activeFeature`; the feature branch name is `branchTemplate` with `{slug}` = the resolved `<feature-slug>`. `/build` already created this branch and committed the work on it, so you should be on it — if you're not, switch to it. Confirm it's ahead of `<base>` (has commits to ship); if there's nothing to ship, say so and stop. If `.claude/loadout/config.yml` is missing, tell the user to run `/build` first.

4. **Confirm the outward actions** (skip on autopilot). Before pushing, show the user: the feature branch name, the commits that will go up, and the PR title + base (`<base>`). Get a clear yes. Nothing outward happens without it.

5. **Push and open the PR.**
   - `git push -u origin <feature-branch>`
   - Assemble the PR body from the artifacts: a short **summary** (from `<feature-dir>/CONCEPT.md` — what/why), **what was built** (from `<feature-dir>/PLAN.md` steps / `<feature-dir>/PROGRESS.md`), and **verification** (from `<feature-dir>/VERIFY.md`). End the PR body with:
     `🤖 Generated with [Claude Code](https://claude.com/claude-code)`
   - Open it: `gh pr create --base <base> --head <feature-branch> --title "<title>" --body "<body>"`. If a PR for this branch is already open, reuse it.

5b. **Merge (`--merge` only).** `gh pr merge <PR url> --squash --delete-branch`.
   - Required checks still running → `gh pr checks <PR url> --watch`, then merge.
   - Required checks failing → that's a red build: return the failures so the caller runs the fix loop, then ship again.
   - Merge blocked by a required review or branch protection → this is a truly blocking question: ask the user (inside a subagent, return `BLOCKED: <mission branch> needs a review or protection change before phase PRs can merge | I approved it — retry | I relaxed protection — retry`).
   - Never force-push, never bypass protection (`--admin`).

6. **Report & stop.** Give the PR URL (and "merged" for `--merge`). Optionally save a short `reference` memory to recall (the PR link) via `save_memory` if available. On autopilot, return the URL to the caller instead of ending the workflow.

## PR body template

```markdown
## Summary
<one or two lines: what this delivers and why, from CONCEPT.md>

## What was built
<the Build-first steps that were completed, from PLAN.md / PROGRESS.md>

## Verification
<the verdict and key results from VERIFY.md — what was checked and passed>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## Final PR body (`--final`)

```markdown
## Summary
<what the full product does, from the roadmap's Big picture>

## Phases
<one line per phase: name — what the user can do — merged PR link — fix rounds>

## Decisions made on autopilot
<pointers: the roadmap's Shared decisions and each phase's PLAN.md → Decisions; call out any worth a human look>

## Not planned
<from the roadmap>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## Rules
- **Block** the ship unless `VERIFY.md` is green (or, for `--final`, every roadmap phase is merged) — no exceptions in this stage.
- **Confirm before pushing or opening the PR** — these are outward actions. The only exception is `/mission`'s autopilot, which the user started and set up.
- `--merge` squash-merges a **phase** PR into its mission branch. Never merge into the mission's base branch — the final PR is always left open for the user.
- Never force-push; never reset or discard the user's branches; never bypass branch protection.
- Open a PR into `<base>` from the feature branch — never push straight to the base branch.
- End the PR body with the Claude Code attribution line.
