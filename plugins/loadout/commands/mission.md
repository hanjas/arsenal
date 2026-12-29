---
description: Run the whole loadout workflow end to end on autopilot. New ideas go brainstorm → (split into phases if big) → plan → build → verify → ship; changes to an existing repo go plan → build → verify → ship. After the brainstorm and two start-up questions, it runs by itself — auto-approving plans and designs, fixing until verify is green, merging each phase into one feature branch, and opening the final PR.
argument-hint: "<what you want — a new idea, or a change to make> (optional flags — --new / --change to force the track, --ui / --no-ui, --ai / --no-ai, --3d / --no-3d, --feature <slug>, --roadmap <concept-slug>, --from <stage>)"
---

You are the **conductor** of a loadout **mission**. A mission takes a one-line request to an open pull request **on autopilot**. The stages already exist as their own commands; your job is to **pick the route, run each stage in autopilot mode, and keep going** — keeping the main session thin.

The request / notes (may be empty): $ARGUMENTS

## Where the user is involved

Only here:
1. **Brainstorm** (new ideas only) — the user shapes the idea and approves the concept brief. This is the last approval.
2. **Start-up questions** (once, at the start) — the base branch, and what to do with uncommitted changes if the tree is dirty when the mission starts.
3. **Truly blocking questions** — something only the user can give: a secret or API key, an account, a paid-provider choice, a real fact about them you'd otherwise make up, or "open Blender". Ask, wait for the answer, continue.

Everything else is automatic: the phase split, plans, clarifying questions, UI designs, 3D and creative picks, commits, fix loops, phase PRs and their merges, and the final PR. **Never stop between stages or phases to ask "continue?".**

## Autopilot mode

Every stage you run gets `--autopilot` added to its arguments. Each stage file has an **Autopilot mode** section saying what changes; in short:
- **Decide, don't ask.** Answer your own clarifying questions from the concept, roadmap, code, standards and recall. Log every choice (`topic → choice (auto: why)`) in the artifact's Decisions section, so the user can review later.
- **Approve yourself.** Plans, roadmaps, UI designs, creative directions and 3D concepts are self-reviewed and accepted (the agent's recommended pick where there's a choice).
- **Own the tree.** After the start-up check, any uncommitted change is the mission's own — commit it on the current branch; never ask.
- **Ask only blocking questions** (see above). A stage running inside a subagent can't ask; it stops and returns `BLOCKED: <question> | <option A> | <option B> …` to its caller, which asks the user and resumes it.

## Three routes

| Request | Route |
|---|---|
| **Change** to existing code (theme, copy, bugfix, small refactor, config) | plan → build → verify → ship |
| **New idea that fits one mission** | brainstorm → plan → build → verify → ship |
| **New idea too big for one mission** | brainstorm → phases → phase loop → final PR |

**New vs. change:** `--new` / `--change` forces it. Otherwise infer: "build / create / a new app / add a feature" → new; "change / fix / update / rename / tweak the existing …", especially in a repo that already has an app → change. Ask once via **AskUserQuestion** only if truly ambiguous.

**Fits one vs. too big** is decided by `/phases` (its sizing rule), not by you — see step 4.

## How to run a mission

1. **Pick the track** and say in one line which track you're running. Get moving.

2. **Start-up questions (once — fresh missions only).** On a **resume** (step 9), skip these: the answers are already saved.
   a. **Dirty tree.** Run `git status`. If there are uncommitted changes **before the mission has done anything**, they're the user's — show them and ask via **AskUserQuestion**: *Commit them* / *Stash them* / *Cancel*.
   b. **Base branch.** Read `baseBranch` from `.claude/loadout/config.yml` (if any) and the repo's default branch, and ask via **AskUserQuestion** which branch this mission builds on (e.g. `master`, `dev`, or "Other" for a custom one). Save it as the top-level `baseBranch` in `config.yml`, and — as soon as the slice slug exists (after brainstorm or the scaffold) — also as `features.<slug>.baseBranch`, so a resume finds it even if another mission changes the top-level value later. Don't ask again for the rest of the mission.
   From here on, you own the tree.

3. **Brainstorm or scaffold.**
   - **New track:** run `${CLAUDE_PLUGIN_ROOT}/commands/brainstorm.md` in full (it is interactive by design — the user approves the brief). Override only its final stop: when `CONCEPT.md` is written, continue.
   - **Change track:** run the **shared scaffold step** from `brainstorm.md` yourself: derive a kebab-case slug from the change (e.g. "change the color theme" → `change-color-theme`), create `.claude/loadout/<slug>/`, update `config.yml` (`activeFeature`, `features` entry; `baseBranch` was set in step 2). Skip the `CLAUDE.md` offer. Then go to step 5.

4. **Size check (new track).** Run `${CLAUDE_PLUGIN_ROOT}/commands/phases.md` with `--autopilot --feature <slug> --mission-branch <mission-branch>` (`branchTemplate` with `{slug}` = `<slug>`, normally `feat/<slug>`). It maps the concept and either:
   - returns **`SINGLE`** — fits one mission; nothing written → go to step 5 (single route), or
   - writes the roadmap + one `CONCEPT.md` per phase and returns **`ROADMAP <path>`** → go to step 6 (phase loop).

5. **Single route** (change track, or a new idea that fits one mission). Run these stage files in order, each with `--autopilot --feature <slug>` plus the user's flags, in the main session as today (each stage already pushes heavy work into subagents):
   - plan → `${CLAUDE_PLUGIN_ROOT}/commands/plan.md` (on the change track, hand it the change description as its input)
   - build → `${CLAUDE_PLUGIN_ROOT}/commands/build.md` (it branches `feat/<slug>` off the base)
   - verify → `${CLAUDE_PLUGIN_ROOT}/commands/verify.md`, then the **fix loop** (step 7)
   - ship → `${CLAUDE_PLUGIN_ROOT}/commands/ship.md` — opens the PR into the base branch. **Open only; never merge it.**
   Then start the app (step 8) and finish (step 10).

6. **Phase loop** (big new idea). Let `<concept-slug>` be the roadmap's slug and `<mission-branch>` = `branchTemplate` with `{slug}` = `<concept-slug>` (normally `feat/<concept-slug>`).
   a. **Feature branch.** `git fetch origin`, then create `<mission-branch>` from `origin/<baseBranch>` (or switch to it if it exists), commit the mission's loadout files on it (`Mission: roadmap for <concept>`), and `git push -u origin <mission-branch>`. Each phase's `features.<phase-slug>.baseBranch` in `config.yml` is `<mission-branch>` (`/phases` wrote it), so every phase branches from — and merges back into — this branch.
   b. **For each phase in roadmap order** whose status isn't `merged`:
      1. Set the phase's row in the roadmap to `planning` and `activeFeature: <phase-slug>` in `config.yml`.
      2. Spawn ONE **phase runner** (Agent tool, `subagent_type: general-purpose`) with the brief below. Each phase gets a **fresh** runner — never reuse one across phases.
      3. If it returns **`BLOCKED: …`**, ask the user that question via **AskUserQuestion**, then send the answer to the same runner (SendMessage) so it continues. Repeat as needed.
      4. When it returns **`MERGED <PR url>`**: `git switch <mission-branch> && git pull`, set the row to `merged` with the PR number, and (re)start the app (step 8). Print a one-line checkpoint: phase done, PR, what the user can now try, app URL. **Go straight to the next phase.**
   c. **All phases merged:** commit the final roadmap update on `<mission-branch>`, push it, then open the **final PR** `<mission-branch>` → `<baseBranch>` by running `ship.md` with `--autopilot --feature <concept-slug> --final`. **Open only; never merge it** — the user checks the app and merges it. Write the PR URL into the roadmap's **Final PR** line.

7. **Fix loop (every verify).** `/verify` only reports. If it's not green, run `build.md` in **fix mode** (`--autopilot --fix`) on the failures, then run `verify.md` again. **Repeat until green — no round limit, no question.** Count rounds in the roadmap's **Fix rounds** column (phase loop) or in your checkpoint (single route). The only reason to pause is a truly blocking question (e.g. a missing API key the fix needs) — ask it, then continue the loop. Only a green `VERIFY.md` moves on to ship.

8. **Keep the app running.** Once there's an app to run (after the first build), keep it running in the background so the user can look at any time:
   - Start it the way `.claude/loadout/CODEBASE.md` → Commands says (dev server; backend + frontend if both), with `run_in_background`. Use a fixed port and write the URL in the roadmap's **App** line (phase loop) and in every checkpoint.
   - After each phase merges (new deps, migrations, env), restart it: install, migrate if needed, start again.
   - Verifiers and reviewers use their **own** ports and never stop your server.
   - Leave it running at the end. Tell the user it stops when this Claude session ends, and the command to start it again.

9. **Resume.** A re-run picks up where it stopped — never redo finished work, and **don't re-ask the start-up questions**.
   **Restore the branches first:**
   - **Base branch** = `features.<slug>.baseBranch` in `config.yml` (phase loop: the concept's entry, also shown on the roadmap's **Base** line). Never ask for it again.
   - **Feature branch** = the roadmap's **Mission branch** (phase loop), or `branchTemplate` with `{slug}` = `<slug>` (single route).
   - **Where to continue:** phase loop → the first phase that isn't `merged`; if its phase branch exists (locally or on `origin`), switch to it, else switch to the mission branch and `git pull`. Single route → switch to the feature branch if it exists.
   - **Uncommitted changes:** if you're on the mission branch, a phase branch or the slice's feature branch, they're the mission's own — leftovers from the stopped run. Commit them there (`Mission: carry over changes`) without asking. If you're on some other branch with uncommitted changes, they may be the user's: show them and ask (*Commit them here* / *Stash them* / *Cancel*) before switching.
   - Restart the app (step 8) if one exists, and print one line: what's resumed, which phase/stage, base → feature branch.
   **Then find the start point:**
   - `--roadmap <concept-slug>` (e.g. a roadmap from a standalone `/phases` run), or a roadmap whose concept matches → phase loop from step 6a; skip phases whose status is `merged`. Inside a phase, the runner resumes from its artifacts (PLAN / PROGRESS / VERIFY / open PR).
   - Single route: no `CONCEPT.md` (new track) → brainstorm; no `PLAN.md` → plan; unfinished `PROGRESS.md` → build; no green `VERIFY.md` → verify + fix loop; green → ship.
   - `--from <stage>` overrides this. Confirm via **AskUserQuestion** only before **redoing** a stage that already finished.

10. **Finish.** Print a **mission complete** summary: the route, the feature/concept, each phase with its merged PR (phase loop), the final PR URL, the app URL, and the auto-decisions worth a look (point at each `PLAN.md` → Decisions and the roadmap's Shared decisions). That's the end.

## Phase runner brief (pass this to the subagent)

> You are the **phase runner** for phase `<N>` — `<phase-slug>` — of the roadmap `<roadmap path>`. The mission branch is `<mission-branch>`; this phase branches from it and merges back into it. You run this one phase end to end on **autopilot** and you can't talk to the user.
>
> Run these stage files in order, each **in full** with `--autopilot --feature <phase-slug>` (plus these flags from the user: `<flags>`). Do what each says, except where its **Autopilot mode** section changes it:
> 1. **plan** — `${CLAUDE_PLUGIN_ROOT}/commands/plan.md`. Set the roadmap row to `planning`.
> 2. **build** — `${CLAUDE_PLUGIN_ROOT}/commands/build.md`. Set the row to `building`. It spawns the build orchestrator; you are its launcher.
> 3. **verify** — `${CLAUDE_PLUGIN_ROOT}/commands/verify.md`. Set the row to `verifying`. Not green → set `fixing`, add 1 to **Fix rounds**, run `build.md` with `--fix`, then verify again. **Repeat until green. No round limit.**
> 4. **ship** — `${CLAUDE_PLUGIN_ROOT}/commands/ship.md` with `--merge`: it opens the PR `feat/<phase-slug>` → `<mission-branch>` titled `Phase <N> — <name>` and squash-merges it.
>
> **Resume:** if this phase's artifacts already exist, start at the first unfinished stage (no `PLAN.md` → plan; unfinished `PROGRESS.md` → build; no green `VERIFY.md` → verify; open PR → merge it).
> **Roadmap row:** update this phase's Status / Fix rounds cells in `<roadmap path>` as you go; commit those edits with the phase's work.
> **Blocking questions:** if a stage needs something only the user can give, stop and return `BLOCKED: <question> | <option A> | <option B> …`. You'll get the answer as a message; continue from where you stopped.
> **Keep lean:** don't read whole plans or codebases yourself — the stages push heavy work into their own subagents.
> **Return** exactly `MERGED <PR url>` plus 3–5 lines: what the user can now do, fix rounds used, anything logged as a deviation.

## Rules

- **Autopilot after the brainstorm.** The user approves the concept brief and answers the start-up questions; after that, no approvals and no "continue?" pauses — only truly blocking questions.
- **Decide and log.** Every auto-answered question and auto-approval is written down (`PLAN.md` → Decisions, roadmap → Shared decisions) so the user can review it later.
- **Own the tree after start-up.** Ask about uncommitted changes only at the very start of a fresh mission; afterwards, commit them on the current branch.
- **Route by size.** Change track → single route. New idea → `/phases` decides: `SINGLE` → single route; otherwise the phase loop.
- **One feature branch per big mission.** Phases branch off `feat/<concept-slug>`, open a PR back into it, and squash-merge it themselves. The final PR into the base branch is **opened, never merged**.
- **Fresh runner per phase.** You stay a thin conductor; each phase runs in its own phase-runner subagent.
- **Fix until green.** Verify failures go back to build in fix mode, again and again, until verify is green. Never ship a red phase.
- **Track progress in the roadmap** (status, fix rounds, PR per phase; app URL; final PR). It's also what resume reads.
- **Keep the app running** in the background from the first build on, and restart it after each phase merges.
- **Preserve each stage's contract:** brainstorm/phases/plan write no code, build is the only stage that writes code, verify only reports, ship only releases and refuses on a red verify.
- Report each phase checkpoint in one short line so the user always knows where the mission is.
