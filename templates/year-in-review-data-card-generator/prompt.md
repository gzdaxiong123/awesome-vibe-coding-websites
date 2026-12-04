# Year In Review Data Card Generator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive annual milestone & year-in-review visual card generator called [STUDIO_BRAND], pre-loaded with [PERSON_NAME] ([PERSON_HANDLE])'s '[RECAP_TITLE]' featuring headline focus stat '[HEADLINE_METRIC]'. Includes a live left-side editor panel (3 one-click presets: Developer Year, Founder Year, Creator Year; 4 distinctive art themes defaulting to warm Risograph Poster; live stat, skills, tools & highlight-win inputs), a centered dual-mode preview stage toggling between a 3:4 Shareable Summary Poster and an interactive clickable 5-Card Story Deck Player, and working zero-taint 2x high-DPI PNG poster download rendered natively on HTML5 Canvas—persisted in localStorage.

- Audience: Developers, indie founders, creators, designers and product teams making shareable Wrapped-style milestone posters and story recaps.
- Goal: Give anyone an instant, fun, zero-login browser studio to design and export crisp editorial-grade annual recap cards.
- Tone: Playful yet art-directed, crisp graphic print energy, tactile controls.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/syne (700, 800), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Build a clean dedicated native HTML5 Canvas renderer (src/exportPoster.ts) drawing the selected theme background, geometric dot/riso texture, typography, 12-month bar sparkline, radial focus gauge, skill chips and highlight win directly to a 1080x1440 (2x 3:4) PNG Blob download—zero external assets so canvas.toBlob never taints.
  - Centralize the 3 fun presets (Developer Year, Founder Year, Creator Year), 4 visual themes and 5 story-slide definitions in src/content.ts; persist active edits in localStorage.

## Variables
- [STUDIO_BRAND] — Generator tool name (default: "FolioWrap"). Invented visual recap generator name
- [PERSON_NAME] — Default creator name (default: "Liam Nakamura"). Fictional developer/creator name
- [PERSON_HANDLE] — Social handle (default: "@liam.codes"). Short handle displayed on poster footer
- [RECAP_TITLE] — Poster edition title (default: "Developer Year · Edition"). Main poster header label
- [HEADLINE_METRIC] — Hero focus hours metric (default: "2,140 hrs"). Headline focus metric
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/year-in-review-data-card-generator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/year-in-review-data-card-generator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/year-in-review-data-card-generator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
