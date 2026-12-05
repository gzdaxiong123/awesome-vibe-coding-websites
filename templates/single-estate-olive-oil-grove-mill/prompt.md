# Single-Estate Olive Oil Grove & Mill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Sunlit Mediterranean estate flagship for [BRAND], a fictional ancient hillside olive grove and cold-press granite stone mill in [ESTATE_REGION]. Opens into a golden-hour terraced hillside hero framed by ancient gnarled silver-green olive trees and dry-laid limestone walls (./images/hero-ancient-olive-grove.webp) with uncluttered sunlit-sky negative space on the left framing Fraunces display typography, 680 mg/kg polyphenol readouts, and primary actions to the Interactive Cultivar Sensory Wheel and Harvest Allocation Drawer. Flows through a Signature Interactive Harvest Cultivar & Polyphenol Tasting Wheel Explorer (switch 3 Single-Estate Cultivars — Early-October Frantoio 680 mg/kg, Late-Autumn Picual 540 mg/kg, Mountain Arbequina 390 mg/kg — toggle Harvest Window First Green Press / Mid-Autumn Reserve, and choose Vessel Format 500ml Handmade Terracotta Cruet / 750ml UV Apothecary Glass / 3-Tin Chef Allocation while watching a crisp live SVG 6-Axis Sensory Radar chart morph Peppery Finish, Green Almond, Fresh Artichoke, Cut Grass, Tomato Leaf, and Bitterness scores alongside lab free-fatty-acidity 0.14%, mill press temperature 20.5°C, pairing suggestions, and bottle allocation saved into a slide-over Harvest Box Drawer persisted in localStorage), a Three-Plate Harvest & Cold-Extraction Monograph (Emerald-Gold Unfiltered Pour, Hand-Thrown Terracotta UV Vessels, Fresh Hand-Picked Esparto Basket), a Stone Frantoio Mill & Courtyard Tasting Table section (./images/limestone-stone-mill.webp and ./images/grove-tasting-courtyard.webp) with a 4-Hour Tree-to-Press Chronicle, and a Grove Tasting Table & Allocation Inquiry Band.

- Audience: Artisanal olive oil estates, Mediterranean agricultural houses, specialty pantry producers, and culinary hospitality purveyors.
- Goal: Evoke golden limestone stillness, lab-verified early-harvest freshness, and ceramic vessel permanence while converting chefs and home cooks into seasonal harvest allocations.
- Tone: Sun-warmed, elemental, botanical-exact, unhurried — Mediterranean limestone courtyard meets laboratory freshness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 single-estate olive cultivars with 6-axis sensory radar values, 2 harvest press windows, 3 UV vessel formats, 3 estate terrace lots, and 4 tree-to-press stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Olive estate name (default: "Pietra & Ulivo"). Fictional Mediterranean olive grove and stone mill name
- [ESTATE_REGION] — Grove region (default: "Val d'Orcia & Jaén"). Fictional or regional Mediterranean olive hills
- [HERO_HEADLINE] — Hero headline (default: "Early green olives cold-pressed under four hours from tree."). 7-10 word sunlit editorial headline
- [CRUET_BASE] — Starting cruet price (default: "€48"). Starting 500ml numbered terracotta cruet price
- [ESTATE_EMAIL] — Estate inquiry email (default: "frantoio@pietraulivo.example"). Fictional olive mill email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/single-estate-olive-oil-grove-mill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/single-estate-olive-oil-grove-mill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/single-estate-olive-oil-grove-mill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
