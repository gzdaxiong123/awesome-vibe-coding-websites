# Heritage Bonsai & Moss Conservatory

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Tranquil architectural bonsai conservatory flagship for [BRAND], a fictional hinoki-timber nursery and living moss gallery in [CONSERVATORY_REGION]. Opens into a mist-lit conservatory hero anchored by an ancient sculpted Japanese black pine in an unglazed dark Tokoname stoneware tray on poured concrete (./images/hero-black-pine-bonsai.webp) with calm pale lime-plaster negative space on the left framing Cormorant Garamond display typography, specimen cultivation readouts, and primary actions to the Interactive Seasonal Care Planner and Specimen Dossier Drawer. Flows through a Signature Interactive Seasonal Microclimate & Bonsai Care Planner (select Tree Species Japanese Black Pine / Hinoki Cypress / Japanese Mountain Maple / Shimpaku Juniper, Placement Climate Temperate Outdoor Courtyard / Bright Alpine Terrace / Sheltered Winter Cold-Frame, and Volcanic Substrate Pure Fired Akadama / Akadama + Pumice Drain Mix / Acidic Kanuma Blend while rendering a live SVG 4-Season Vitality, Watering & Pruning Cadence Chart across Spring/Summer/Autumn/Winter, daily sun-hour target, repotting interval, and specimen acquisition or seasonal boarding fee saved into a slide-over Specimen Dossier Drawer persisted in localStorage), a Three-Plate Heritage Specimens Gallery (Cedar Bench Evergreen Row, Translucent Autumn Mountain Maple, Aged Pine Nebari & Velvet Moss Macro), a Cultivation Tools & Moss Courtyard Protocol (./images/bonsai-shears-akadama-bench.webp and ./images/moss-courtyard-alcove.webp), and a Private Conservatory Viewing & Winter Boarding Inquiry Band.

- Audience: Architectural bonsai nurseries, botanical conservatories, Japanese garden ateliers, and living-sculpture collectors.
- Goal: Convey multi-decade horticultural patience, Tokoname ceramic harmony, and disciplined seasonal stewardship while converting collectors into private conservatory appointments, acquisitions, and winter boarding plans.
- Tone: Tranquil, architectural, horticultural-exact, mist-lit — Kyoto hinoki timber pavilion meets slow botanical mastery.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 4 heritage species with 4-season watering/sun/pruning arrays, 3 microclimate placements, 3 volcanic soil substrates, 3 curated specimens with canopy cm & Tokoname tray specs, and 4 seasonal cultivation stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Bonsai conservatory name (default: "Koke & Hinoki"). Fictional architectural bonsai and moss conservatory name
- [CONSERVATORY_REGION] — Conservatory region (default: "Kyoto & Bainbridge"). Fictional temperate botanical conservatory locations
- [HERO_HEADLINE] — Hero headline (default: "Living mountain pines shaped slowly by season and stone."). 7-10 word tranquil architectural bonsai headline
- [SPECIMEN_BASE] — Starting specimen price (default: "$1,850"). Starting curated mature bonsai specimen acquisition price
- [CONSERVATORY_EMAIL] — Conservatory appointment email (default: "bench@kokehinoki.example"). Fictional bonsai conservatory email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/heritage-bonsai-moss-conservatory in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/heritage-bonsai-moss-conservatory?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/heritage-bonsai-moss-conservatory · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
