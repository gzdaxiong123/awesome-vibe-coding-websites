# Hand-Raised Silver Hollowware Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Sculptural museum-gallery flagship for [BRAND], a fictional hand-raised sterling and Britannia silver hollowware atelier in [ATELIER_CITY]. Opens into a cool northern-daylight hero anchored by a hand-raised satin sterling pouring pitcher and lidded cylindrical tea caddy on honed volcanic basalt (./images/hero-silver-hollowware-vessels.webp) with crisp pale gallery negative space on the left framing Fraunces display typography, alloy purity readouts, and primary actions to the Interactive Silver Vessel Studio and Collector Commission Drawer. Flows through a Signature Interactive Silver Alloy & Vessel Cross-Section Studio (select Silver Purity 958 Britannia Silver / 925 Fine Sterling / Oxidized Patina Sterling, Vessel Profile Fluted Pouring Pitcher / Cylindrical Tea Caddy / Wide Ceremonial Bowl, and Planishing Finish Mirror Burnished / Fine Faceted Satin / Raw Cross-Peen Hammered while rendering a live SVG architectural vessel cross-section with exact wall-gauge thickness mm, starting disc diameter mm, finished silver weight in grams and troy ounces, raising & annealing courses, and bespoke quote saved into a slide-over Collector Commission Drawer persisted in localStorage), a Three-Plate Permanent Collection Gallery (Museum Plinth Vessel Trio, Ceremonial Tea Caddy & Curved Scoop, Satin Planished Facets Macro), a Steel-Stake Raising & Annealing Protocol (./images/steel-stake-raising.webp and ./images/silversmith-hammers-bench.webp), and a Private Gallery & Architectural Tableware Commission Band.

- Audience: Contemporary silversmith ateliers, museum craft galleries, architectural tableware designers, and precious-metal object collectors.
- Goal: Celebrate single-sheet hand-raising discipline, specular planished light, and heirloom precious-metal permanence while converting collectors and curators into bespoke vessel commissions.
- Tone: Luminous, sculptural, disciplined, timeless — Nordic craft museum meets northern-lit silversmith anvil.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 silver purity alloys (958 Britannia, 925 Sterling, Oxidized Sterling), 3 vessel silhouettes with SVG profile paths, wall gauge mm, gram & troy-ounce tables, 3 planishing textures, 3 collection editions, and 4 raising stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Silversmith atelier name (default: "Stake & Silver"). Fictional contemporary hand-raised silver hollowware studio name
- [ATELIER_CITY] — Workshop city (default: "Sheffield & Copenhagen"). Fictional European silversmith workshop cities
- [HERO_HEADLINE] — Hero headline (default: "Single silver sheets raised slowly by hammer and stake."). 7-10 word sculptural silversmithing headline
- [VESSEL_BASE] — Starting vessel commission (default: "£2,400"). Starting hand-raised sterling vessel commission price
- [ATELIER_EMAIL] — Gallery commission email (default: "bench@stakesilver.example"). Fictional silversmith gallery email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hand-raised-silver-hollowware-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/hand-raised-silver-hollowware-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/hand-raised-silver-hollowware-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
