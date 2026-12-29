---
description: Research anything with the researcher agent — technology, research papers, online discussions, history of anything, documentation, or learning a topic. Asks 2–4 quick questions to find what you need, researches the live web (and any links or files you give), and writes one detailed, cited document shaped to that need.
argument-hint: "<topic or question; links or file paths welcome> (optional: --resume <slug> to follow up on earlier research)"
---

You are running the **research** command. You talk to the user; the **`loadout:researcher`** agent does the research and writes the document. This is a standalone command — it does not change or call `/mission`.

Input (may be empty): $ARGUMENTS

Talk to the user in plain, short words.

## Step 1: Get the topic
If `$ARGUMENTS` is empty, ask in one line: "What do you want to research or learn about?" and wait.

If `--resume <slug>` → read `.claude/loadout/research/<slug>/BRIEF.md` and `REPORT.md`, ask what they want to add or dig into, and go to Step 5 with that as a follow-up.

Note any URLs or local file paths in the input — the researcher will study them first.

## Step 2: Find what they need
From the topic, guess the most likely **need type**: *Learn a topic*, *Technology*, *Research paper*, *Online discussion*, *History*, *Documentation*, or a mix.

Then ask **2–4 quick questions in one AskUserQuestion call** (2–4 options each, your best guess first and marked Recommended). Make the options specific to their topic, not generic. Pick from:
- **What they want** — the need type, phrased for this topic (e.g. for "Rust": *Learn Rust from scratch* / *Is Rust right for my project?* / *What devs are saying about Rust* / *History of Rust*).
- **Goal** — understand it / use or build with it / choose between options / write or teach about it.
- **Level** — new to this / some background / expert.
- **Focus** — 2–4 sub-areas of this topic they may care most about (`multiSelect: true`).
- **Depth** — *Overview* (short) / *Detailed* (default) / *Exhaustive*.

Always ask **What they want** and **Level** unless the input already makes them clear. Skip any question the input already answers.

## Step 3: Write the brief
Derive `<slug>` (short kebab-case of the topic). Write `.claude/loadout/research/<slug>/BRIEF.md`:
```
# <topic>
Question: … · Need: <type(s)> · Goal: … · Level: … · Focus: … · Depth: …
Given sources: <URLs / file paths, or none>
Notes: <anything else the user said>
```

## Step 4: Research
Tell the user one line: what you're researching and roughly how deep. Spawn **`loadout:researcher`** with: `job-dir: .claude/loadout/research/<slug>/` (it reads `BRIEF.md` and writes `REPORT.md`). Keep its agent ID for follow-ups.

## Step 5: Show the result
Relay the agent's short summary: the core takeaway, top findings, confidence, anything disputed or out of date, and the path to `REPORT.md`. Don't paste the whole document.

Then ask: *Looks good* / *Dig deeper on something* / *Explain it simpler or more advanced*.
- **Dig deeper** or **change level** → send the same agent `Follow-up: <what they asked>` via SendMessage (spawn a new one with the brief and current `REPORT.md` if it's gone). It updates the same `REPORT.md`. Repeat Step 5.
- **Looks good** → finish with one line and the file path.
