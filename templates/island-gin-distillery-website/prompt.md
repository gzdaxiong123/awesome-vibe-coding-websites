# Island Gin Distillery Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A rich, atmospheric brand flagship for [BRAND], a fictional coastal botanical gin distillery on [ISLAND]. Opens directly into a breathtaking full-bleed editorial distillery photograph (never blocked by an intrusive age-gate modal — instead displays a refined top-bar 21+ / Responsible Enjoyment badge & toggle) with oversized editorial serif typography, core spirit quick jump, and direct link into the signature Interactive Copper Still Botanical Blend Lab. Inside the Blend Lab, visitors add or drag 6 coastal botanicals (Wild Juniper, Sugar Kelp, Moorland Heather, Seville Citrus Peel, Pink Peppercorn, Coastal Angelica) into a finely drawn animated SVG copper pot still — shifting the rising vapor color, recalculating a 5-axis SVG Flavor Radar Wheel (Citrus, Salinity, Floral, Spice, Pine) in real time, naming their custom batch, and exporting/printing a bespoke apothecary bottle label card. Includes the 3 Core Expressions gallery with individual bottle photography, a Seasonal Tide-Harvest Release Calendar, 4 Crafted Cocktail Serves with toggleable garnish/ratio view, and a Tasting Room Tour Booking scheduler persisted in localStorage.

- Audience: Craft spirits distilleries, artisanal beverage founders, luxury hospitality brands, and culinary studios seeking high-craft editorial storytelling.
- Goal: Fuse atmospheric luxury editorial photography with an unforgettable interactive Botanical Blend Lab that keeps visitors exploring and booking distillery tours.
- Tone: Poetic, grounded, coastal craft, tactile sensory precision — zero alcohol clichés or generic e-commerce noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 600, italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all copy, variable defaults, 3 core expressions, 6 botanicals with 5-axis flavor vectors, 4 seasonal tide releases, 4 cocktail serves, and tour slots in src/content.ts.
  - Download all 6 generated editorial photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Distillery name (default: "Saltwick & Moor"). Fictional craft distillery name
- [ISLAND] — Coastal island location (default: "Cairnhead Isle"). Fictional coastal island or peninsula
- [HERO_HEADLINE] — Hero editorial headline (default: "Distilled between Atlantic salt and wild heather."). 6-10 word poetic headline
- [FOUNDER_STILL] — Copper still name (default: "Copper Still No. 02 — 450L Direct-Fire"). Signature copper still designation
- [CONTACT_EMAIL] — Tasting room email (default: "stillhouse@saltwickmoor.example"). Fictional hospitality contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/island-gin-distillery-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/island-gin-distillery-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/island-gin-distillery-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
