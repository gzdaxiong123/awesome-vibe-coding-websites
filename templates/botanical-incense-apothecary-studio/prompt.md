# Botanical Incense & Apothecary Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Sensory architectural apothecary storefront for [BRAND], a fictional Kyoto-meets-Grasse botanical incense and copper-alembic hydrosol house in [STUDIO_CITY]. Opens into a hypnotic low-key hero anchored by a matte-black charcoal incense cone emitting a gossamer vertical ribbon of white smoke on honed basalt (./images/hero-incense-smoke.webp) with calm left volcanic charcoal negative space for Fraunces display typography, botanical extraction telemetry, and primary paths to the Interactive Scent Accord Composer and Botanical Editions Store. Flows through a Signature Interactive Scent Accord Pyramid & Burn-Ritual Composer (pick 1 Top Note — Yuzu Peel, Hinoki Needle, Green Bergamot — 1 Heart Note — Smoked Cedar, Wild Cypress, Orris Root — and 1 Base Note — Aged Sandalwood, Vetiver Root, Frankincense Resin — watching a crisp SVG Concentric Atmospheric Diffusion Ring & 3-tier Pyramid morph live with custom accord poetry, burn time minutes, optimal room m², and direct 'Add Custom Discovery Vial Set to Bag'), a Filterable Botanical Editions Store (Hand-Rolled Incense, Copper Hydrosols, Charcoal Resin Cones, Bronze & Ceramic Burners using ./images/amber-flacons-stone.webp, ./images/incense-burner-ritual.webp, ./images/raw-botanical-ingredients.webp) synced to a slide-over Apothecary Bag persisted in localStorage, a Three-Chapter Copper Alembic & Wild-Harvesting Essay (Copper Still Steam Distillation, Raw Botanicals Herbarium, Quiet Cedar Sanctuary), and a Private Scent Consultation Visit band.

- Audience: Artisanal incense houses, botanical apothecaries, natural home-fragrance studios, and minimalist wellness luxury storefronts.
- Goal: Evoke meditative quietude, natural botanical purity, and museum-grade visual restraint while converting visitors into discovery kits and incense rituals.
- Tone: Meditative, poetic, botanical, elemental — wabi-sabi quietude meets French copper distillation.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all brand variables, 9 botanical notes (3 Top, 3 Heart, 3 Base) with diffusion radius & mood metadata, 6 apothecary products, and copper-alembic distillation yield ratios in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Apothecary studio name (default: "Kōro & Still"). Fictional botanical incense & copper-alembic apothecary name
- [STUDIO_CITY] — Distillery city (default: "Kyoto & Provence"). Fictional studio and distillation cities
- [HERO_HEADLINE] — Hero headline (default: "Wild cedar, charcoal, and copper-distilled mountain air."). 6-10 word elemental poetic headline
- [DISCOVERY_PRICE] — Discovery set price (default: "$54"). Botanical incense & hydrosol discovery set price
- [APOTHECARY_EMAIL] — Studio contact email (default: "sanctuary@korostill.example"). Fictional studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/botanical-incense-apothecary-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/botanical-incense-apothecary-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/botanical-incense-apothecary-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
