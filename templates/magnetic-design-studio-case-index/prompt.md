# Magnetic Design Studio Case Index

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An ultra-crafted creative direction, spatial identity, and industrial design studio portfolio for [BRAND] based in [CITY]. Opens with a bold split-frame editorial hero featuring oversized serif typography paired directly with a large gallery photograph and quick jump index, immediately leading into a signature full-width interactive Case Index where hovering project rows smoothly glides a spring-damped photograph preview frame alongside the cursor (and pins a crisp preview card on mobile/touch). Clicking any project opens a full editorial Case Study View with smooth transition, high-resolution photography, client context, deliverables, and measurable outcomes. Includes magnetic spring category filter pills with optional Web Audio tactile detent clicks (muted by default, visible sound toggle in top bar), a restrained studio manifesto with discipline pillars, and an interactive Project Scope & Timeline Estimator persisted in localStorage.

- Audience: Design studios, creative directors, architects, and multidisciplinary agencies pitching high-value brand, spatial, and digital commissions.
- Goal: Showcase museum-grade creative craft in the first three seconds through editorial photography and magnetic tactile interaction, converting prospective clients via the interactive scope estimator.
- Tone: Restrained, architectural, confident, museum-catalog precision without agency buzzwords.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/instrument-serif (400 regular & italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all studio copy, variable defaults, 6 case studies, manifesto pillars, and estimator pricing tiers in src/content.ts.
  - Implement subtle Web Audio tactile detent ticks in src/audio.ts (AudioContext created only after user gesture; muted by default; toggle in top nav).
  - Download all 6 generated photography assets into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Studio name (default: "Marrow & Reed"). Fictional design studio name
- [CITY] — Studio locations (default: "Zurich · Kyoto"). One or two studio cities
- [TAGLINE] — Hero editorial headline (default: "Physical craft for digital and spatial brands."). 6-10 word display headline
- [AVAILABILITY] — Commission window (default: "Booking Q3 Commissions"). Current studio availability status
- [CONTACT_EMAIL] — Inquiry email (default: "commissions@marrowreed.example"). Fictional studio inquiry email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/magnetic-design-studio-case-index in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/magnetic-design-studio-case-index?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-design-studio-case-index · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
