# Creative Director Interactive Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Swiss editorial dual-mode online resume and curriculum vitae for [PERSON_NAME], [ROLE_TITLE] based in [LOCATION] ([YEARS_EXP], currently leading brand at [CURRENT_STUDIO]). Web mode pairs a bold editorial masthead with a bespoke SVG editorial portrait & featured campaign visual specimen, an interactive career timeline whose roles open a rich slide-over Campaign Impact Drawer (with code-drawn visual identity specimens, typography/color plates and business lift metrics), an International Awards Index, a grouped Craft & Leadership Matrix, and a quick-contact inquiry modal. Includes a working 'ATS Print Preview' toggle and a razor-sharp monochrome 1–2 page A4 @media print stylesheet.

- Audience: Executive search partners, CMOs, agency founders and design leadership teams evaluating Creative Directors and Brand Leads.
- Goal: Fuse unmistakable Swiss monograph art direction on screen with a clean, recruiter-proof A4 ATS resume PDF from one unified data source.
- Tone: Cultured, decisive, Swiss print-grid discipline, zero ornament fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/instrument-serif (400, 400 italic), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all biography, leadership KPIs, 4 career timeline chapters (each linked to an expandable slide-over Campaign Impact Dossier with custom SVG visual specimens), 6 curated awards, 3 leadership craft domains and contact links in src/content.ts.
  - Build a dedicated clean monochrome A4 ATS Resume view toggleable live via 'ATS Print Preview' and styled seamlessly for @media print.

## Variables
- [PERSON_NAME] — Creative Director full name (default: "Camille Laurent"). Fictional Creative Director name
- [ROLE_TITLE] — Executive title (default: "Executive Creative Director · Brand Systems"). Role and creative specialty
- [LOCATION] — Base cities (default: "New York & Copenhagen · Open to Advisory"). Location string
- [YEARS_EXP] — Experience summary (default: "12+ Years · 24 Flagship Rebrands"). Concise career span metric
- [CURRENT_STUDIO] — Current fictional company/studio (default: "Maison Verre"). Fictional design-led brand or studio
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/creative-director-interactive-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/creative-director-interactive-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/creative-director-interactive-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
