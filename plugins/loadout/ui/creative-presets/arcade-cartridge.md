---
id: arcade-cartridge
name: Cartridge
theme: dark
ambition: wow
needs3d: recommended   # wow directions need a Blender hero (console + cartridges)
---

# Cartridge

> **Vocabulary, not a template.** Take this preset's mood, craft and signature moves. Never reuse its section list as the site's structure; invent the structure from the person. Every frame is held to `ui/art-direction.md`, built with `ui/creative-craft.md`, and benchmarked against the references below.

**One line:** the portfolio is a game console. Each project is a collectible cartridge on a shelf. Pick one, slot it in, and the screen boots into that project's "title screen".

## Fits / avoid
- **Fits:** playful builders, game / creative devs, people who ship lots of small products, anyone who said "fun" or "playful". Peers and communities; clients who want personality.
- **Avoid when:** the audience is formal (enterprise, finance hiring), or the person has only 1–2 projects (a shelf needs a collection).

## Big idea
Shipping many things is like building a game library. A collection is fun to browse, and choosing one feels like an event. Under the playful skin, it's a fast, keyboard-friendly project browser.

## Structure
1. **Power on**: a short console boot (~1.2s) with the person's own "studio logo" splash, then a press-start screen: `PRESS START` / any key / tap.
2. **Shelf (`/work`)**: cartridges in a row or grid, each with a label (project name, year, a small key art made from the project's colors and screenshot). Arrow keys move selection; Enter inserts.
3. **Title screen (`/work/:slug`)**: the cartridge slides into the console, the screen flickers on, and the project's "title screen" shows: big name, tagline, and a menu of `PLAY` (live link), `README` (description), `CREDITS` (role, stack, year) and `EJECT`.
4. **Player profile (About)**: a character sheet with name, class ("Full-stack builder"), home base, a short bio, and "inventory" (tools they use). **No skill bars and no percentages.**
5. **Multiplayer (Contact)**: "Player 2, join?" with email, socials and CV.

## Signature moves
- **Cartridge insert:** a 3-step transition. The cartridge lifts (200ms), slides into the slot (350ms `cubic-bezier(.5,0,.2,1)`), then a CRT power-on effect plays: a horizontal line expands to the full screen over 250ms.
- **Controller hints:** a small on-screen legend shows `← → SELECT · ⏎ INSERT · ESC EJECT`. Everything also works by click and tap.
- **Optional 8-bit sound:** blips on select and insert. It's **off by default**, with a visible speaker toggle that is remembered.
- **Pixel-snapped micro type** for labels only (never body text).

## Palette (default: "night arcade")
- bg `#14112b` (deep indigo), surface `#1e1a3d`, text `#fdf7ff`, muted `#a79fd0`
- Yellow `#ffd23f` (selection, primary; dark text `#14112b` on it), pink `#ff4f9a`, mint `#3df5c9`
- Each cartridge label takes the project's own `uiColor`.
- **Alt palettes:** *Handheld* (pea green `#9bbc0f` family on `#0f380f`); *Toy shop* (cream `#fff6e5` bg, primary red/blue/yellow).
- Checked: `#fdf7ff/#14112b` 17.4, `#a79fd0/#14112b` 7.4, `#ffd23f/#14112b` 12.7, `#ff4f9a/#14112b` 6.0, `#3df5c9/#14112b` 13.2.

## Type
- Labels / micro: **Silkscreen** or **Departure Mono** at 10–12px, uppercase, for HUD-style labels only.
- Display + body: **Bricolage Grotesque** (display at weight 800, width 75; body 16px/1.55) or **Familjen Grotesk**.

## Motion
- Snappy and game-like: `cubic-bezier(.5,0,.2,1)` at 200–350ms, with small overshoot springs on selection (scale 1 → 1.06 → 1.04).
- The selected cartridge floats (±4px at 2.4s, sine).
- CRT power-on/off on the title screen.

## Layout
The console sits in the lower 40% of the viewport, with the shelf or screen in the upper 60%. On the title screen the console's screen grows to fill about 70% of the viewport. The nav is a HUD: name top-left, `SHELF · PROFILE · P2` top-right, plus the sound toggle.

## Work presentation
Cartridges with key art. A private project is a cartridge with a plain black label reading "CLASSIFIED · NDA": it can be selected, and its title screen shows only the name, year, role and a high-level line. There's no `PLAY` option.

## 3D assets (optional, for the blender-artist)
A low-poly toy console + one cartridge model (label as a texture swap per project). Chunky bevels and a soft-touch plastic look. ≤ 30k tris total, ≤ 1.5 MB Draco. Without 3D, the console is drawn in CSS/SVG.

## Phone
The shelf becomes a horizontal swipe carousel, one cartridge at a time. Tap to insert. The title screen goes full screen with the menu as big buttons. No hover effects.

## Reduced motion
No insert animation, no CRT effect and no floating. Selection is a static yellow outline, and the title screen simply appears.

## Stack hints
React + Vite + Tailwind + Motion. R3F only if the 3D console is chosen. Howler or the Web Audio API for the optional blips.

## Study (references from `ui/creative-refs/LIBRARY.md`)
`lusion.co`, `bruno-simon.com`, `messenger.abeto.co`. Take craft, not layout.

## Hero key frame (the bar for this vocabulary)
Subject: the console and a shelf of cartridges (Blender hero, soft-touch plastic, chunky bevels) under three-point **toy-photo lighting** (warm key, cool rim, soft bounce), filling ~50%. Each cartridge label is real key art from the project's colors and screenshots. Depth: blurred foreground cartridges, the shelf in focus, a soft gradient wall with a light pool. Type: the person's name as a printed label on the console. Motion: the selected cartridge floats ±4px at 2.4s and lifts 12px on focus with a spring of 300/18.

## Clichés to beat
Skill bars and "XP: 87%". A fake game you have to *play* to see the work. Pixel fonts for body text. Mario or Pokémon references (no borrowed IP).

## Remix knobs
Console style (home console / handheld / arcade cabinet / toy). The palette. What the character class is. Whether sound exists at all.
