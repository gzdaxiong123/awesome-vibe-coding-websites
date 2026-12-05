# Artisan Sake Brewery Tasting House

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Serene editorial flagship for [BRAND], a fictional mountain sake brewery and hinoki tasting house in [BREWERY_REGION]. Opens into a quiet low-key full-bleed hero anchored by a ceramic tokkuri carafe and twin porcelain ochoko cups on wet black basalt (./images/hero-sake-basalt.webp) with calm left charred-cedar negative space for Fraunces display typography, alpine water mineral stats, and direct actions to the Seimaibuai Explorer and Hinoki Counter Tasting Flight reservation. Flows through a Signature Interactive Rice-Polishing (Seimaibuai) & Temperature Pairing Explorer (select across 5 polishing grades — 70% Kioke Junmai, 60% Mountain Tokubetsu, 50% Snowmelt Ginjo, 35% Heritage Daiginjo, 23% Reserve Shizuku — and toggle Chilled 8°C / Cellar 15°C / Warm Nurukan 42°C while watching a live SVG 5-axis Flavor & Aroma Curve morph across Floral Ginjo Aroma, Grain Umami, Crisp Mineral Acidity, Silky Dryness, and Lingering Finish alongside an SVG Rice Kernel Polishing Cross-Section diagram and pairing dish notes), a Seasonal Bottlings Cellar (4 small-batch releases with SMV dryness, acidity, alcohol %, and 'Add to Flight Selection' feeding the slide-over Tasting Reservation Drawer persisted in localStorage), a Three-Chapter Kura Craft Essay (Cedar Kioke Fermentation Vats, Steamed Heirloom Rice, Alpine Spring Water Intake), and a Private Hinoki Tasting Room Visit band.

- Audience: Craft sake breweries, artisanal beverage tasting rooms, heritage Japanese culinary ateliers, and hospitality brand flagships.
- Goal: Evoke mountain winter stillness, brewing discipline, and tactile ceramic craft while turning discerning visitors into tasting-room bookings.
- Tone: Quiet, winter-crisp, contemplative, artisanal — architectural monograph meets snow-quiet kura.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all brand variables, 5 seimaibuai polishing datasets, 3 serving temperature modifiers, 4 seasonal bottlings, and 3 kura craft chapters in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Sake brewery name (default: "Kura Yukimi"). Fictional mountain sake brewery & tasting house name
- [BREWERY_REGION] — Mountain region (default: "Shinshu Alpine Valley"). Fictional mountain brewing region
- [HERO_HEADLINE] — Hero headline (default: "Winter snowmelt fermented slowly inside century-old cedar."). 6-10 word poetic craft display headline
- [FLIGHT_PRICE] — Tasting flight price (default: "¥4,800"). Hinoki counter tasting flight per guest
- [KURA_EMAIL] — Tasting room email (default: "tasting@kurayukimi.example"). Fictional brewery reservation email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisan-sake-brewery-tasting-house in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisan-sake-brewery-tasting-house?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisan-sake-brewery-tasting-house · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
