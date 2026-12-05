# Smart Wearable Ring Brand Store

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A precision-crafted direct-to-consumer flagship storefront for [BRAND], a fictional Grade-5 titanium biometric wellness ring ([MODEL_NAME]). Opens into a dramatic full-bleed dark-studio macro hero anchored by custom ring photography, live finish preview pills, and instant preorder access. Flows through an Interactive Hardware Configurator (switch across 3 physical titanium finishes — Brushed Titanium, Stealth Obsidian, Champagne Gold — each swapping its dedicated studio photograph, select ring sizes 6–13 or 'Send Free Sizing Kit First', choose optional Titanium Care plan, and add directly to a slide-over Preorder Bag persisted in localStorage), a Signature Optical Sensor & Telemetry Explorer (interactive cross-section SVG ring diagram highlighting infrared PPG, NTC skin-temperature, and 3-axis accelerometer nodes paired with a toggleable Sleep / Readiness / Recovery biometric timeline simulator), a Ceramic Dock & 7-Day Battery Endurance chapter, a transparent Hardware Comparison Matrix, and verified owner reflections.

- Audience: Consumer hardware startups, wearable wellness brands, industrial design studios, and luxury DTC electronics launches.
- Goal: Fuse museum-grade macro product photography with tactile hardware configuration and clear wellness telemetry storytelling to drive high-intent preorders.
- Tone: Architectural precision, quiet luxury, tactile engineering confidence — zero medical cure claims, zero noisy discount banners.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all copy, variable defaults, 3 ring finishes with pricing/image mappings, sizing kit guide, sensor node specs, 3 biometric day profiles (Sleep, Readiness, Recovery), battery comparison rows, and reviews in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Hardware brand name (default: "Karoa"). Fictional wearable hardware brand
- [MODEL_NAME] — Ring generation name (default: "Karoa Ring 4"). Flagship smart ring model name
- [HERO_HEADLINE] — Hero headline (default: "Precision recovery, machined in 2.6 grams of titanium."). 6-10 word flagship hardware headline
- [STARTING_PRICE] — Starting retail price (default: "$349"). Base finish price string
- [SUPPORT_EMAIL] — Concierge email (default: "concierge@karoa.example"). Fictional hardware support email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/smart-wearable-ring-brand-store in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/smart-wearable-ring-brand-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/smart-wearable-ring-brand-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
