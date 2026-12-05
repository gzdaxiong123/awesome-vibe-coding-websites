# Artisan Urushi Fountain Pen Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Refined Japanese-inspired lacquer writing-instrument flagship for [BRAND], a fictional hand-turned ebonite and urushi fountain pen atelier in [ATELIER_CITY]. Opens into a serene sunlit raw-linen hero anchored by an uncapped clipless aka-tamenuri urushi fountain pen with gleaming 18k gold nib (./images/hero-urushi-fountain-pen.webp) with calm pale negative space on the left framing Cormorant Garamond display typography, lacquer-coat metrics, and primary actions to the Interactive Nib Grind Studio and Collector Pen Dossier Drawer. Flows through a Signature Interactive Nib Grind & Urushi Layer Studio (select Nib Grind Extra-Fine 0.25mm / Medium-Fine 0.40mm / Architect 0.30x0.85mm / Cursive Italic 0.80x0.28mm, Urushi Finish Aka-Tamenuri Cinnabar / Kuro-Roiro Obsidian / Ao-Tamenuri Indigo, and Ink Flow Tuning Dry Crisp / Balanced / Wet Expressive while rendering a live SVG nib-tipping contact diagram and downstroke-vs-cross-stroke calligraphy sample, coat count, dry barrel weight grams, muro curing weeks, and bespoke commission quote saved into a slide-over Collector Pen Dossier Drawer persisted in localStorage), a Three-Plate Lacquer & Presentation Editions Gallery (Muro Curing Barrels, Dovetailed Paulownia Presentation Box, Quiet Architectural Writing Desk), an Ebonite Turning & Muro Curing Craft Protocol (./images/lacquer-spatulas-bench.webp and ./images/gold-nib-tines-macro.webp), and a Private Nib-Tuning & Commission Inquiry Band.

- Audience: Bespoke fountain pen ateliers, Japanese urushi lacquer workshops, nib meisters, and heirloom stationery houses.
- Goal: Celebrate multi-coat tamenuri urushi depth, warm ebonite balance, and hand-ground 18k gold nib responsiveness while converting writers and collectors into personalized nib-tuned commissions.
- Tone: Contemplative, precise, luminous, enduring — Kyoto muro curing bench meets tactile architectural writing craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 4 hand-ground nib profiles with exact vertical/horizontal mm ratios, 3 urushi lacquer recipes with coat counts and translucency tones, 3 ink-flow calibrations, 3 signature editions, and 4 atelier craft stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Lacquer pen atelier name (default: "Kuro & Urushi"). Fictional Japanese-inspired urushi fountain pen atelier name
- [ATELIER_CITY] — Workshop city (default: "Kanazawa & Kyoto"). Fictional Japanese lacquer craft cities
- [HERO_HEADLINE] — Hero headline (default: "Twelve coats of living urushi over hand-turned ebonite."). 7-10 word refined writing-craft headline
- [PEN_BASE] — Starting pen commission (default: "¥138,000"). Starting hand-turned urushi fountain pen price
- [ATELIER_EMAIL] — Commission desk email (default: "muro@kurourushi.example"). Fictional lacquer atelier email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisan-urushi-fountain-pen-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisan-urushi-fountain-pen-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisan-urushi-fountain-pen-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
