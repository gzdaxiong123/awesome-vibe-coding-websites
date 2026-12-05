# Bespoke Steel Bicycle Framebuilder

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Precision cycling-craft flagship for [BRAND], a fictional custom fillet-brazed steel bicycle framebuilder in [ATELIER_CITY]. Opens into a dawn alpine editorial hero featuring a British-racing-green custom steel gravel bicycle with tan-wall tires beside a misty mountain wall (./images/hero-steel-gravel-alpine.webp) with calm left misty-slate negative space framing Fraunces display typography, brass-fillet metallurgy readouts, and primary actions to the Interactive Frame Geometry Blueprint and Build-Slot Dossier Drawer. Flows through a Signature Interactive Rider Geometry Blueprint & Enamel Atelier Configurator (slide Rider Height 160–196 cm, pick Discipline All-Road Randonneur / Alpine Gravel / Ultralight Road, select Tube Set Air-Hardened 853 / Double-Butted Spirit / Seamless Stainless XCr, and pick Wet-Enamel Livery Racing Pine / Ochre Clay / Alpine Slate / Raw Clear-Coat while watching a crisp parametric SVG Bicycle Frame & Fork Geometry Blueprint dynamically adjust frame triangle proportions, paint color, tire clearance silhouette, exact Stack mm, Reach mm, Head-Tube Angle °, Fork Trail mm, target raw frame weight g, and build deposit saved into a slide-over Build Dossier Drawer persisted in localStorage), a Three-Plate Craft & Built Rigs Showcase (Hand-Filed Brass Fillet Macro, Precision Frame Alignment Jig, Hand-Stitched Leather & Silver Cockpit), an Enamel Paint Atelier & Fit Room section (./images/enamel-paint-tubes.webp and ./images/fit-atelier-showroom.webp) with a 4-stage Torch-to-Enamel Production Protocol, and a Fit Studio Reservation & Build Queue Band.

- Audience: Custom bicycle framebuilders, bespoke cycling workshops, artisanal sports-craft ateliers, and hand-built industrial design houses.
- Goal: Fuse precision steel metallurgy, ergonomic fitting authority, and alpine touring romance while converting riders into saved geometry blueprints and fit-studio appointments.
- Tone: Mechanical-poetic, disciplined, alpine-crisp, tactile — torch-brazed workshop craft meets timeless European cycling monograph.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 cycling disciplines with base geometry formulas (stack, reach, HTA, trail, clearance), 3 steel tube sets, 4 wet-enamel paint liveries, 3 commissioned builds, and 4 torch-to-paint stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Framebuilder studio name (default: "Brazed & Pine"). Fictional custom steel bicycle framebuilder name
- [ATELIER_CITY] — Workshop city (default: "Portland & Bergamo"). Fictional framebuilder workshop cities
- [HERO_HEADLINE] — Hero headline (default: "Fillet-brazed steel bicycles mitered to one rider alone."). 6-10 word evocative cycling craft headline
- [FRAMESET_BASE] — Custom frameset starting price (default: "$4,400"). Starting bespoke frameset deposit or price
- [STUDIO_EMAIL] — Workshop inquiry email (default: "bench@brazedpine.example"). Fictional framebuilder email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-steel-bicycle-framebuilder in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-steel-bicycle-framebuilder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-steel-bicycle-framebuilder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
