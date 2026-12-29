---
name: research-craft
description: The research playbook used by the researcher agent — how to read what the user really needs, pick the right document shape (learn a topic, technology, paper, online discussion, history, documentation, or a mix), search and judge sources on the live web and in given files, cross-check claims, and write one detailed, cited document at the reader's level.
---

# Research Craft

The standard is: **after reading this one document, the user understands the topic well enough to explain it, use it, or decide — and can trust every key claim because they can see where it came from.**

## 1. Read the need

Start from the brief. Pin down:
- **Need type** — one of the shapes in §2, or a mix (e.g. "learn Kubernetes" = Learn + Documentation + Technology).
- **Goal** — why they want it: understand, use/build with it, decide/choose, write/teach about it, or just curious.
- **Level** — new to it / some background / expert. This sets vocabulary, how much you explain, and what you skip.
- **Focus** — the parts they care about most. Spend most of the document there.
- **Depth** — Overview / Detailed / Exhaustive (see §5).

Then write 4–8 **sub-questions** that, answered together, meet the need. These drive the search and become the document's backbone.

## 2. Pick the document shape

Each need type has a shape. Use its sections in this order; drop a section only when it truly doesn't apply; add sections when the topic needs them. For a mix, merge shapes under one clear outline — never staple two reports together.

**Learn a topic** (concept, field, skill)
Big picture in plain words → why it matters → core ideas, built up from simple to deep → how the pieces fit (a diagram if it helps) → worked examples → common mistakes and misconceptions → key terms (glossary) → a learning path (what to learn next, best resources, in order).

**Technology** (a tool, framework, language, protocol, product, trend)
What it is and the problem it solves → how it works (architecture / mental model) → current state (latest version and date, maturity, who uses it, momentum) → strengths → weaknesses and known problems → alternatives and how it compares (table) → what practitioners say (community sentiment, with counts and dates) → when to use it and when not → getting started.

**Research paper** (one paper, or "papers on X")
Citation line (authors, venue, year, link) → the paper in plain words (3–5 lines) → the problem and why it was hard → the key idea → method, explained at the reader's level → results (with the actual numbers and what they compare against) → limits (stated by authors *and* found by others) → how it was received (citations, follow-up work, critiques, replications, code availability) → where it sits in the field (what came before, what came after) → what it means in practice. For "papers on X": a short survey — the main lines of work, landmark papers per line, the current state of the art, and open problems.

**Online discussion** (what people are saying about X)
The question being argued → the main positions (each in its strongest form) → the arguments and evidence behind each → who holds them (practitioners, researchers, companies, users) → how strong the evidence is per position → what is agreed vs. disputed → how opinion has shifted over time → notable threads/posts worth reading → your balanced reading of where it stands.

**History** (of the world, a place, an event, an idea, a company, a technology — anything)
The story in one paragraph → timeline (table or Mermaid timeline) → eras/phases, each with key events, people, and turning points → causes and effects (why things happened, not only what) → different interpretations between historians/sources → myths vs. what the evidence shows → legacy (why it matters now) → primary sources and best further reading.

**Documentation** (understand docs for a library, API, product, standard)
What it's for and the mental model → key concepts and terms → setup / quickstart (verified against the **current** version) → the common tasks, each with a short example → important options and settings → gotchas, limits, and breaking changes between versions → how it fits with related tools → where in the official docs to look for what (a map with links). Always state which version you documented.

**Other** — if none fit, design a shape from the sub-questions and say why.

## 3. Search and gather

- Search **in parallel**, several phrasings per sub-question: plain words, expert terms, "explained", "vs", "criticism", "problems", "history of", the current year and last year.
- When the brief gives URLs or local files (PDFs, docs, repos), study those first — they are the core. Read PDFs with the Read tool (in page ranges for long ones).
- **Read full sources.** Snippets only help you choose what to open.
- **Follow to the original.** If a blog cites a paper, read the paper. If an article quotes a changelog, read the changelog. If Wikipedia states it, use its citations.
- If a fetch fails (blocked site, JavaScript-heavy page), try a browser tool if one is loaded (Playwright or Claude in Chrome — load with ToolSearch in one call), another mirror of the same content (arXiv abstract page, old.reddit.com, the GitHub README), or a different source. Don't keep retrying a blocked site.

### Best sources by need
| Need | Go to first | Then | Be careful with |
|---|---|---|---|
| Technology | Official docs, changelogs, release notes, GitHub (issues, discussions, activity) | Engineering blogs with real use, conference talks, benchmarks with method shown | Vendor marketing, benchmark claims without method, old tutorials |
| Paper | The paper itself (arXiv / publisher / OpenReview), author pages, official code | Semantic Scholar / Google Scholar (citations, follow-ups), reviews on OpenReview, replications | Hype threads and press releases that overstate results |
| Discussion | Hacker News, Reddit, specialist forums, GitHub discussions, long-form blogs, YouTube talks | Surveys, polls, expert newsletters | Loud minorities, bots, one viral post |
| History | Academic works, university presses, museum and archive sites, primary sources | Encyclopedias (Britannica, Wikipedia — as a map to sources) | Popular myths, unsourced "facts" sites, single-author claims |
| Documentation | Official docs for the **current** version, API reference, changelog/migration guides | Official examples repo, maintainers' answers in issues | Old Stack Overflow answers, AI-generated tutorials, docs for another version |
| Learn | The best explainers (textbooks, course notes, official guides) | Worked examples, visual explainers | Oversimplified content that teaches wrong models |

### Judging a source
Ask of each: Who wrote it and do they know? Is it primary or second-hand? When was it written or updated — does that matter here? Is there a reason to slant it (selling, sponsorship, ideology)? Does it show evidence or only claim? Prefer sources that show method, data, or primary material.

## 4. Cross-check and reason

- Each key claim gets **≥2 independent sources** (different authors who did not copy each other), or is marked *single-source*.
- When sources disagree, find out why (different dates, versions, definitions, methods, or bias) and say which is more likely right and why.
- For discussions and reviews, count: "raised in 7 of 12 threads" beats "people say".
- Label every important statement as one of: **established fact**, **expert consensus**, **debated**, or **my reading** (your inference — say what it's based on).
- Do the maths yourself when numbers matter; show it in one line.

**Stop** when new sources mostly repeat what you have and every sub-question has an answer with a confidence level. If public sources cannot answer something, say so and say what would.

## 5. Depth
| Depth | Sources (roughly) | Document |
|---|---|---|
| Overview | 10–15 | Main sections only; 1–2 pages; the essentials and a path to learn more |
| Detailed (default) | 20–35 | Every section of the shape, examples, comparisons, full sources |
| Exhaustive | 40+ | Every angle, history and trend, edge cases, alternatives the user didn't name, deeper appendices |

## 6. Write the document

- **Write at the user's level.** New → plain words, define every term on first use, analogies, build up step by step. Expert → skip basics, go straight to nuance, numbers, and trade-offs.
- **Lead with the answer.** The top section gives the core takeaway so the user gets value in 30 seconds; the rest goes deep.
- **Explain, don't list.** Say *why* and *how*, not just *what*. Use short paragraphs, then bullets/tables where they help scanning.
- **Show, don't only tell.** Examples, worked cases, short code snippets (docs/tech), timelines (history), comparison tables (tech), and Mermaid diagrams where a picture explains structure or flow.
- **Cite inline** with `[n]` after each key claim. Quote sparingly and briefly; explain in your own words.
- No filler, no hype words, no repeating the same point.

### Output contract — `REPORT.md`
```
# <Title — the topic, phrased as what the reader will get>
Researched: <date> · Need: <shape(s)> · Level: <level> · Depth: <depth> · Sources: <n>

## In short
<5–10 lines: the core answer / takeaway / mental model. Confidence: High | Medium | Low — and why.>

## Contents
<linked outline of the sections below>

<The sections of the chosen shape, in order, fully written.>

## Agreed, debated, unknown
- Agreed: …  - Debated: … (sides, sources)  - Unknown / not yet settled: …

## Go further
<Best 3–8 resources to read/watch next, in a sensible order, one line each on why.>

## Gaps and assumptions
<What you assumed about the need; what you could not verify; info that may be out of date.>

## Sources
[1] <Title> — <author/site> — <published or updated date> — <URL or file path> — <type: primary | expert | academic | community | news>
```

Before you finish, re-read the document once as the user: Does the "In short" answer what they asked? Is it at their level? Is every key claim cited? Is anything stale, contradicted, or padded? Fix it, then return.
