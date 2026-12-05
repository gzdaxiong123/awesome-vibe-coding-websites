# Artisan Mineral Oil Paint Mill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Luminous fine-art colourman flagship for [BRAND], a fictional stone-mulled natural mineral oil paint mill in [MILL_CITY]. Opens into a sunlit Carrara marble hero anchored by vivid hand-ground lapis ultramarine, malachite emerald, and cinnabar red pigment mounds beside a clear glass muller and glossy mulled ultramarine swirl (./images/hero-mineral-pigments-muller.webp) with calm marble-and-linen negative space on the left framing Fraunces display typography, pigment-load metrics, and primary actions to the Interactive Pigment Glaze & Drying Studio and Painter's Box Drawer. Flows through a Signature Interactive Pigment Lightfastness, Opacity & Drying Studio (select Natural Mineral Pigment Genuine Lapis Ultramarine PB29 / Natural Malachite PG39 / Cinnabar Vermilion PR106 / Cyprus Raw Umber PBr7 / Roman Yellow Ochre PY43, Drying Oil Binder Cold-Pressed Baltic Linseed / Pale Walnut Oil / Poppyseed Glaze Oil, and Film Mode Opaque Impasto / Translucent Glaze / Veil Scumble while rendering a live SVG Optical Glaze Layering Swatch over toned linen and Oxidative Touch-Dry Curve in days, ASTM I permanence rating, pigment-to-oil ratio %, particle micron grind, and 40ml hand-filled tube price saved into a slide-over Painter's Box Drawer persisted in localStorage), a Three-Plate Archival Colourman Gallery (Unlabelled Brushed-Aluminum Tubes & Raw Mineral Ores, Oiled Walnut Glaze Palette & Hog-Bristle Brushes, Raw Stretched Belgian Portrait Linen Studio), a Porphyry Mulling & Cold-Pressed Oil Tempering Protocol (./images/porphyry-slab-linseed-oils.webp and ./images/lapis-impasto-macro.webp), and a Custom Batch Milling & Studio Supply Inquiry Band.

- Audience: Fine-art natural pigment mills, museum conservation suppliers, contemporary oil painters, and archival art-materials studios.
- Goal: Celebrate pure single-mineral chroma, zero-filler stone mulling, and centuries-long archival permanence while converting painters and conservators into configured studio paint boxes and custom batches.
- Tone: Chromatic, tactile, scholarly, luminous — seventeenth-century Dutch colourman bench meets modern fine-art monograph.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 5 natural mineral pigments with ASTM/Colour-Index codes, hex swatches, opacity values, and drying-day curves, 3 cold-pressed drying oils, 3 film application modes, 3 colourman editions, and 4 stone-mulling stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Pigment mill name (default: "Porphyry & Lapis"). Fictional fine-art mineral oil paint mill name
- [MILL_CITY] — Mill city (default: "Haarlem & Antwerp"). Fictional Low-Countries colourman workshop cities
- [HERO_HEADLINE] — Hero headline (default: "Crushed mineral stone mulled slowly in cold-pressed linseed."). 7-10 word luminous fine-art pigment headline
- [TUBE_BASE] — Starting 40ml tube price (default: "€34"). Starting 40ml hand-filled mineral earth oil tube price
- [MILL_EMAIL] — Colourman studio email (default: "mill@porphyrylapis.example"). Fictional fine-art pigment mill email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisan-mineral-oil-paint-mill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisan-mineral-oil-paint-mill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisan-mineral-oil-paint-mill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
