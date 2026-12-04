# Management Consulting Strategy Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide executive management consulting strategy presentation prepared by [BRAND] for [CLIENT_NAME] detailing the [ENGAGEMENT_TITLE] across [INDUSTRY_SECTOR] to deliver [TARGET_UPLIFT]. Includes full keyboard/swipe navigation, G slide overview grid, N speaker notes drawer with live timer, F fullscreen toggle, crisp 16:9 print-to-PDF stylesheet, and an interactive EBITDA margin waterfall scenario bridge.

- Audience: Board members, C-suite executives, corporate strategy leads and consulting partners reviewing a turnaround or growth plan.
- Goal: Present a rigorous, data-backed strategic recommendation live in the browser with interactive scenario modeling and zero-friction PDF export.
- Tone: Authoritative, crisp, evidence-led, pyramid-principle structured and executive-ready.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/newsreader (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/inter (400, 500, 600, 700), @fontsource/newsreader (500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Maintain all 12 slides' titles, data tables, waterfall scenarios, speaker notes and metadata in a single src/content.ts module driven by the template variables.
  - Include a comprehensive @media print stylesheet in src/index.css using @page { size: 16in 9in landscape; margin: 0; } that hides all chrome/toolbars/notes and prints all 12 slides cleanly one per landscape page with break-after: page.
  - Ensure the active slide fits cleanly inside the viewport on 1440x900 desktop (16:9 stage with zero inner overflow) and stacks gracefully into clean readable cards on 390x844 mobile with zero horizontal overflow.

## Variables
- [BRAND] — Consulting firm name (default: "Alder & Vance"). Invented strategy consultancy name
- [CLIENT_NAME] — Client company name (default: "Northstar Home Goods"). Invented client organization
- [ENGAGEMENT_TITLE] — Deck title (default: "2027 Supply-Chain Margin & Turnaround Plan"). Main boardroom presentation title
- [INDUSTRY_SECTOR] — Sector (default: "omnichannel specialty retail"). Industry context
- [TARGET_UPLIFT] — Headline financial target (default: "+460 bps EBITDA margin (+$54.2M)"). Top-line financial impact target
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/management-consulting-strategy-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/management-consulting-strategy-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/management-consulting-strategy-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
