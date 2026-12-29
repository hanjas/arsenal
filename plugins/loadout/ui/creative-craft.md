# Creative craft — recipes for frames that look expensive

The `creative-designer` uses this to write key frames, build previews and judge builds. Frontend workers use it to build key frames. Every recipe has numbers, so "make it premium" becomes something you can actually build. Pair it with `art-direction.md` (the rules and the bar).

The difference between a dated site and an award-level one is rarely the idea. It's **light, material, depth, type-in-image and motion timing**. This file is about those.

---

## 1. Light rigs (pick one per scene; name it in the spec)

| Rig | Use for | Setup |
|---|---|---|
| **Studio chrome** | chrome, glass, metal heroes | Env: 3–4 rectangular **lightformers** (white, intensity 2–6) around the subject. One long strip overhead and two tall strips at the sides give crisp reflections. Key directional at intensity 1.5–3 from upper left, rim from behind-right at 2–5 in the accent color. Background stays dark so the reflections read. |
| **Single source / chiaroscuro** | calm, premium, gallery | One strong key light (spot, angle 25–35°, penumbra 0.6) and almost nothing else. Fill ≤ 0.1. A floor that catches the light pool. |
| **Backlit silhouette** | drama, reveals, logos | A bright rim and halo behind the subject, a dark front, fog between the light and the camera. Bloom picks up the edge. |
| **Practical neon** | night, city, arcade | Emissive shapes (strips, signs, screens) as the light sources, with bloom threshold ~0.8. Reflective floor (`MeshReflectorMaterial`, blur 300–400, mixStrength 1–3). |
| **Overcast soft** | light themes, paper, clay | Large soft env (HDRI, or a white lightformer dome), soft contact shadows (opacity 0.4–0.6, blur 2–3), tone mapping exposure 1.1–1.3. |

Always: **tone mapping** ACES Filmic (or AgX when available) and an **environment map** for any reflective surface.

## 2. Material library (name them in the spec; give the params that matter)

- **Thick glass** (`MeshTransmissionMaterial` in drei, `MeshPhysicalMaterial` in plain three): thickness 0.6–2, roughness 0–0.1, ior 1.3–1.6, chromaticAberration 0.03–0.08, anisotropicBlur 0.1, distortion 0.1–0.4 with temporalDistortion 0.05–0.2, samples 6–10 (desktop) / 3–4 (phone), backside true for solid objects. Put **something behind it** (type, a light, color) or the glass looks empty.
- **Polished chrome**: metalness 1, roughness 0.05–0.15, plus an env with lightformers. Without an env, chrome renders black.
- **Iridescent / oil-slick / bismuth**: `MeshPhysicalMaterial` with iridescence 0.6–1, iridescenceIOR 1.2–1.8, iridescenceThicknessRange [100, 800], metalness 0.6–1, roughness 0.1–0.3. Or a custom fresnel shader that mixes 2–3 hues by view angle.
- **Frosted / sandblasted glass**: transmission 1, roughness 0.3–0.5, thickness 1–3. Good for cards: text behind it blurs softly.
- **Clay / ceramic**: roughness 0.6–0.85, metalness 0, a soft subsurface feel (sheen 0.2–0.4 in a lighter tint), overcast rig.
- **Velvet / fabric**: sheen 0.8–1, sheenRoughness 0.3–0.6, sheenColor lighter than the base.
- **Emissive edges / seams**: emissive color with intensity 2–8, picked up by bloom. Use for 1–3% of pixels only.
- **Paper / ink (2D)**: off-white base, multiply grain texture at 6–12%, ink at 92–96% black, misregistration offset of 1–2px on accent layers.

## 3. Atmosphere and depth

- **Fog**: exponential fog (density 0.04–0.12) colored like the background's mid-tone, not black. It gives free depth falloff.
- **Dust / particles**: 300–3000 points in 3 size bands (near: large, soft, few; far: tiny, many). Additive blending, 20–60% opacity, slow drift (0.01–0.05 u/s) and mouse parallax of 2–4%.
- **Light shafts** (cheap): additive cones or planes with a soft gradient texture at 5–15% opacity, aligned to the key light.
- **Foreground layer**: something close to the camera, blurred by depth of field or simply out of focus. A glass rim, a leaf, a particle, the edge of the next object. This one layer makes a frame feel *inside* a world.
- **Background**: never flat. A radial gradient (center 8–15% lighter than the edges), a fogged far shape, or a sky gradient.

## 4. Post-processing stacks

- **Cinematic dark**: Bloom (mipmapBlur, luminanceThreshold 0.7–0.9, intensity 0.4–1.2), Noise/grain (opacity 0.04–0.08, premultiplied), Vignette (offset 0.3, darkness 0.6–0.8), a slight ChromaticAberration (0.0005–0.0015, edges only), and a per-section color grade (LUT or a simple tint mix 5–15%).
- **Clean premium**: tone mapping, soft bloom (threshold 0.9, intensity 0.3), grain 0.03, no CA.
- **Retro / print**: grain 0.1, halftone or dither pass, posterize 8–16 levels, slight scanline (alpha 3–5%).
- **Mouse-driven fluid / distortion**: a fluid sim or displacement texture driven by pointer velocity (strength 0.02–0.06 UV, decay 0.92–0.97 per frame). Turned off on phones and the low tier.

## 5. Type inside the image (the biggest "premium" lever)

- **3D type**: drei `Text` (troika, SDF) for crisp large type in the scene; `Text3D` only for extruded hero words. Set the size in world units relative to the subject (e.g. a headline 0.4–0.6 u next to a 2 u subject).
- **Type behind glass**: place the headline *behind* a transmission object, so the camera move bends the letters. This always reads as premium.
- **Masked type**: the subject passes in front of a huge word, or the word is cut out of the subject (stencil / alpha mask).
- **Type on surfaces**: project names as textures on objects (cards, cartridges, plinths), with a lit, reflective finish.
- **Kinetic type (2D)**: variable font axes (width, weight, optical size, slant) animated by scroll velocity or pointer. A clamp range like width 85–125 springs back within 300–500ms.
- **Scale contrast**: the hero type is 8–20× the body size. Micro labels at 10–12px with tracking 0.06–0.12em.
- **Hierarchy**: at most 3 sizes visible in one frame.

## 6. Camera and composition

- **Lens**: hero objects at FOV 25–35° (long lens = calm, product-like). Worlds and spaces at 40–55°. Avoid 75° defaults, which distort.
- **Placement**: the subject on a third or golden line, **cropped** by one edge when it's big. Crops feel intentional; centered-and-floating feels like a demo.
- **Moves**: dolly and arc moves tied to scroll, eased (never linear). Add mouse parallax of 1–3° rotation. Each scene "holds" for 15–25% of its scroll range so people can read.
- **Scroll mapping**: one 0→1 progress, with scenes mapped to ranges and smooth damping (lerp 0.06–0.1 per frame). URL sync per section.

## 7. Motion vocabulary

- **Eases**:
  - Expo-out `cubic-bezier(.16,1,.3,1)` for reveals.
  - In-out `cubic-bezier(.65,0,.35,1)` for camera and page moves.
  - Snappy `cubic-bezier(.7,0,.2,1)` for UI.
  - Long signature `cubic-bezier(.29,.05,.06,.92)` for big blends.
- **Durations**: micro UI 150–250ms, reveals 600–1200ms, camera/scene changes 1200–2000ms, ambient loops 4–12s.
- **Stagger**: 40–100ms per item or line.
- **Springs** (for physical things): stiffness 200–400, damping 18–30.
- **Hold and release**: big moments pause (a hold of 150–300ms) before moving. Motion with no rest looks cheap.

## 8. Signature moments (an *experience*, not just a text effect)

A direction needs one moment people will describe to a friend. Patterns to adapt (always tie them to the person):
- **Refraction reveal**: their name or work seen *through* a moving glass object.
- **Transformation across scroll**: one object morphs or changes material across sections (chrome → glass → light) and tells their story.
- **Cursor as light**: the pointer is a light source; the world is lit only where you look.
- **Pull it apart**: drag or scroll to explode an object into its parts (for builders: show how a project is made).
- **Time / weather relight**: the scene's light changes with scroll or real local time (their city's time).
- **Collect and insert**: pick an object (cartridge, card, record), and it flies into a device that "plays" the project.
- **Physics toy**: objects you can push, throw or stack, which settle into the work index.
- **Draw-on**: lines or diagrams draw themselves as you arrive, ending in a real number or a fact.
- **Sound-reactive** (always opt-in): the world responds to their music, voice or instrument.
Plus **one house text effect** (decode, mask-slide, stretch, ink-bleed…) used for every label entrance.

## 9. Polished tier without 3D (still not basic)

- **WebGL on images**: DOM images rendered as WebGL planes (OGL or R3F) for hover distortion (RGB shift 2–6px, wave 0.02–0.05), scroll-velocity skew (max 3–6°), and liquid transitions between images.
- **Image treatment**: duotone, grain, halftone or a consistent color grade across all project media, so the work looks like one show.
- **Masks and crops**: clip-path reveals, images inside letterforms, split-screen wipes.
- **View transitions**: shared-element transitions between the index and project pages (the thumbnail becomes the hero).
- **Cursor**: a contextual cursor with verbs ("OPEN", "DRAG", "PLAY") and magnetic pull on primary targets (strength 0.2–0.4).

## 10. Type shortlist (less overused; check the license for each project)

- **Squared / techno**: Chakra Petch, Oxanium, Tomorrow, Michroma (display only).
- **Grotesk with character**: Schibsted Grotesk, Familjen Grotesk, Hanken Grotesk, Host Grotesk, Funnel Display / Funnel Sans, Archivo (width axis), Bricolage Grotesque (opsz and width).
- **Serif display**: Gloock, Young Serif, Bodoni Moda (opsz), Cormorant (light italic), Libre Caslon Display.
- **Serif text**: Newsreader, Literata, Source Serif 4.
- **Mono**: Martian Mono (width axis), IBM Plex Mono, Commit Mono (OFL, GitHub), Departure Mono (pixel, OFL, GitHub).
- **Expressive display**: Big Shoulders Display, Anybody (width axis), Unbounded, Silkscreen (HUD micro-type only).
- Avoid as defaults: see the banned font list in `art-direction.md` §2.

## 11. Preview recipe (plain three.js, no build step)

Previews in PITCH mode are single HTML files. For 3D directions, use **real** three.js so the preview shows real light and material. Starter:

```html
<script type="importmap">{"imports":{
  "three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
  "three/addons/":"https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"}}</script>
<script type="module">
import * as THREE from 'three';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { FilmPass } from 'three/addons/postprocessing/FilmPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color('#0b1112');          // the direction's void
scene.fog = new THREE.FogExp2('#0b1112', 0.08);
const pmrem = new THREE.PMREMGenerator(renderer);
scene.environment = pmrem.fromScene(new RoomEnvironment(renderer), 0.04).texture;

const camera = new THREE.PerspectiveCamera(30, innerWidth / innerHeight, 0.1, 100);
camera.position.set(0, 0.3, 7);

// Stand-in subject: finished material + designed light (replace the geometry per direction)
const subject = new THREE.Mesh(
  new THREE.TorusGeometry(1.4, 0.45, 64, 200),
  new THREE.MeshPhysicalMaterial({ transmission: 1, thickness: 1.2, roughness: 0.05, ior: 1.45,
    iridescence: 0.6, iridescenceIOR: 1.3, color: '#e9f9ff' }));
scene.add(subject);
const key = new THREE.DirectionalLight('#cfe8ff', 2.5); key.position.set(-3, 4, 2); scene.add(key);
const rim = new THREE.DirectionalLight('#7dc2f0', 4);   rim.position.set(3, 1, -4); scene.add(rim);

const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
composer.addPass(new UnrealBloomPass(new THREE.Vector2(innerWidth, innerHeight), 0.6, 0.4, 0.85));
composer.addPass(new FilmPass(0.25, false));
composer.addPass(new OutputPass());

const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
renderer.setAnimationLoop((t) => {
  if (!reduce) subject.rotation.y = t * 0.0002;
  composer.render();
});
addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight; camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight); composer.setSize(innerWidth, innerHeight);
});
</script>
```

- Put type **behind** the glass (a `CanvasTexture` plane, or HTML behind a transparent canvas) to show the refraction moment.
- Build stand-in subjects from primitives combined with care: lathe, extrude, instanced steps, tubes. Give them the direction's finished materials, and label them "stand-in for the Blender hero" in the page corner.
- Add a frame switcher (keys `1–6`, or buttons) and a `?kf=<n>` URL param that jumps to each key frame, so screenshots are exact.
- Keep each preview under ~500 lines. It's a taste test of the key frames, not the site.

## 12. Budgets (so craft ships)

- Desktop: ≤ 2.5 MB of 3D assets for first view (Draco/KTX2), 60 fps on a 2020 laptop GPU, DPR cap 2.
- Phone: DPR cap 1.5, transmission samples 3–4, particles ×0.25–0.5, no fluid sim, no CA.
- Quality tiers via a performance monitor. Drop resolution and effects before dropping the subject.
