---
id: kinetic-brutal
name: Poster Wall
theme: light
ambition: polished
needs3d: none
---

# Poster Wall

> **Vocabulary, not a template.** Take this preset's mood, craft and signature moves. Never reuse its section list as the site's structure; invent the structure from the person. Every frame is held to `ui/art-direction.md`, built with `ui/creative-craft.md`, and benchmarked against the references below.

**One line:** loud, confident and physical. Oversized type that stretches with your scroll speed, a visible grid, hard color blocks and a horizontal work reel. It feels like a wall of fresh posters.

## Fits / avoid
- **Fits:** people with strong personality and opinions: indie makers, founders, designers, creative developers, anyone who wants to be *remembered*. Visitors: clients, peers, communities.
- **Avoid when:** the person or audience is conservative (banks, enterprise hiring), or the person wants a calm feel.

## Big idea
Treat every section as a poster. Type is the image. Motion is physical: things stretch, snap and stick rather than float and fade.

## Structure
1. **Hero poster**: the name at 18–22vw, broken over 2 lines, with one acid-color block behind a single word. Small mono details in the corners: location, local time, status ("Available from Jan").
2. **Manifesto strip**: 3 short claims the person really believes, each a full-width row.
3. **Work reel**: a pinned horizontal scroll (vertical scroll drives it sideways). Each project is a poster: big number, name, one line, image.
4. **Project page (`/work/:slug`)**: a giant title, a grid of facts as "spec boxes", then images in a tight grid with captions.
5. **Contact**: one huge email address that is the button. Copy on click, with the socials as sticker tags.

## Signature moves
- **Velocity stretch:** headlines use a variable-width font, and `font-stretch` (or `scaleX` as a fallback) follows scroll velocity, clamped 85%–125%. It springs back over 400ms (`stiffness 300, damping 20`).
- **Difference cursor:** a 24px square cursor with `mix-blend-mode: difference` that grows to 96px over links and shows a verb ("OPEN", "COPY").
- **Sticker tags:** tags look like stickers (rotated ±4° at random, with a hard 2px offset shadow in ink) and wobble on hover.
- **Visible grid:** 1px 12-column grid lines at 8% ink, always present, so the layout looks *made*.

## Palette (default: "poster")
- bg `#f2f2ee`, ink `#0a0a0a`, muted `#55554f`
- Acid block `#d7ff00` (always with ink text on it), signal orange `#ff3b00` (blocks with ink text, or large text ≥ 32px only), electric blue `#2b2bff` (links; white text on it is fine)
- **Alt palettes:** *Night poster* (bg `#0a0a0a`, text `#f2f2ee`, acid `#d7ff00`, orange `#ff3b00`); *Riso* (bg `#f6f1e7`, pink `#ff48b0`, teal `#00a19a`, ink `#1a1a1a`).
- Checked: `#0a0a0a/#f2f2ee` 17.6, `#55554f/#f2f2ee` 6.7, `#0a0a0a/#d7ff00` 17.2, `#0a0a0a/#ff3b00` 5.5, `#2b2bff/#f2f2ee` 6.5, `#ffffff/#2b2bff` 7.3. **`#ff3b00` on `#f2f2ee` is only 3.2, so use it for large text or blocks only.**

## Type
- Display: **Archivo** (variable, width 62–125, weight 800–900), uppercase, tracking -0.03em, line height 0.85.
- Text: **Archivo** 400 at 17px/1.5, or **Bricolage Grotesque**.
- Mono details: **Martian Mono** 12px (width 87).

## Motion
- Snappy, not floaty: `cubic-bezier(.7,0,.2,1)` at 350ms. Springs are used for stretch and stickers.
- The work reel pins for (project count × 100vh).
- Section entrances clip in from the bottom edge (`clip-path: inset(100% 0 0 0) → inset(0)`) over 500ms.

## Layout
A full-bleed 12-column grid with 24px gutters and 24px page margins. Sections are separated by 2px ink rules. Nav is the name top-left plus three words top-right, all in mono, no pill.

## Work presentation
Posters in a horizontal reel: `01` at 12vw, the name, one line, and the image. A private project gets a black-tape "NDA" strip across its poster and no image.

## 3D assets
None.

## Phone
The reel becomes a vertical stack of posters. The stretch effect uses touch velocity at half strength. The cursor effects are off, and stickers are tappable.

## Reduced motion
No stretch, no reel pinning (the reel is a normal vertical list) and no wobble. Clip entrances become simple presence.

## Stack hints
React + Vite + Tailwind, Motion for springs, GSAP ScrollTrigger *or* a small custom pin for the reel, Lenis optional. No WebGL.

## Study (references from `ui/creative-refs/LIBRARY.md`)
`basement.studio`, `cuberto.com`, `dennissnellenberg.com`, `resn.co.nz`. Take craft, not layout.

## Hero key frame (the bar for this vocabulary)
Subject: the name at ~20vw over two lines, with the acid block behind one word and a **cut-out object or photo of the person's thing** (instrument, tool, product) layered *between* the letters (z-order inside the type) with a hard 6px offset shadow. Atmosphere: visible 12-column grid at 8%, paper texture 5%, corner mono details (city, local time, status). Motion: the headline stretches with scroll velocity (85–125% width, spring 300/20); the difference cursor grows to 96px over links.

## Clichés to beat
"Brutalism" as just ugly default HTML. Times New Roman with blue links as a "statement". Marquees everywhere (use one, at most). Unreadable 9px mono body text.

## Remix knobs
Palette (poster / night / riso). Which word gets the acid block. The 3 manifesto lines. Reel vs stacked posters.
