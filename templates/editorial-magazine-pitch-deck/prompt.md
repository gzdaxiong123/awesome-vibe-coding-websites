# Editorial Magazine Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A visually expressive 12-slide creative campaign and brand-storytelling deck pitched by [STUDIO_NAME] for [CLIENT_BRAND] ('[CAMPAIGN_TITLE]', '[SEASON_ISSUE]', media & production budget '[TOTAL_BUDGET]'), styled like an independent print magazine. Features 6 cohesive studio editorial photographs across asymmetric full-bleed spreads (never repeating the same photo twice in one view), oversized serif display typography, a live Concept A vs Concept B Creative Direction toggle slide, color-and-type moodboard, media rollout timeline, interactive budget allocation breakdown and closing credits. Supports Arrow/Space/swipe nav, G overview grid, N speaker notes + timer, F fullscreen and @media print PDF.

- Audience: Brand directors, creative agencies, art directors and marketing leads pitching integrated brand campaigns and creative direction.
- Goal: Present creative work with the tactile poise of an independent print monograph while offering live interactive direction comparisons in the browser.
- Tone: Editorial, culturally sharp, art-directed, confident and restrained.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/instrument-serif (400, 400 italic), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 6 cohesive studio editorial photographs listed in Assets into public/assets/ and reference them via relative ./assets/<file> paths (zero external hotlinks at runtime).
  - Store all 12 spreads, Concept A vs Concept B creative direction datasets, media rollout calendar, budget tiers and presenter notes in src/content.ts; include a landscape 16:9 @media print stylesheet.

## Variables
- [STUDIO_NAME] — Creative studio name (default: "Atelier Marceau"). Fictional brand & art direction studio
- [CLIENT_BRAND] — Client brand name (default: "Solis Objects"). Fictional design/botanical fragrance client
- [CAMPAIGN_TITLE] — Campaign headline (default: "Light Leaves A Signature"). Editorial campaign title
- [SEASON_ISSUE] — Issue / season folio (default: "Autumn Monograph · Vol. 09"). Magazine-style running issue code
- [TOTAL_BUDGET] — Campaign budget figure (default: "$360,000"). Total integrated campaign budget
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/editorial-magazine-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/editorial-magazine-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/editorial-magazine-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
