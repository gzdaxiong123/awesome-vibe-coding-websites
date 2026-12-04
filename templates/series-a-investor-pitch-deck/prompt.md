# Series A Investor Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship 12-slide 16:9 Series A fundraising deck for [BRAND], a [CATEGORY] based in [HQ_CITY], currently at [CURRENT_ARR] and raising a [RAISE_AMOUNT]. Features obsidian, warm ivory and brushed gold editorial styling, live clickable architecture layers, SVG cohort retention curves, an interactive 3-year ARR and runway projection slider slide, full keyboard/swipe controls, G thumbnail grid, N speaker notes with live timer, F fullscreen and clean 1-slide-per-page landscape PDF print.

- Audience: Series A venture partners, institutional investors and startup founders pitching high-growth software businesses.
- Goal: Deliver a memorable, data-rich interactive fundraising presentation in the browser that doubles as a print-ready PDF investor leave-behind.
- Tone: High-conviction, disciplined, founder-authentic, metric-backed and investor-ready.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all 12 slides' copy, traction figures, cohort tables, default ARR/runway driver models, team members, speaker notes and variables in a single src/content.ts file.
  - Include a dedicated @media print stylesheet using @page { size: 16in 9in landscape; margin: 0; } that hides controls/notes and prints all 12 slides cleanly one 16:9 slide per page with preserved background colors (print-color-adjust: exact).
  - Ensure every slide fits cleanly inside the 16:9 desktop frame at 1440x900 with zero internal scrollbar or clipping, and adapts cleanly to vertical readable cards on 390x844 mobile with zero horizontal overflow.

## Variables
- [BRAND] — Startup name (default: "Vektor DB"). Invented startup name
- [CATEGORY] — Product category (default: "edge-native serverless database runtime"). One-phrase startup category
- [RAISE_AMOUNT] — Target round size (default: "$14M Series A"). Fundraising ask headline
- [CURRENT_ARR] — Current traction ARR (default: "$2.9M ARR"). Headline ARR metric
- [HQ_CITY] — Headquarters city (default: "San Francisco, California"). City shown on cover and closing slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/series-a-investor-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/series-a-investor-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/series-a-investor-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
