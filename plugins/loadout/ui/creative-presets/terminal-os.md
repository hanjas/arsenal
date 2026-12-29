---
id: terminal-os
name: Workstation
theme: dark
ambition: polished
needs3d: none
---

# Workstation

> **Vocabulary, not a template.** Take this preset's mood, craft and signature moves. Never reuse its section list as the site's structure; invent the structure from the person. Every frame is held to `ui/art-direction.md`, built with `ui/creative-craft.md`, and benchmarked against the references below.

**One line:** the portfolio is the person's own operating system. It has a boot sequence, windows, and a command palette that is the real navigation, plus plain links for everyone who doesn't want to type.

## Fits / avoid
- **Fits:** developers, toolmakers, infra / backend / security engineers, people who build CLIs or developer tools. Peers and technical hiring managers.
- **Avoid when:** visitors are non-technical clients, or the person's work is visual design.

## Big idea
Make the site feel like sitting at the person's machine. Every fact is real data rendered as system output: projects are "processes", the stack is "installed packages", and contact is a "daemon" you can ping. It must stay fully usable by mouse and on phones; typing is a bonus, never a requirement.

## Structure
1. **Boot**: 1.2–2s of real facts printing line by line (`mounting projects… 9 found`, `loading stack: react nestjs postgres`, `location: dubai ↔ india`). Skippable with any key or click, and only shown on the first visit (sessionStorage).
2. **Desktop**: a top menu bar (name · clock · `⌘K`). The main window shows `about.md` rendered. Side "dock" icons: Projects, About, Lab, Contact.
3. **Projects window**: a list styled like `ps` / `ls -la` output (name, status "shipped", year, stack). Clicking a row opens that project in its own window.
4. **Project window (`/work/:slug`)**: the README of the project: title, one-line pitch, screenshots in an "image viewer" pane, stack, links.
5. **Contact**: a small window that "pings": `ping <name>` → email, socials, CV.

## Signature moves
- **Command palette (`⌘K` / `/`)**: fuzzy search over projects, sections and actions (`open budget-studio`, `copy email`, `download cv`). Results are keyboard navigable. A visible "⌘K" chip in the menu bar teaches it.
- **Typed echo:** any nav click echoes the equivalent command in a thin status line at the bottom (`> open trackr`), so mouse users learn the commands.
- **Draggable windows** on desktop (snap to an 8px grid). There's always a "tidy windows" action.
- **Cursor block** that blinks at 1.06s, with a CRT scanline overlay at 4% opacity (off in reduced motion).

## Palette (default: "phosphor")
- bg `#0c0e0b`, window `#121510`, border `#2a3127`
- text `#e6f2df`, muted `#8fa38a`, phosphor accent `#7cff6b` (prompt, focus, active), amber `#ffb347` for warnings and the "private" tag
- Selection: bg `#7cff6b`, text `#0c0e0b`
- **Alt palettes:** *Amber CRT* (`#0f0a05` bg, `#ffb000` text family); *Ice* (`#0b1014`, `#cfe8ff`, accent `#5cc8ff`).
- Checked: `#e6f2df/#0c0e0b` 16.7, `#8fa38a/#0c0e0b` 7.2, `#7cff6b/#0c0e0b` 15.1, `#ffb347/#0c0e0b` 10.9.

## Type
Mono throughout: **Martian Mono** for headings (weight 700, width 112), **Commit Mono** or **IBM Plex Mono** for body, and **Departure Mono** for pixel accents. Body 14px/1.6, window titles 12px uppercase, headings 28–56px.

## Motion
- Windows open with scale .96 → 1 and opacity 0 → 1 over 180ms `cubic-bezier(.2,.8,.2,1)`. Close is 120ms.
- Boot lines type at 12–18ms per character with a 60ms pause between lines.
- No inertial scroll; it's an OS.

## Layout
A 32px menu bar. Windows have a 28px title bar with three small square buttons (not colored circles, which belong to another OS), a 1px border and a 6px radius. On 1440, the about window is 720×520 with projects cascading at +32/+32.

## Work presentation
`ls -la`-style rows: `drwx  shipped  2025  budget-studio   react · nestjs · postgres`. Private projects show `-r--  private  2024  emirates-nbd  [NDA]` with no links.

## 3D assets
None. Optional: a tiny low-poly desk-toy object rendered as a 2D sprite on the desktop.

## Phone
No windows. It becomes a single full-screen "terminal app" with tabs at the bottom (Projects · About · Lab · Contact). The command palette opens from a floating `⌘` button. The boot sequence is shortened to 3 lines.

## Reduced motion
No boot typing (the lines appear at once, then it continues), no scanlines and no cursor blink.

## Stack hints
React + Vite + Tailwind, `cmdk` for the palette (shadcn `command` is built on it), and a small drag hook. No WebGL.

## Study (references from `ui/creative-refs/LIBRARY.md`)
`henryheffernan.com`, `poolsuite.net`, `linear.app`, `darkroom.engineering`. Take craft, not layout.

## Hero key frame (the bar for this vocabulary)
Subject: the main window (720×520) showing the person's `about.md`, glowing softly (shadow 0 0 80px of the accent at 13%) over a **real desktop wallpaper**: a dithered render of their city or desk at night, never a flat color. Depth: 2 cascaded windows behind at 60% brightness, the command-palette chip glowing in the menu bar, scanlines at 4%, slight CRT vignette. Type: mono headings at 56px inside the window. Motion: boot lines at 15ms/char, then the window scales .96 → 1 over 180ms.

## Clichés to beat
Matrix code rain. A fake terminal that only works if you type. `sudo hire-me` jokes. macOS traffic-light buttons. Green-on-black at low contrast.

## Remix knobs
The palette (phosphor / amber / ice). The OS conceit (Unix shell / retro DOS / tiling WM / a lab instrument). What the boot lines say.
