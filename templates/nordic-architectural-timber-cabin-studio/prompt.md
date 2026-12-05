# Nordic Architectural Timber Cabin Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Monumental Nordic architecture flagship for [BRAND], a fictional prefabricated cross-laminated timber (CLT) and glass wilderness cabin studio in [STUDIO_REGION]. Opens into a dramatic blue-hour twilight hero anchored by a glowing charred-larch glass forest cabin nestled in pine boulders (./images/hero-nordic-cabin-dusk.webp) with calm left pine-night negative space framing Fraunces display typography, passive thermal U-value readouts, and primary actions to the Interactive Cabin Configurator and Site Consultation Drawer. Flows through a Signature Interactive Cabin Footprint & Off-Grid Energy Configurator (toggle 3 architectural typologies — Model S32 32m² Solo Studio, Model F58 58m² Two-Bay Forest Pavilion, Model C94 94m² Courtyard Retreat — select Exterior Cladding Charred Larch / Untreated Silver Cedar / Standing-Seam Zinc, and toggle Off-Grid Add-Ons Integrated Roof Solar 6.4kW, Cantilevered Cedar Sauna Wing, and Wood-Burning Thermal Hearth while watching a crisp architectural SVG Top-Down Floor Plan redraw room bays, glazing spans, dimensions in meters, passive envelope U-value W/m²K, net CO₂ stored in CLT tons, crane assembly days, and live turnkey estimate saved into a slide-over Site Dossier Drawer persisted in localStorage), a Three-Plate Built Works & Craft Monograph (Lake-View Douglas Fir Hearth, Precision CNC CLT Mortise Joinery, Cantilevered Fjord Sauna Deck), a Factory Prefab to 4-Day Crane Assembly Timeline alongside the Basswood Architectural Model (./images/basswood-scale-model.webp), and a Site Feasibility Consultation Band.

- Audience: Nordic prefab architecture studios, sustainable CLT cabin builders, bespoke modular home architects, and architectural real-estate developers.
- Goal: Project Nordic architectural stillness, precision structural engineering, and off-grid confidence while converting landowners into configured site feasibility dossiers.
- Tone: Quiet, structural, blue-hour luminous, Nordic-precise — Scandinavian architecture monograph meets precision timber mill.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 architectural cabin typologies with exact SVG blueprint room coordinates, 3 exterior cladding specs, 3 off-grid module add-ons, and 4 crane-assembly stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Architecture studio name (default: "Skog & Spant"). Fictional Nordic architectural timber cabin studio name
- [STUDIO_REGION] — Studio region (default: "Oslo & Gothenburg"). Fictional Scandinavian studio cities
- [HERO_HEADLINE] — Hero headline (default: "Precision timber shelters craned silently into Nordic forest."). 6-10 word crisp architectural headline
- [BASE_TURNKEY] — 32m² studio starting price (default: "€128,000"). Starting turnkey cabin price
- [STUDIO_EMAIL] — Architecture inquiry email (default: "sites@skogspant.example"). Fictional architectural studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/nordic-architectural-timber-cabin-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/nordic-architectural-timber-cabin-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/nordic-architectural-timber-cabin-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
