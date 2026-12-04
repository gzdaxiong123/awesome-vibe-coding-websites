# Software AI Engineer Dual Mode Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dual-mode interactive online resume and ATS-compliant printable CV for [BRAND], a [ROLE_TITLE] in [LOCATION] with [YEARS_EXP] of experience (contact: [EMAIL]). Web mode delivers a sharp dark/light developer layout with filterable skill matrix, interactive 52-week SVG contribution heatmap, expandable project architecture cards, open-source highlights, publications and a live contact drawer; clicking 'Print / Save PDF' outputs a spotless monochrome ATS-ready A4/Letter resume via @media print.

- Audience: Engineering managers, technical recruiters and founders evaluating software and AI engineering candidates.
- Goal: Stand out online with verifiable technical depth while providing a clean one-click ATS-friendly PDF resume for formal hiring pipelines.
- Tone: Clear, quantified, engineering-rigorous, scannable and humble.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/space-grotesk (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Configure Tailwind darkMode: 'class' defaulting to crisp slate dark mode (#0B111A) with a working Light/Dark toggle saved in localStorage.
  - Keep 100% of candidate info (bio, links, skills, experience bullets, projects, open source, publications, education) in a single src/content.ts module driven by the template variables.
  - Write a dedicated @media print stylesheet in src/index.css using @page { size: A4; margin: 12mm 14mm; } that hides all interactive web chrome (nav, theme toggle, heatmap tooltips, expand buttons, contact modal), forces pure black ink (#111111) on pure white (#FFFFFF), reveals a crisp compact single-column ATS print layout (or expands all experience/project details cleanly) with break-inside: avoid on individual roles so the exported PDF is recruiter-ready.

## Variables
- [BRAND] — Candidate full name (default: "Marcus Chen"). Invented candidate full name
- [ROLE_TITLE] — Headline role (default: "Senior Full-Stack & AI Systems Engineer"). Target engineering role title
- [LOCATION] — City and work preference (default: "Seattle, WA · Open to Remote"). Location line in header and print CV
- [EMAIL] — Contact email (default: "marcus.chen@example.dev"). Fictional placeholder email
- [YEARS_EXP] — Experience summary (default: "9+ years"). Years of industry experience
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/software-ai-engineer-dual-mode-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Slate Obsidian `#0B111A` — Dark mode page background
- Surface Slate `#121B28` — Dark mode cards and sticky header
- Paper Light `#FAFBFC` — Light mode canvas (pure #FFFFFF in print mode)
- Electric Cyan `#06B6D4` — Primary technical accent for active filters, heatmap high-activity cells and architecture links
- Indigo Signal `#6366F1` — Secondary accent for AI systems tags and impact badges
- Emerald Live `#10B981` — Availability status dot and latency/uptime metric badges
- Ink Text `#E2E8F0` — Dark mode body copy (#0F172A in light mode, #111111 in print mode)

### Typography
- Name and section headers: Space Grotesk (OFL), weights 600/700
- Experience bullets and descriptions: Inter (OFL), weights 400/500/600
- Metrics, dates, tags and code labels: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Crisp max-w-[1040px] centered editorial resume container with 24px horizontal padding, clear 40px section rhythm and scannable 2-column desktop bento/timeline layout that collapses cleanly into 1 column on mobile and clean A4 print.
- Radius: Sharp engineering feel: 12px on cards, 8px on interactive filter buttons and Print PDF CTA, 4px on heatmap cells and skill chips.
- Motion: Subtle 180ms filter fade on skill matrix and smooth accordion expansion on project architecture breakdowns.
- Motion: Honor prefers-reduced-motion everywhere.
- Imagery: Clean geometric monogram emblem, custom SVG 52-week contribution heatmap with hover day readout, and crisp code-drawn mini system architecture diagrams inside expandable project cards.

## Pages & Sections
### [BRAND] — [ROLE_TITLE] (`index.html`)
1. **Sticky Utility Header with Prominent Print / Save PDF Action** — Compact sticky top bar (hidden in @media print) displaying [BRAND] mono emblem + availability dot ('Available for Staff / Senior AI Roles'), quick anchor links (Experience, Architecture, Skills, Open Source, Education), Dark/Light theme toggle, 'ATS Print Preview' toggle (lets visitors preview the clean A4 paper sheet right in the browser!), and prominent cyan/slate primary button 'Print / Save PDF' calling window.print().
   Layout: Sticky top-0 z-40 h-14 backdrop-blur border-b; on mobile keeps name, theme toggle and 'PDF' button cleanly on one row with zero overflow.
   Motion: Clean hover states.
2. **Hero Profile & Impact Summary Bar** — Left column: crisp geometric monogram avatar + bold candidate name '[BRAND]', subtitle '[ROLE_TITLE]', location '[LOCATION]', 2-sentence engineering summary highlighting [YEARS_EXP] building low-latency inference pipelines, TypeScript web platforms and distributed storage, plus interactive copyable email button ('[EMAIL] · Copy'), GitHub/LinkedIn placeholder links and 'Contact Me' quick drawer trigger. Right column: a crisp 2x2 Impact Telemetry Card ('99.98%' inference SLA, '-64%' P99 RAG latency, '14M+' daily API requests, '3.2k' GitHub stars) so recruiters see concrete engineering proof above the fold on 1440x900.
   Layout: 12-column grid (7/5 on lg, stacked on mobile) with crisp hairline card borders.
   Motion: Copy email toast feedback.
3. **Interactive Filterable Tech-Stack Matrix & 52-Week Contribution Heatmap** — Two-panel technical signal row: Left panel is a Filterable Skill Matrix with category pills ('All', 'AI & LLM Systems', 'Backend & Data', 'Frontend & UI', 'Infra & Cloud') displaying categorized technologies with honest proficiency bars/levels (Production Core / Daily Driver / Familiar) and years used. Right panel renders an interactive 52-week code-drawn SVG Contribution Heatmap (deterministic realistic commit pattern across 52 weeks x 7 days) where hovering or tapping any square displays the exact date and commit count in a clean mono readout, plus total annual contributions ('1,842 commits · 41-day longest streak').
   Layout: 12-column grid (6/6 on lg, stacked on mobile) with clean overflow handling on the SVG heatmap so 390px mobile never overflows.
   Motion: Instant skill filter transition and cell hover focus.
4. **Work Experience Timeline (Quantified Impact)** — Chronological timeline of 3 realistic fictional engineering roles ('Staff AI Systems Engineer — Northbeam Cloud, 2024–Present', 'Senior Full-Stack Engineer — Redline Analytics, 2021–2024', 'Software Engineer — Quarry Data Labs, 2018–2021'). Each role shows company, tenure in mono, stack chips, 3–4 tightly quantified impact bullets (bolding concrete metrics like '$420K/yr GPU cost saved', '38ms P95 token TTFT', '0-downtime Postgres migration') and an optional 'Highlight Architecture' tag.
   Layout: Clean left-ruled timeline stack with crisp date alignment.
   Motion: Subtle hover border accent.
5. **Expandable System Architecture Project Breakdowns** — Three featured engineering projects ('Distributed Hybrid Retrieval Engine', 'Real-Time Agent Eval Harness', 'Zero-Copy Browser Telemetry Viewer'). Each card shows summary metrics (latency, throughput, stack) and expands smoothly on click (with Project 1 expanded by default!) to reveal a crisp custom SVG architecture flow diagram (Client -> Edge Cache -> Vector/BM25 Router -> Reranker) alongside key architectural trade-offs and lessons learned.
   Layout: Full-width stacked or 1-col expandable engineering case cards.
   Motion: Smooth expand/collapse chevron and content reveal.
6. **Open-Source Highlights, Publications, Education & Contact Drawer** — Two-column bottom section: Left lists 3 invented open-source libraries with star counts, language dots and 1-line utility descriptions; Right lists 2 technical blog/conference talks ('Sub-50ms Hybrid Search on Commodity NVMe', 'Deterministic Streaming UI State Machines') and Education ('B.S. Computer Science — Pacific Institute of Technology'). Footer includes optional [CREDIT] link. Clicking 'Contact Me' opens a sleek modal drawer with one-click email copy and a local message composer (shows instant confirmation without backend).
   Layout: 6/6 desktop split collapsing cleanly on mobile; all sections formatted automatically into a crisp ATS monochrome layout under @media print.
   Motion: Modal fade.

## Assets
- icon: Lucide React icons (lucide-react, ISC license) for Print PDF, theme switch, copy, expand arrows, terminal and links.
- font: Self-hosted via @fontsource/space-grotesk, @fontsource/inter and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not use any real person's name, photo or real employer trademarks; do not mention VibeFather (except optional [CREDIT] link).
- Do not omit the prominent Print / Save PDF button or the dedicated @media print A4/Letter monochrome ATS stylesheet.
- Do not let the 52-week contribution heatmap cause horizontal page overflow on 390x844 mobile (wrap in overflow-x-auto or responsive SVG viewBox).
- Do not load CDN fonts or emit source maps; use base: './' and sourcemap: false in vite.config.ts.

---
— Prompt by VibeFather · https://vibefather.ai/t/software-ai-engineer-dual-mode-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
