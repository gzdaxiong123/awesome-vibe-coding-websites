# Outdoor Urban Furniture Manufacturer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An architectural B2B flagship website for [BRAND], a fictional sustainable civic street-furniture manufacturer based in [CITY]. Opens into a full-bleed sunlit architectural public-plaza photograph showing concrete-and-timber benches and weathered-copper details, paired with crisp Space Grotesk display typography and direct access to the Signature Interactive Park Planner. In the Park Planner, landscape architects select product modules (Architectural Timber Bench, Weathered Copper Canopy Pergola, Cast-Recycled Bike Arc, Stone Wayfinding Monolith, Modular Planter Basin) and click or place them directly onto a top-down architectural SVG plaza blueprint (with Undo, Clear, Load Preset Plaza — 'Waterfront Promenade' / 'University Quad' / 'Transit Pocket Park') while a live specification sidebar calculates Total Modules, Recycled Steel & FSC Timber Mass (kg), Embodied CO2 Saved vs Virgin Concrete (kg), and Estimated Project Budget — plus a one-click 'Export Spec Schedule (.json / Print Summary)' and 'Attach Layout to Architect Quote'. Includes a filterable 6-product B2B Catalog with dimensional blueprints & wind/load ratings, Material Sustainability Provenance, 3 Civic Installation Case Studies, and an Architect Quote Request Drawer persisted in localStorage.

- Audience: Landscape architects, municipal urban planners, sustainable site-furniture manufacturers, and industrial architecture studios.
- Goal: Fuse museum-grade civic architectural photography with a genuinely practical interactive top-down Park Planner and carbon/quote estimator.
- Tone: Nordic-Japanese architectural authority, tactile material honesty, crisp engineering specs — zero generic industrial catalog clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all copy, variable defaults, 6 architectural street-furniture modules with exact dimensions/unit prices/recycled CO2 savings, 3 preset Park Planner plaza layouts, and 3 municipal case studies in src/content.ts.
  - Download all 6 generated architectural photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Manufacturer name (default: "Kaldor Civic"). Fictional architectural site-furniture manufacturer
- [CITY] — Foundry & studio city (default: "Malmo & Zurich"). Manufacturing headquarters city
- [HERO_HEADLINE] — Hero editorial headline (default: "Civic permanence cast in recycled stone, oak, and weathered copper."). 6-11 word architectural headline
- [WARRANTY_YEARS] — Structural warranty (default: "25-Year Structural Warranty"). Civic durability guarantee
- [SPEC_EMAIL] — Architect specification email (default: "specs@kaldorcivic.example"). Fictional B2B specification desk email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/outdoor-urban-furniture-manufacturer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/outdoor-urban-furniture-manufacturer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/outdoor-urban-furniture-manufacturer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
