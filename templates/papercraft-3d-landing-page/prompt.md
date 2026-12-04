# Papercraft 3D Landing Page

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A one-page landing site for [BRAND], [PRODUCT]. The whole page is a folded-paper world rendered in WebGL behind the HTML: a full-viewport canvas shows a cut-paper diorama, and the page sections scroll over it as paper objects. The first screen is [TOWN], a paper hillside town at golden hour, already colourful in the very first frame. On load a flat sheet of stationery folds itself into a paper plane and takes [CARGO] on board; scrolling then flies the plane along one continuous path through five stops (layered hills, a river, a market square, a coast, a lighthouse), and each stop is one section: how it works, stamps and stationery, pricing, letters from members, sign-up. The scroll journey is also one full day: the sky runs from golden hour through night and sunrise back to golden hour, so the visitor watches a letter take exactly a day to arrive. Build it so that any single frame, paused anywhere, looks like a finished poster.

- Audience: [AUDIENCE]. They are deciding in a few seconds whether this is a toy or a product, so the scene must charm them and the sections must still answer the plain questions: what is it, how does it work, what does it cost, how do I start.
- Goal: Get the visitor to the sign-up form at the lighthouse and have them press [PRIMARY_CTA]. The same button sits in the hero and the header and scrolls to that form.
- Tone: Warm, unhurried and specific. Short sentences, plain words, a little dry humour about waiting. Never cute for the sake of it and never techy: no mention of 3D, shaders or how the page was made.

## Stack
- Framework: Vite 5 + vanilla TypeScript
- Styling: Vanilla CSS, custom properties
- Libraries: three 0.187 (WebGL renderer, custom ShaderMaterial, BufferGeometryUtils from three/addons) (MIT), gsap 3.15 with its ScrollTrigger plugin (Standard no-charge GSAP license (free, commercial use allowed)), lucide (icons) (ISC), @fontsource-variable/fraunces (OFL-1.1), @fontsource-variable/figtree (OFL-1.1), @fontsource-variable/caveat (OFL-1.1), vite 5.4 and typescript 5.6 (dev only) (MIT / Apache-2.0)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - package.json scripts: dev = vite, build = vite build, preview = vite preview. vite.config.ts sets base to './', build.sourcemap to false and build.target to es2020.
  - Files: index.html (markup for every section plus the inline hero poster SVG), src/main.ts, src/content.ts (every word of copy, the stop names, prices, stamps and letters, built from the variables), src/styles.css, src/scene/ (stage.ts, paperMaterial.ts, shaders/paper.vert.glsl and paper.frag.glsl imported with ?raw, shapes.ts, plane.ts, path.ts, sky.ts, stops/town.ts, hills.ts, river.ts, square.ts, cove.ts, light.ts), src/ui/ (header.ts, panels.ts, stamps.ts, pricing.ts, signup.ts, sound.ts, posters.ts).
  - Fonts: import '@fontsource-variable/fraunces/full.css' and '@fontsource-variable/fraunces/full-italic.css' (these include the opsz, SOFT and WONK axes), '@fontsource-variable/figtree' and '@fontsource-variable/caveat' in main.ts. CSS family names are 'Fraunces Variable', 'Figtree Variable' and 'Caveat Variable'.
  - Put the five core colours and six supporting shades in :root as CSS custom properties and export the same hex values from src/scene/palette.ts; the scene and the HTML read from these two places only.
  - Renderer: new WebGLRenderer({ antialias: true, alpha: false, powerPreference: 'high-performance' }), outputColorSpace SRGBColorSpace, toneMapping NoToneMapping, no shadow maps, no post-processing. The paper fragment shader ends with the colorspace_fragment include so a sheet in full light renders within 4% of its hex value.
  - Register ScrollTrigger once with gsap.registerPlugin and call ScrollTrigger.config({ ignoreMobileResize: true }). Scrolling is native: no smooth-scroll library, no pinning, no wheel or touch handlers that prevent default.
  - All scattered details (tree positions, star positions, stamp tilts, grain offsets) come from one seeded pseudo-random generator (mulberry32, seed 6401) so every build and every reload looks identical.
  - All landscape silhouettes are defined once in src/scene/shapes.ts as arrays of 2D points. The 3D layers turn them into THREE.Shape and ShapeGeometry; src/ui/posters.ts turns the same arrays into inline SVG for the static fallback. Flat sheets of one layer in one stop are merged into a single geometry with vertex colours so each layer is one draw call.
  - Icons: import only the icons listed under Assets from the lucide package and render them as inline SVG with stroke-width 1.75; if the installed version's createIcons API differs, copy those icons' SVG markup from the package instead.
  - Write ASSETS.md at the project root listing the three font packages, lucide, three and gsap with source URL, author and license, and stating that every image, stamp, poster and sound is drawn or synthesized in code.

## Variables
- [BRAND] — Brand name (default: "Dayfold"). Invented product name; shown in the header wordmark, the hero and the footer.
- [PRODUCT] — What it is (default: "a slow-mail pen-pal app where every letter takes one day to arrive"). One clause that completes the sentence '[BRAND] is ...'.
- [AUDIENCE] — Who it is for (default: "people who miss finding a real letter in the mailbox"). Completes 'For ...' in the hero eyebrow.
- [CARGO] — What the paper plane carries (default: "a letter"). The thing that travels from the first screen to the last stop. It is drawn as a small terracotta paper parcel on the plane's back.
- [TOWN] — Name of the paper town (default: "Larkhollow"). Invented place name for the hero town. Never a real place.
- [PRIMARY_CTA] — Main button label (default: "Claim your mailbox"). 2 to 4 words; used in the header, the hero and the sign-up form.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/papercraft-3d-landing-page in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/papercraft-3d-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
Inspired by Folded-paper 3D scroll journey landing page for a slow-mail pen-pal app by @thatxliner — https://news.ycombinator.com/item?id=48548167
— Prompt by VibeFather · https://vibefather.ai/t/papercraft-3d-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
