# Executive Finance ATS Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Dual-mode online executive resume and board brief for [FULL_NAME], a fictional [ROLE_TITLE] based in [LOCATION]. Built strictly to dual-mode resume standards: centralizes every personal field, career milestone, board seat, transaction entry, and certification in one clean `src/content.ts` file so executives can swap their background in two minutes. Web view projects institutional Swiss-grid authority with a sticky header containing a prominent 'Print / Save ATS PDF' button, live 'Web View / ATS Print Preview' toggle, quantified career impact scoreboard ($420M+ M&A executed, +640 bps EBITDA expansion, $185M debt/equity raised, 3 global ERP migrations), filterable & collapsible Deal & Transformation Ledger (M&A, Capital Markets, FP&A Transformation), Board & Advisory roles, Executive Competencies matrix, and a clean Recruiter Contact & Reference Request modal. Clicking Print / Save ATS PDF invokes a strict single-column `@media print` A4/US Letter stylesheet (high-contrast black ink on white, zero broken page splits, zero nav chrome, machine-parseable section order).

- Audience: VP of Finance, CFO candidates, Corporate Development leaders, Private Equity operating partners, and executive search candidates.
- Goal: Impress board directors and executive recruiters online while guaranteeing 100% clean ATS parsing when exported to PDF.
- Tone: Composed, numerical, authoritative — institutional Swiss financial precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/instrument-serif (400), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all candidate data, KPI metrics, experience roles, 6 transaction deal records, board roles, education, and CPA/CFA credentials in src/content.ts.
  - Include a dedicated @media print stylesheet that hides all interactive chrome and formats the resume as a crisp 1-2 page single-column ATS A4/US Letter document.

## Variables
- [FULL_NAME] — Executive full name (default: "Catherine Halstead"). Fictional finance executive full name
- [ROLE_TITLE] — Executive title (default: "VP of Finance & Corporate Strategy"). Primary leadership role title
- [LOCATION] — City & mobility (default: "New York, NY · Open to Global Board Roles"). Location and availability note
- [EMAIL] — Contact email (default: "c.halstead@execbrief.example"). Fictional executive email
- [CREDENTIALS] — Designations (default: "CFA · CPA · MBA"). Professional finance designations
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/executive-finance-ats-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Cotton Archival Paper `#FAF9F6` — Primary web background
- Obsidian Slate Ink `#12161D` — Primary headings, numerals & crisp ATS print ink
- Sovereign Navy `#18345E` — Primary Print/PDF button, active category filter & institutional accents
- Muted Bronze Rule `#8C6D46` — Section index tags & hairline dividers
- Stone Surface `#F0EEE8` — Executive metric strip & collapsible deal ledger rows
- Cool Hairline `#DCD9D0` — Strict 1px Swiss grid rules

### Typography
- Candidate masthead & key financial headline numerals: Instrument Serif (OFL), weights 400
- Career history, bullets, deal narratives & ATS print body: Inter (OFL), weights 400/500/600/700
- Financial metrics ($M, bps, CAGR), tenures & deal tags: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Crisp 1080px Swiss-grid editorial column on web (switching to clean single-column 820px ATS Print Preview when toggled, and strict A4/Letter single-column on @media print).
- Radius: Sharp 4px-6px architectural corners with 1px hairline borders; zero bubbly badges.
- Motion: Smooth collapsible deal detail accordions and instant Web / ATS Preview mode transition; honors prefers-reduced-motion.
- Imagery: Zero photographs or headshots (standard US/international executive ATS compliance) — visual authority comes from crisp Swiss typography, structural hairline rules, and a subtle geometric inline SVG EBITDA margin-bridge mini-chart in the Web Impact section (hidden in strict ATS print).

## Pages & Sections
### [FULL_NAME] — [ROLE_TITLE] (`index.html`)
1. **Sticky Executive Action Bar (Hidden in Print)** — Left: monogram badge + [FULL_NAME] & [CREDENTIALS]. Center: quick jump links (#impact Impact, #experience Experience, #deals Transactions, #board Board & Credentials). Right: segmented 'Web Brief / ATS Preview' toggle, 'Contact' button opening Recruiter Inquiry modal, and prominent Sovereign Navy 'Print / Save PDF' button invoking window.print().
   Layout: Sticky 60px bar aligned to 1080px grid with clean mobile layout; completely hidden via print:hidden.
   Motion: Crisp toggle highlight.
2. **Swiss Masthead & Quantified Executive Impact Scoreboard** — Top masthead: [FULL_NAME] in oversized Instrument Serif, [ROLE_TITLE], [CREDENTIALS], [LOCATION], and tap-to-copy [EMAIL] pill. Below: 3-sentence Executive Profile summary followed by a 4-column hairline-ruled Impact Scoreboard ('$420M+ M&A Executed', '+640 bps EBITDA Expansion', '$185M Capital Raised', '42-Person Global Finance Org') and compact inline SVG margin-expansion trend bar.
   Layout: 1080px clean 12-column Swiss header with zero clutter; collapses neatly into classic ATS masthead in print.
   Motion: Copy-email confirmation pill.
3. **Executive Career Experience Ledger** — Three progressive senior finance leadership tenures at original fictional companies (Meridian Industrial Automation, Northbridge Health Systems, Kellerman Advisory Partners) showing Role, Organization, Scope Tag (e.g. '$310M ARR · 4 Continents'), and 4–5 tight quantified P&L / operational achievements per role. Includes an 'Expand All / Concise Summary' control for busy recruiters.
   Layout: 12-column Swiss timeline (3-col left scope rail + 9-col quantified impact bullets; linearizes cleanly into single-column in ATS preview & @media print).
   Motion: Smooth detail expand/collapse.
4. **Interactive Collapsible Deal & Transformation Ledger** — Filterable portfolio of 6 major strategic transactions & financial transformations (Filter pills: All, M&A & Integration, Capital & Treasury, IPO & ERP Readiness). Clicking any row expands Deal Value, Structure, Role Played, and Post-Close Synergies Achieved. In @media print, renders cleanly as a concise 'Selected Transactions' bullet summary.
   Layout: 1080px structured hairline table with expandable detail rows.
   Motion: Crisp accordion slide.
5. **Board & Advisory Seats, Education, Credentials & Recruiter Contact Modal** — Two-column closing ledger: Left lists 2 Audit Committee / Advisory Board appointments and Executive Competencies (Capital Allocation, M&A Diligence, Debt Covenants, SOX/IFRS, NetSuite/SAP); Right lists MBA & B.S. Economics education plus [CREDENTIALS] active standing. Clicking 'Contact' opens a refined Recruiter & Board Inquiry modal (Name, Firm, Mandate Type, Message — saved cleanly in localStorage with receipt). Minimal footer with [FULL_NAME] & [EMAIL] (no calendar years or watermarks).
   Layout: 12-column split on web; single-column ATS flow on print.
   Motion: Clean modal fade.

## Assets
- icon: lucide-react (ISC) for printer, mail, copy, check, chevron-down, briefcase, file-text, and building icons.
- font: Self-hosted via @fontsource/instrument-serif, @fontsource/inter, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not reference real public executives, real Wall Street banks, or real public corporations.
- Do not include a headshot photo or heavy colored full-bleed dark boxes that waste printer toner in @media print.
- Do not let @media print clip sections across pages or show buttons/navbars — use break-inside: avoid cleanly.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere in the page or PDF.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.
- Do not load external CDN fonts or backend APIs; no source maps in dist/.
- Do not display copyright years on the footer (use tenure durations like '4 yrs' or 'Current' if avoiding fixed calendar years, or restrained non-dated headers).

---
— Prompt by VibeFather · https://vibefather.ai/t/executive-finance-ats-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
