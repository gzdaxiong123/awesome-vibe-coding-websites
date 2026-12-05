# Architectural Hand-Blown Glass Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Luminous editorial gallery flagship for [BRAND], a fictional architectural hand-blown glass studio in [STUDIO_CITY]. Opens into a sunlit gallery hero anchored by ribbed Venetian amber, cobalt, and smoked-olive mouth-blown vessels casting colored caustics across a travertine plinth (./images/hero-optical-glass-plinth.webp) with calm left travertine negative space framing Fraunces display typography, 1,150°C furnace readouts, and primary actions to the Interactive Glass Commission Studio and Architect Sample Kit Drawer. Flows through a Signature Interactive Optical Glass & Architectural Commission Configurator (switch 3 architectural forms — Fluted Atrium Pendant, Ribbed Monolith Vessel, Modular Daylight Screen — choose 4 optical glass tints — Venetian Honey Amber, Lagoon Cobalt, Smoked Olive, Seeded Crystal — and select Surface Finish Optic Ribbed / Acid-Etched Satin / Cold-Worked Bevel while watching a crisp live refractive SVG Architectural Glass Elevation & Caustic Preview redraw ribbed optics, suspension drop height, annealing cycle hours, estimated piece weight kg, and commission quote saved into a slide-over Commission Dossier Drawer persisted in localStorage), a Three-Plate Hot-Shop & Spatial Monograph (Atrium Fluted Pendant Installation, 1,150°C Furnace Molten Gather, Kiln-Cast Frosted Daylight Partition), an Optical Cane Color Library & Cold-Working Studio section (./images/optical-cane-library.webp and ./images/cold-working-bevel.webp), and a Private Gallery Viewing & Architect Inquiry Band.

- Audience: Architectural glass studios, bespoke lighting ateliers, gallery-grade craft houses, and hospitality/interior architects commissioning sculptural glass.
- Goal: Convey serene optical luminosity, molten furnace authenticity, and architectural specification rigor while converting architects and collectors into configured sample-kit and commission dossiers.
- Tone: Luminous, gallery-calm, elemental, refined — Murano optical craft meets Nordic architectural daylight.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 architectural glass forms, 4 optical tints with hex/refraction indices, 3 surface finishes, 4 firing-to-annealing stages, and 3 realized installations in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Glass studio name (default: "Vetro & Ljus"). Fictional Venetian-Nordic architectural glass studio name
- [STUDIO_CITY] — Studio location (default: "Venice & Copenhagen"). Fictional hot-shop and gallery cities
- [HERO_HEADLINE] — Hero headline (default: "Daylight held in mouth-blown architectural glass."). 6-9 word poetic architectural headline
- [COMMISSION_BASE] — Starting edition price (default: "€4,800"). Starting gallery edition or pendant commission price
- [STUDIO_EMAIL] — Gallery inquiry email (default: "atelier@vetroljus.example"). Fictional gallery email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architectural-hand-blown-glass-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architectural-hand-blown-glass-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architectural-hand-blown-glass-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
