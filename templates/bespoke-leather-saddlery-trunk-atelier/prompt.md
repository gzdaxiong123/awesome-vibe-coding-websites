# Bespoke Leather Saddlery Trunk Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Heirloom direct-to-consumer saddlery flagship for [BRAND], a fictional European vegetable-tanned bridle leather and travel trunk atelier in [ATELIER_CITY]. Opens into a rich chiaroscuro hero anchored by a macro studio photograph of a hand-stitched cognac bridle-leather trunk corner with solid cast-brass clasp (./images/hero-bridle-trunk.webp) and calm left espresso shadow for Fraunces display typography, stitch-per-inch craft metrics, and paths to the Patina Aging Timeline and Bespoke Trunk Commission Builder. Flows through a Signature Interactive Vegetable-Tan Patina Aging Timeline Slider (scrub continuously from Year 0 Fresh Cut → Year 1 Sunlit Honey → Year 5 Travel Amber → Year 10 Burnished Chestnut across 3 hides — Natural Vachetta, Cognac Bridle, Deep Havana — watching live tactile swatch gradient, surface sheen luster, crease patina notes, and recommended tallow/beeswax care rhythm update dynamically beside the rolled leather hides plate ./images/rolled-leather-hides.webp), a Curated Saddlery & Trunk Catalogue with interactive Hide Shade selector, Hardware finish toggle (Unlacquered Cast Brass / Brushed Palladium), and live 3-initial Blind-Deboss Stamp Preview feeding a slide-over Atelier Commission Bag persisted in localStorage, a Three-Chapter Bench Craft Essay (Twin-Needle Linen Saddle Stitch, Forged Pricking Irons & Awls, Oak-Bark Pit Tanning), and a Private Limestone Salon Appointment band.

- Audience: Bespoke leathercraft ateliers, artisanal saddlery makers, luxury travel trunk workshops, and heirloom tactile DTC brands.
- Goal: Convey generational durability, vegetable-tanned patina romance, and meticulous hand-stitching while converting collectors into custom trunk and leather-goods commissions.
- Tone: Heirloom, tactile, restrained, deeply crafted — heritage European saddlery bench meets architectural salon.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 leather hides with 10-year patina color stops, 5 bespoke leather pieces, hardware finishes, and lifetime restitching specifications in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Saddlery atelier name (default: "Maison Varenne"). Fictional European bespoke leather saddlery & trunk house name
- [ATELIER_CITY] — Atelier city (default: "Lyon & Florence"). Fictional European saddlery city
- [HERO_HEADLINE] — Hero headline (default: "Oak-bark bridle leather saddle-stitched strictly by two needles."). 6-10 word heirloom craft headline
- [TRUNK_PRICE] — Flagship weekend trunk price (default: "€3,850"). Bespoke weekend travel trunk starting price
- [SALON_EMAIL] — Bespoke salon email (default: "salon@maisonvarenne.example"). Fictional bespoke inquiry email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-leather-saddlery-trunk-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-leather-saddlery-trunk-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-leather-saddlery-trunk-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
