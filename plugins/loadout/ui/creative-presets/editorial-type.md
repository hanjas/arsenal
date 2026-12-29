---
id: editorial-type
name: Broadsheet
theme: light (dark "night edition" alt)
ambition: polished
needs3d: none
---

# Broadsheet

> **Vocabulary, not a template.** Take this preset's mood, craft and signature moves. Never reuse its section list as the site's structure; invent the structure from the person. Every frame is held to `ui/art-direction.md`, built with `ui/creative-craft.md`, and benchmarked against the references below.

**One line:** the person's portfolio as a beautifully set magazine or newspaper. Giant type, a strict grid, numbered sections and case studies that read like features.

## Fits / avoid
- **Fits:** people whose work has a story: product builders, writers, designers, consultants, senior engineers with strong opinions. Visitors who read: clients, hiring managers, editors.
- **Avoid when:** the work is mostly visual or interactive and needs to be *seen moving*, or the person has very little to say about their projects.

## Big idea
Typography is the hero; there are no stock illustrations. The home page is a front page: a masthead with the person's name, a lead story (their best project), and an index of "articles" (other projects). Each project is a long-form feature with a pull quote, captions, and a sidebar of facts.

## Structure
1. **Masthead**: name set huge across the full width (fit-to-width), with a dateline row underneath: `CITY · ROLE · VOL. <year> · NO. <project count>`.
2. **Lead story**: the best project with a big image, a headline and a 2-line standfirst.
3. **Index**: a table-of-contents list of projects: `§ 01  Project name ........ Category · Year`.
4. **About as an "Editor's letter"**: a short first-person column with a drop cap and a signature.
5. **Feature pages (`/work/:slug`)**: headline, standfirst, byline (role · year · stack), 2-column body, pull quotes, captioned figures and a facts sidebar.
6. **Colophon / contact**: set like a magazine colophon (credits, fonts used, contact, CV).

## Signature moves
- **Line-mask reveal:** each headline line slides up from behind a mask (`translateY(110%) → 0`), 900ms `cubic-bezier(.16,1,.3,1)`, with an 80ms stagger per line. Used for every heading.
- **Index hover preview:** hovering an index row shows that project's image following the cursor (lerp 0.15, clipped to a 4:5 frame, rotated -2°). On touch, the image appears inline under the row.
- **Fit-to-width name:** the masthead name always spans the container edge to edge (measured at runtime, with no wrapping).
- **Marginalia:** small footnote numbers in the text open a side note on hover/focus (desktop) or inline (phone).

## Palette (default: "paper")
- Paper `#f3efe6`, ink `#141210`, muted `#5c564d`, hairline rules in ink at 100% (1px)
- Accent vermilion `#c42b18` for section numbers, links and one highlight per page. Never for body text.
- **Alt: Night edition:** bg `#121110`, text `#ede7da`, muted `#948c80`, accent `#ff5a36`.
- Checked: `#141210/#f3efe6` 16.3, `#5c564d/#f3efe6` 6.3, `#c42b18/#f3efe6` 4.9, `#ede7da/#121110` 15.3, `#948c80/#121110` 5.7, `#ff5a36/#121110` 6.1.

## Type
- Display: **Bodoni Moda** (high opsz, weight 400–500) or **Gloock**. Headlines at clamp(48px, 9vw, 160px), line height 0.95, tracking -0.02em.
- Text: **Newsreader** 18px/1.6 (or **Schibsted Grotesk** 17px for a sans voice), max 64ch.
- Meta / labels: **Schibsted Grotesk** 11px small caps, tracking .08em. No mono kicker above every block.

## Motion
- Ease `cubic-bezier(.16,1,.3,1)` (expo-out) for reveals; `cubic-bezier(.65,0,.35,1)` for page transitions (600ms).
- Reveals trigger at 15% into the viewport, once only.
- Page transition: the outgoing page fades to 0 over 300ms, then the incoming headline reveals.

## Layout
A 12-column grid, 1440 container with 48px outer margins and 24px gutters. Hairline rules between sections. Section numbers `§ 01` sit in the left column. Nav is a thin top bar: name left, `Index · About · Contact` right, with the dateline in mono.

## Work presentation
An index list (not cards). Each feature page has the hero image at full bleed, a facts sidebar (Role, Year, Stack, Links), and an "Up next" teaser at the bottom that reveals the next headline.

## 3D assets
None.

## Phone
The masthead name still fits to width, so it gets smaller. The index becomes a single column with the image shown inline. The facts sidebar moves above the body. Footnotes go inline.

## Reduced motion
No line reveals (text is simply present). The hover preview becomes a static thumbnail in each row.

## Stack hints
React + Vite + Tailwind. Plain CSS transforms; Motion (framer-motion) is optional for reveals. No WebGL.

## Study (references from `ui/creative-refs/LIBRARY.md`)
`locomotive.ca`, `aristidebenoist.com`, `dennissnellenberg.com`. Take craft, not layout.

## Hero key frame (the bar for this vocabulary)
Subject: the person's name set fit-to-width (~22vw), with the lead project's image **masked inside the letterforms** (a WebGL plane drifting 2% with scroll velocity). Atmosphere: paper grain 8%, one vermilion hairline, the dateline in small caps. Type is the image. Motion: line-mask reveal 900ms expo-out, 80ms stagger; idle drift inside the letters; hovering an index row brings in a 4:5 preview with an RGB-shift of 3px.

## Clichés to beat
"Hi, I'm X 👋 a passionate developer". A three-card grid with tech tags. Skill bars. Lorem-ish case studies with "Problem / Solution / Result" and nothing specific. Tiny serif text that's hard to read.

## Remix knobs
Light vs night edition. Serif choice. The accent color. The publication conceit (newspaper / quarterly magazine / zine / annual report).
