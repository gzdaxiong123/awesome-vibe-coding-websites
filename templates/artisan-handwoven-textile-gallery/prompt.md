# Artisan Handwoven Textile Gallery

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Sunlit architectural gallery flagship for [BRAND], a fictional contemporary handwoven rug and wall-tapestry house in [GALLERY_CITY]. Opens into an editorial full-bleed hero anchored by a serene raw lime-plaster gallery salon photograph (./images/hero-textile-salon.webp) with soft left shadowed plaster keeping Fraunces display typography crisp over calm negative space, tactile provenance badges, and primary paths to the Interactive Room-Scale Rug Planner and Woven Editions Catalogue. Flows through a Signature Interactive SVG Room-Scale & Pile Proportion Planner (choose among 3 architectural rooms — Living Salon, Dining Hall, Gallery Corridor — and toggle standard loom formats 200×300cm, 250×350cm, 300×400cm, or Custom Runner while watching a clean architectural SVG top-down floor plan resize the woven rug beneath scaled oak furniture footprints with live clearance margin cm, knot count per m², pile height mm, estimated loom weaving weeks, and exact price calculation), a Filterable Woven Editions Catalogue (Hand-Knotted Wool, Raw Silk Relief, Flat-Weave Kilim, Wall Tapestries — each card showing fiber ratio, botanical dye palette chips, and 'Add 20×20cm Yarn Swatch' synced to a slide-over Swatch Box & Trade Inquiry Drawer persisted in localStorage), a Tactile Loom & Botanical Dye Editorial Essay (Merino Tuft Macro, Natural Dye Yarn Skeins, Upright Wooden Hand-Loom, Dining Kilim Room), and a Trade Gallery Showroom Appointment band.

- Audience: Contemporary rug galleries, artisanal handwoven textile houses, interior architects specifying custom carpets, and luxury tactile home-object storefronts.
- Goal: Evoke serene sunlight, tactile raw-wool warmth, and architectural precision while making it effortless for interior designers and collectors to size rugs accurately and order physical yarn swatch boxes.
- Tone: Sunlit, serene, architectural, tactile — Cereal Magazine interior monograph meets heirloom weaving guild.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 room floor-plan SVG geometries, 4 loom rug dimensions with pricing and weaving weeks, 6 woven textile editions, and 4 botanical dye provenance cards in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Textile gallery name (default: "Trama & Terra"). Fictional architectural handwoven rug & textile gallery name
- [GALLERY_CITY] — Gallery city (default: "Copenhagen & Oaxaca"). Fictional gallery and weaving guild cities
- [HERO_HEADLINE] — Hero headline (default: "Architectural wool and raw silk knotted strictly by hand."). 6-10 word serene gallery display headline
- [SWATCH_FEE] — Swatch kit deposit (default: "$35 Credited Deposit"). Bespoke physical yarn swatch box pricing note
- [GALLERY_EMAIL] — Gallery trade email (default: "trade@tramaterra.example"). Fictional showroom trade email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisan-handwoven-textile-gallery in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisan-handwoven-textile-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisan-handwoven-textile-gallery · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
