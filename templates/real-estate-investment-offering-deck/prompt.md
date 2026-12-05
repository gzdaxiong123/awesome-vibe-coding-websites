# Real Estate Investment Offering Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An institutional-grade 12-slide 16:9 interactive web presentation (PPT) for [PROJECT], a fictional mixed-use urban architectural redevelopment offered by [SPONSOR] in [DISTRICT]. Styled like a museum architectural monograph in deep limestone charcoal (#16181A), warm travertine (#F4F1EA), burnished bronze (#B07D4F), and institutional emerald return accent (#1E6B52). Opens immediately onto Slide 01 — a dramatic full-bleed twilight architectural hero photograph paired with clean offering headline, key deal highlights (Target Net IRR 18.4%, Equity Multiple 2.15x, 42-Month Horizon — clearly marked 'Illustrative Sample Figures'), and a subtle bottom presenter HUD. Full keyboard controls (ArrowLeft/ArrowRight/Space/Home/End), touch swipe, click navigation, `G` 12-slide thumbnail overview grid, `N` speaker notes drawer with live presentation timer, `F` fullscreen toggle, and dedicated `@media print` CSS rendering exactly one clean 16:9 slide per page with HUD hidden for crisp PDF export. Features a standout interactive Slide 08 (Live IRR & Cash-on-Cash Sensitivity Calculator) where investors adjust Exit Cap Rate (4.5%–6.5%), Stabilized Occupancy (88%–98%), and Annual Rent Growth (2.0%–5.5%) sliders and watch projected Net IRR, Equity Multiple, 5-Year Cash Flow SVG bars, and Base/Upside/Downside scenarios recalculate instantaneously.

- Audience: Real estate private equity sponsors, architectural developers, family offices, and capital-raising teams replacing generic PowerPoint decks with interactive web presentations.
- Goal: Present a luxury architectural redevelopment with institutional financial credibility, breathtaking editorial photography, and a live interactive investor return sensitivity model.
- Tone: Institutional, architectural, measured, high-conviction private-placement precision (all metrics clearly labeled illustrative).

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (500, 600, italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all 12 slides' copy, variable defaults, unit mix rent roll data, capital stack numbers, timeline phases, sponsor track record, and speaker notes in src/content.ts.
  - Include a dedicated @media print stylesheet in src/index.css that renders all 12 slides cleanly at 16:9 landscape (one slide per page, break-after: page) with presenter controls hidden.
  - Download all 6 generated architectural photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Sponsor firm name (default: "Meridian Crest Partners"). Fictional real estate investment sponsor
- [PROJECT] — Property name (default: "Aldergate Quarter"). Fictional mixed-use redevelopment name
- [DISTRICT] — Urban district (default: "Harbor North Precinct"). Fictional urban neighborhood
- [OFFERING_SIZE] — Total capitalization (default: "$84.0M"). Illustrative total project capitalization
- [CONTACT_EMAIL] — Investor relations email (default: "ir@meridiancrest.example"). Fictional investor relations email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/real-estate-investment-offering-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/real-estate-investment-offering-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/real-estate-investment-offering-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
