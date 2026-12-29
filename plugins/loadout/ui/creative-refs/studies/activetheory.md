# Craft study — activetheory.net (immersive studio site)

Abstracted from a full read-and-observe teardown (2026-12). These are **craft lessons with measurements**, for setting the quality bar. Do not reuse their layout sequence, copy, logo, 3D shapes, palette as-is, or sound. A portfolio built from this study must look like *its own person*.

## Why the frames feel expensive
1. **Every frame has a hero object with real material.** There's a glossy chrome-and-blue mark inside a thick refracting glass ring, an iridescent column with glass cards around it, and a steel chamber with a pod on a platform. Each is never a primitive and never a flat plane.
2. **Type is inside the picture.** Huge MSDF type (about 0.5 world units, line height 1.1) passes *behind* a refractive glass ring, so the camera move bends the letters. Project titles are set as big glitchy type on the cards themselves.
3. **It's never flat.** Grain, bloom and fog are in every frame. Each section has its own color grade (one shader variant per section), blended at the boundaries. There's also volumetric light, a lens streak/halo, and a chromatic RGB split on the footer.
4. **The UI is quiet and custom.** A small dark capsule nav (about 340×64, `#111111` with a 1px light rim and a soft glow tinted per project), micro-type at 10.5–14px, and no stock components. The only real DOM UI is a filter pane, which uses `mix-blend-mode: color-dodge` so grey links pick up the scene's color.
5. **One house text effect everywhere:** a glyph decode / number scramble (characters resolve left to right while the tail shows random digits). It's used in the loader, nav, filters and replies.
6. **The interface reacts to the visitor's body:** nav labels scramble in proportion to scroll speed, and mouse movement pushes a fluid simulation that distorts the whole composite.

## Measured craft
- **Palette structure:** about 85% near-black teal (`#0b1112 → #121b1e → #21363b`), cool ice/cyan highlights (`#7dc2f0`, fresnel `#b4e0e3`), one iridescent hero accent family (violet/magenta) reserved for the work section, and tiny warm-green sparks for life. **Lesson:** one base, one signal color, one hero iridescent accent, and sparks at under 2% of pixels.
- **Motion:**
  - Signature ease `cubic-bezier(.29,.05,.06,.92)` at 1500ms for big UI and color blends.
  - DOM ease `cubic-bezier(.17,.4,.02,.99)` at 400–800ms.
  - Hover alpha to 0.7 (200ms in, 400ms out). Underline links collapse `scaleX(0)` in 300ms `easeOutQuart` and return in 500ms.
  - The scene fades in over 5s after the loader; the nav fades in 2s later.
- **Loader:** a circle-masked grid of `/` glyphs revealed by real load progress. Random glyphs swap to the percent digits, and the counter decodes. The loader itself is a branded moment.
- **Scroll:** one continuous scroll through stacked scenes, each rendered to its own target and blended by a transition shader. It loops seamlessly from the end back to the start. The URL follows the scroll, and deep links open a project directly.
- **Detail view:** the chosen card flies to center and grows to about 60% of the viewport, the background darkens with horizontal streaks, and a left column carries title / meta / 4–6 lines / links / `<- CLOSE`.
- **Phone:** same scenes, scroll multiplier 0.5, nav at top-center, contact stacked, and the blend mode dropped.

## Craft to adapt (not copy)
- Put text behind glass for one unforgettable reveal.
- Give each section a color grade and blend the grades.
- Make the UI react to scroll velocity in one small, consistent way.
- Brand the loader with the house text effect.
- Treat iridescence as a reserved accent for the most important section.
- Keep the DOM tiny and custom; let the world carry the frame.

## Known weak spots (don't inherit)
- Long dark stretches between scenes can feel empty. Keep the frame rules: no dead area over 35%.
- Very small uppercase text and low-alpha labels can fail contrast. Hold ≥ 4.5:1 on local scrims.
- A heavy JS payload (about 1.8 MB before assets). Budget and lazy-load.
