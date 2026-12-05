# Mechanical Watchmaker Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Museum-grade flagship for [BRAND], a fictional independent Swiss mechanical watchmaking atelier in [VALLEY_CITY] presenting [REFERENCE_NAME]. Opens into an unforgettable dramatic macro hero showcasing an unbranded hand-finished openworked timepiece on dark slate, refined serif typography, caliber spec bar (`Cal. V-04 Manual · 96h Twin Barrel · 28 Pieces / Year`), and instant access to the Caliber Explorer and Collector Allocation modal. Flows through a Signature Interactive SVG Caliber & Complication Explorer (custom vector movement diagram with 4 clickable mechanical hotspots — Free-Sprung Balance Wheel, Twin Mainspring Barrels, Anglage German-Silver Bridge, Silicon Escape Wheel — paired with a Play/Pause 21,600 vph escapement tick visual and millimeter finishing specs), an Interactive Reference Dial & Strap Configurator (switch across 3 dial finishes — Obsidian Sector, Frosted Salmon-Gold, Silvered Enamel — and 3 saddle-stitched leather straps, updating live specification card, estimated allocation tranche, and pre-filling the Private Allocation Inquiry modal persisted in localStorage), a Craftsmanship & Finishing Macro Gallery (6 cohesive studio photographs), and Horological Monographs.

- Audience: Independent watchmakers, haute horlogerie ateliers, luxury mechanical timepiece launches, and precision micro-engineering studios.
- Goal: Convey century-grade mechanical devotion, hand-beveled anglage craft, and rare collector prestige without loud luxury clichés.
- Tone: Reverent, micro-mechanical precision, quiet Geneva-atelier authority.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all atelier variables, 4 caliber mechanical hotspots, 3 dial & 3 strap configurator options, 4 finishing techniques, 3 horological essays, and allocation inquiry options in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Watchmaker atelier name (default: "Vaucher & Fils"). Fictional independent watchmaking house
- [REFERENCE_NAME] — Flagship watch reference (default: "Ref. 04 Chronomètre"). Fictional watch reference designation
- [HERO_HEADLINE] — Hero headline (default: "Two hundred eighty hand-beveled parts, regulated to silence."). 6-10 word poetic horology headline
- [VALLEY_CITY] — Atelier valley / city (default: "Val-de-Travers · Switzerland"). Fictional Swiss watchmaking town
- [ATELIER_EMAIL] — Collector desk email (default: "atelier@vaucherfils.example"). Fictional collector allocation email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mechanical-watchmaker-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mechanical-watchmaker-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-watchmaker-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
