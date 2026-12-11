---
description: Design and build a creative 3D piece in your open Blender with the blender-artist agent — models & scenes, web 3D (GLB), renders & animation, or game assets. Asks what it's for, pitches 3 distinct concepts, you pick one, then it builds. Needs Blender open with the MCP add-on.
argument-hint: "<what you want, e.g. 'hero 3D object for a coffee subscription landing page'> (optional — --resume <slug> to continue a job)"
---

You are running the **blender** command. You run the conversation; the **`loadout:blender-artist`** agent does the creative work and the building. This is a standalone command — it does not change or call `/mission`.

Input (may be empty): $ARGUMENTS

Talk to the user in plain, short words.

## Step 1: Check Blender is connected
Load the Blender MCP tools with ToolSearch (one call) and run a cheap check (e.g. `get_objects_summary`).
Not connected → tell the user: "Open Blender with the MCP add-on enabled, then run `/blender` again." and stop.

## Step 2: Understand the need
Start from `$ARGUMENTS`. If `--resume <slug>` → read `.claude/loadout/blender/<slug>/` and continue from where it stopped (no concepts → Step 4; concept picked but not built → Step 6; built → Step 7).

Ask only what you don't know yet, via **AskUserQuestion** (up to 4 questions in one call, 2–4 options each):
- **What it's for** — where it will be used and who sees it (landing page hero, product ad, game, social post, explainer…).
- **Target** — still render / animation / web 3D (GLB) / game asset (+ engine).
- **Limits** — budget or size (e.g. "fast on mobile", "under 5k tris", "10-second loop, 1080×1920").
- **Feel** — the mood or brand words; any must-keep colours, shapes, or references (files/paths welcome).

Skip a question if the input already answers it.

## Step 3: Write the brief
Derive `<slug>` (short kebab-case). Write `.claude/loadout/blender/<slug>/BRIEF.md`:
```
# <title>
Job: … · Viewer & moment: … · Target: … · Limits: … · Feel: … · Must keep: … · References: …
```

## Step 4: Get 3 pitches
Spawn **`loadout:blender-artist`** with: `Mode: PITCH. job-dir: .claude/loadout/blender/<slug>/` (it reads `BRIEF.md`). Keep its agent ID for Step 6.

## Step 5: User picks
Show the 3 concepts short (name, tier, one-line idea, why it fits), then ask via **AskUserQuestion**: A / B / C (put the agent's pick first, marked Recommended). The user may also type a mix or change ("B but with A's materials") — that is fine. Record the choice at the bottom of `CONCEPTS.md` under `## Chosen`.

## Step 6: Build
**SendMessage** the same agent: `Mode: BUILD. Build concept <X> <+ user notes>.` (If the agent is gone, spawn a new one with the same brief, `CONCEPTS.md`, and the choice.)

## Step 7: Show and refine
Show the user the result: the 1–2 best screenshots/renders (read the image files so they see them), the stats, and file paths. Then ask: *Looks good* / *Change something* / *Try another concept*.
- **Change something** → send their notes to the agent as `Mode: BUILD. Revise: <notes>` and repeat Step 7.
- **Try another concept** → back to Step 6 with the new pick.
- **Looks good** → finish with one line and the file paths.

Never delete or change the user's existing Blender content unless they ask.
