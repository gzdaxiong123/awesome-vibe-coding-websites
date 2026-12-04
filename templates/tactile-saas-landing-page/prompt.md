# Tactile SaaS Landing Page

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile, physics-driven SaaS landing page for [BRAND], a [PRODUCT_CATEGORY] built for [AUDIENCE]. Visitors interact directly with a morphing dynamic-island navigation bar, a live playable hero workflow widget, a draggable spring-physics feature stack, an interactive tactile-detent pricing slider, optional Web Audio UI click synthesis with a prominent mute pill, dark/light mode toggle, FAQ accordion and local waitlist signup.

- Audience: [AUDIENCE] evaluating a high-craft software tool who judge engineering quality by responsiveness, spring physics and tactile detail.
- Goal: Let visitors experience tactile product craft directly on the landing page and convert them into early-access waitlist signups or paid plan inquiries.
- Tone: Precise, playful-yet-disciplined, tactile, confident and concise — zero corporate fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Configure Tailwind darkMode: 'class' and define CSS variables for porcelain light mode (#F9F8F6) and obsidian dark mode (#111214), defaulting to light mode with localStorage persistence.
  - Keep all copy, testimonials, workflow presets, pricing tiers and FAQ items in a single src/content.ts module driven by the template variables.
  - Implement src/sound.ts using native Web Audio API oscillators and filtered noise bursts (click, tick, pop, chime) that unlock lazily on first pointer interaction and obey a global Sound ON/OFF toggle persisted in localStorage.

## Variables
- [BRAND] — Brand name (default: "Tactiqo"). Short invented product name
- [BRAND_SLUG] — URL or CLI slug (default: "tactiqo"). Lowercase slug for command snippets and mock URLs
- [PRODUCT_CATEGORY] — Product category (default: "AI interface motion and prototype studio"). Short phrase describing what the SaaS does
- [AUDIENCE] — Target audience (default: "product designers and frontend teams"). Primary users of the tool
- [CITY] — Studio city (default: "Seattle, Washington"). Fictional company location in footer
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-saas-landing-page in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tactile-saas-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
Inspired by Bencho-Inspired Tactile Micro-Interaction SaaS Landing Page — https://bencho.dev/
— Prompt by VibeFather · https://vibefather.ai/t/tactile-saas-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
