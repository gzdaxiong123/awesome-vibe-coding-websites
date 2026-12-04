# Product Manager Case Study Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dual-mode interactive resume and product case-study showcase for [PERSON_NAME], [ROLE_TITLE] based in [LOCATION] (currently at [CURRENT_COMPANY], headline impact '[PRIMARY_KPI]'). Web view pairs a bespoke editorial SVG portrait and asymmetric executive impact KPI bar with a career timeline featuring 3 clickable Product Case Study cards (each showing a code-drawn miniature UX wireframe preview and opening a full modal with Problem, Hypothesis, interactive Before/After wireframe comparison slider and verified metric lift), product philosophy principles, stakeholder endorsements and a recruiter contact drawer. Includes a working 'ATS Print Preview' toggle and crisp monochrome A4 @media print output.

- Audience: Hiring managers, VP/CPO product leaders and executive recruiters evaluating Senior, Staff and Principal Product Managers.
- Goal: Help product managers stand out immediately with interactive outcome proof while guaranteeing a clean, scannable A4 ATS resume PDF from the exact same codebase.
- Tone: Decisive, outcome-oriented, calm executive clarity, zero buzzword fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/plus-jakarta-sans (600, 700, 800), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all persona details, KPIs, 4 career timeline roles, 3 deep-dive product case studies (with structured Problem, Hypothesis, Before/After wireframe specs, Trade-offs and Metric Lift), 4 product principles and 3 stakeholder endorsements in src/content.ts.
  - Implement a dedicated monochrome A4 ATS resume component rendered both when toggling 'ATS Print Preview' on screen and cleanly via @media print.

## Variables
- [PERSON_NAME] — Candidate full name (default: "Hannah Lin-Patel"). Fictional Staff Product Manager name
- [ROLE_TITLE] — Target PM title (default: "Staff Product Manager · Activation & Monetization"). Role and domain focus
- [LOCATION] — City and work preference (default: "San Francisco, CA · Hybrid or Remote"). Location string
- [PRIMARY_KPI] — Headline career outcome (default: "+$42M Incremental ARR"). Lead measurable product metric
- [CURRENT_COMPANY] — Current fictional company (default: "Clearledger"). Fictional B2B SaaS employer
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/product-manager-case-study-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/product-manager-case-study-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/product-manager-case-study-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
