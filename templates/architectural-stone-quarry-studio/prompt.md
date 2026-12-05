# Architectural Stone Quarry Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Monumental architectural showcase for [BRAND], a fictional natural stone quarry and architectural slab atelier in [QUARRY_REGION]. Opens into a breathtaking full-bleed architectural hero anchored by a terraced marble mountain quarry cliff photograph (./images/hero-quarry-monolith.webp) with calm left basalt shadow framing Cormorant/Fraunces display typography, quarry altitude coordinates, and primary paths to the Surface Finish Comparator and Trade Sample Crate. Flows through a Signature Interactive Surface Finish & Grazing-Light Comparator (select among 4 tactile finishes — Velvet Honed, Bush-Hammered Relief, Thermal Flamed, Leather-Brushed — and drag a live Grazing Sun Angle slider from 15° low oblique to 75° overhead that dynamically shifts shadow-relief contrast, specularity notes, DIN slip resistance, porosity %, and recommended interior/exterior usage alongside macro texture photography), a Filterable Monolith Block & Slab Library (Marble, Travertine, Volcanic Basalt, Green Serpentine — each slab displaying block ID, max slab dimension cm, standard thickness mm, quarry vein profile, and 'Add 15×15cm Cut to Sample Crate' synced to a slide-over Trade Sample Crate Drawer persisted in localStorage), a Three-Plate Architectural Realizations Gallery (Bookmatched Slab Hall, Cantilevered Travertine Stair, Monolithic Carved Basalt Basin), and a Responsible Extraction & Water-Recirculation Cutting Ledger paired with Showroom Appointment booking.

- Audience: Architectural stone quarries, bespoke marble and travertine suppliers, interior architects, sculptural furniture designers, and luxury building material showrooms.
- Goal: Project monumental calm and museum-grade material authority while making it effortless for architects to evaluate stone finishes and assemble curated physical sample crates.
- Tone: Monolithic, serene, geological, technically exact — Swiss architectural monograph meets Verona stone yard.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all brand variables, 4 stone finish technical profiles, 6 quarry block slabs across 4 stone families, 3 architectural project case plates, and extraction telemetry in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Stone quarry studio name (default: "Cava Nordica"). Fictional architectural stone quarry & slab studio name
- [QUARRY_REGION] — Quarry region (default: "Apuan Foothills & Verona"). Fictional quarry region or stone district
- [HERO_HEADLINE] — Hero headline (default: "Monolithic architectural stone cut straight from the mountain."). 6-10 word architectural display headline
- [CRATE_LEAD_TIME] — Sample crate dispatch time (default: "48-Hr Trade Dispatch"). Architect sample box shipping lead time
- [STUDIO_EMAIL] — Trade showroom email (default: "slabs@cavanordica.example"). Fictional trade architect inquiry email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architectural-stone-quarry-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architectural-stone-quarry-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architectural-stone-quarry-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
