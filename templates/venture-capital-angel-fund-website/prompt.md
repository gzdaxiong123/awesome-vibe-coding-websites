# Venture Capital Angel Fund Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
High-authority institutional editorial website for [BRAND], a fictional early-stage venture capital and angel fund ([FUND_SIZE]) investing at Pre-Seed and Seed in developer tools, climate infrastructure, and bio-computing. Opens into a sunlit architectural editorial hero anchored by a full-bleed studio photograph of the firm's reading room, an authoritative serif investment manifesto, key fund metrics, and direct paths to the Portfolio Directory and Pitch Submission. Flows through a Three-Pillar Investment Thesis ledger (Developer Infrastructure, Industrial Climate, Bio-Computing), an Interactive Filterable Portfolio Directory (filter 9 original fictional companies by Sector, Stage — Pre-Seed / Seed / Series A — and Status — Active / Acquired; click any company to inspect a clean slide-over Investment Memo modal with lead partner, initial check thesis, and milestones), a Partner & Investment Team studio spread with cohesive portrait photography, a Founder Essay Library with clean modal reading view and reading-time badges, a Curated Open Portfolio Roles ticker, and a Structured Pitch-Deck Submission form (founder name, email, company, sector, target round, deck URL, 2-sentence insight — persisted in localStorage with instant confirmation receipt).

- Audience: Early-stage VC firms, solo GPs, angel syndicates, deep-tech seed funds, and institutional family offices.
- Goal: Project long-term conviction, technical depth, and calm literary authority that earns technical founders' trust without flashy hype.
- Tone: Composed, intellectually rigorous, founder-first — literary monograph meets institutional permanence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/instrument-serif (400), @fontsource/dm-sans (400, 500, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all fund variables, 3 investment pillars, 9 portfolio companies with memo details, 3 partner profiles, 4 founder essays with full readable body text, 5 open portfolio roles, and pitch intake options in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Venture fund name (default: "Alder & Meridian"). Fictional early-stage VC firm name
- [FUND_SIZE] — Fund vehicle summary (default: "Fund IV · $140M Seed"). Fictional fund number and vehicle size
- [HERO_HEADLINE] — Investment thesis headline (default: "First capital for technical founders building durable infrastructure."). 6-10 word serif editorial headline
- [CITIES] — Office cities (default: "San Francisco · Boston · London"). Fictional fund office locations
- [PITCH_EMAIL] — Founder pitch email (default: "notes@aldermeridian.example"). Fictional pitch inbox email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/venture-capital-angel-fund-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/venture-capital-angel-fund-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/venture-capital-angel-fund-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
