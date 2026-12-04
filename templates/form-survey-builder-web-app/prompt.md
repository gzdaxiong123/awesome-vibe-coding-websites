# Form Survey Builder Web App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A bright modern interactive form and survey builder web app called [BRAND] for [WORKSPACE_TEAM], pre-loaded with 3 switchable forms led by '[DEFAULT_FORM]' (plus Event RSVP and Job Application). Includes a 3-pane Builder view supporting 12 field types (short text, long text, multiple choice, rating scale, NPS 0-10, yes/no, dropdown, email, date, number, website, file chip), reordering, conditional logic rules and theme accent customizer; a live one-question-at-a-time Conversational Preview player with keyboard shortcuts that actually records new submissions; and a Responses Dashboard with SVG summary charts (NPS gauge & rating distribution bars), searchable table and real CSV file download—all persisted in localStorage.

- Audience: SaaS product managers, UX researchers, growth marketers and indie founders building surveys, onboarding quizzes and intake flows.
- Goal: Provide a complete, tactile, bright-theme Typeform-caliber form builder, live player and analytics studio ready to run offline or wire to any backend.
- Tone: Bright modern studio craft, approachable clarity, energetic indigo/tangerine accents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/plus-jakarta-sans (600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store 3 complete pre-seeded forms (each with 6-8 varied fields, working conditional logic rules and 12 realistic seeded responses) in src/content.ts; persist form edits, new fields, theme swaps and newly submitted preview responses in localStorage with working RFC-4180 CSV download.

## Variables
- [BRAND] — Form studio name (default: "Formloom"). Invented SaaS form builder name
- [DEFAULT_FORM] — Default loaded form title (default: "Q3 Product Experience & NPS Survey"). Primary pre-seeded form title
- [WORKSPACE_TEAM] — Workspace label (default: "Product Growth · Studio"). Compact header workspace subtitle
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/form-survey-builder-web-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/form-survey-builder-web-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/form-survey-builder-web-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
