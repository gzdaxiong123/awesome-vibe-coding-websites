# Bean-to-Bar Chocolate Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Sensory luxury direct-to-consumer storefront for [BRAND], a fictional single-origin bean-to-bar chocolate atelier roasting micro-lot harvests in [STUDIO_CITY]. Opens into a tactile editorial hero anchored by dramatic macro photography of geometric tempered dark chocolate shards on travertine, warm Fraunces display typography, harvest provenance strip, and direct paths to the Interactive Terroir Flavor Explorer and Tasting-Flight Box Builder. Flows through a Signature Interactive Single-Origin Terroir & SVG Flavor-Radar Explorer (click across 5 original single-estate bars — 72% Esmeraldas Floral, 78% Sambirano Citrus, 68% Piura Roasted Oat, 84% Kilombero Smoked Plum, 70% Toledo Spiced Fig — watching a live 5-axis SVG Flavor Radar Chart morph smoothly across Floral, Citrus, Nutty, Berry, and Roasted Spice axes alongside roast time, conch hours, and direct 'Add Bar' action), an Interactive Build-a-Tasting-Flight 4-Bar Box Builder (select any 4 bars into visual flight slots, pick complimentary gift card note, add entire flight to the slide-over Cart Drawer persisted in localStorage with live quantity & subtotal controls), a Craft Process & Melanger Macro Spread, and a Transparent Farm-Gate Harvest Price Ledger comparing direct-trade premiums paid to partner cooperatives.

- Audience: Craft bean-to-bar chocolate makers, specialty cacao roasters, gourmet luxury food DTC brands, and sensory editorial e-commerce stores.
- Goal: Make visitors practically taste the single-origin terroir through museum-grade macro food photography, interactive flavor science, and effortless tasting-box conversion.
- Tone: Sensory, refined, earthy, deeply transparent — fine-wine sommelier meets tactile cacao craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 5 single-origin chocolate bars with 5-axis flavor radar values, tasting-flight bundle pricing, 4 stone-grinding craft stages, and farm-gate transparency ledger rows in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Chocolate atelier name (default: "Cacao & Loom"). Fictional bean-to-bar chocolate maker name
- [STUDIO_CITY] — Roastery city (default: "Portland & Oaxaca"). Fictional chocolate studio city
- [HERO_HEADLINE] — Hero headline (default: "Single-estate cacao, stone-ground for seventy-two hours."). 6-10 word sensory display headline
- [FLIGHT_PRICE] — 4-bar tasting flight price (default: "$46"). Tasting flight box retail price
- [ATELIER_EMAIL] — Atelier contact email (default: "tasting@cacaoloom.example"). Fictional customer email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bean-to-bar-chocolate-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bean-to-bar-chocolate-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bean-to-bar-chocolate-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
