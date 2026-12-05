# Dermatology Aesthetic Clinic Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A serene, architectural editorial website for [BRAND], a modern medical & aesthetic dermatology clinic in [CITY]. Opens into a sunlit travertine sanctuary hero photograph (never a tight face close-up, never sterile blue clinical stock) with poised Fraunces serif display typography, immediate appointment booking access, and key clinical trust markers. Includes a Filterable Treatment Catalog across 5 patient concerns (Barrier & Sensitivity, Tone & Clarity, Texture & Renewal, Preventive Skin Checks, Calm Botanical Facials) with clear session length, typical downtime indicator, and transparent starting fee; an Interactive 4-Step Consultation Prep Quiz (primary concern, sensitivity profile, downtime preference, preferred cadence) that synthesizes a personalized Discussion Checklist patients can print or attach directly to their booking; a Transparent Pricing & Membership Ledger; Board-Certified Specialist Editorial Profiles with environmental portraits; a sunlit Clinic Sanctuary Gallery; and a smooth Online Consultation Booking Drawer persisted in localStorage.

- Audience: Modern dermatology practices, skin-health clinics, medical spas, and aesthetic physicians seeking refined architectural credibility.
- Goal: Establish calm clinical authority, demystify treatment options and fees with complete transparency, and guide visitors effortlessly into booking an initial skin consultation.
- Tone: Unrushed, evidence-grounded, architectural warmth, dignified clarity — strictly zero miracle cure claims or aggressive before/after hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600, italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all copy, variable defaults, 8 treatments across 5 concern filters, 4-step consultation-prep quiz logic, transparent pricing tiers, specialist bios, and appointment time windows in src/content.ts.
  - Download all 6 generated editorial photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Clinic name (default: "Verbena Dermatology"). Fictional modern dermatology clinic name
- [CITY] — Clinic city (default: "Portland, Oregon"). City and state or region
- [HERO_HEADLINE] — Hero editorial headline (default: "Evidence-led dermatology inside a calm architectural space."). 6-10 word poised clinic headline
- [CONSULTATION_FEE] — Initial consultation fee (default: "$185"). Transparent initial consultation price
- [CONTACT_EMAIL] — Patient concierge email (default: "care@verbenaderm.example"). Fictional clinic contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/dermatology-aesthetic-clinic-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Deep Botanical Pine `#16302A` — Signature dark sanctuary sections (Consultation Quiz stage, primary CTAs & deep accents)
- Warm Alabaster `#F6F2EA` — Primary sunlit editorial canvas
- Travertine Sand `#EAE2D4` — Elevated surface panels, treatment ledger & architectural framing
- Terracotta Clay `#C96A4B` — Refined tactile accent for active filters, downtime badges & consultation steps
- Sage Mist `#4E6B60` — Secondary metadata labels & subtle divider rules (AA checked)
- Espresso Ink `#1B231F` — Primary high-contrast typography on Warm Alabaster

### Typography
- Editorial headings & clinic narrative: Fraunces (OFL), weights 400/500/600
- Clean clinical body copy & booking UI: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Session durations, transparent pricing & clinic hours: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Shared 1240px max-width architectural grid; luminous Warm Alabaster (#F6F2EA) editorial flow punctuated by a rich Deep Botanical Pine (#16302A) Consultation Prep Quiz sanctuary for unmistakable visual rhythm.
- Radius: Gentle architectural corners (8px-14px) with crisp 1px stone hairlines (#D8CEBE) and refined pill filter buttons.
- Motion: Smooth tab indicator and staggered card crossfade when filtering treatments by skin concern.
- Motion: Tactile progress bar and gentle step transition across the 4-step Consultation Prep Quiz.
- Motion: Crisp slide-over Booking Confirmation Drawer; all motion respects prefers-reduced-motion.
- Imagery: Six cohesive architectural daylight photographs: sunlit travertine reception sanctuary hero, minimalist treatment suite, unlabeled frosted apothecary formulations still-life, calm oak consultation lounge, and two warm environmental specialist portraits (fictional individuals, zero tight close-up faces).

## Pages & Sections
### [BRAND] — Modern Dermatology & Skin Health · [CITY] (`index.html`)
1. **Sanctuary Top Navigation** — Left: minimalist botanical-arch SVG emblem + [BRAND] Fraunces serif wordmark. Center: clean anchor links (#treatments Treatments, #prep-quiz Prep Quiz, #pricing Pricing, #specialists Specialists, #sanctuary Sanctuary). Right: transparent 'Consultations from [CONSULTATION_FEE]' mono tag (desktop) and Deep Botanical Pine 'Book Consultation' CTA opening the booking drawer.
   Layout: Sticky 72px header aligned to 1240px container on translucent Warm Alabaster (#F6F2EA/92) with 1px Travertine hairline rule; clean mobile drawer toggle.
   Motion: Crisp Terracotta Clay underline hover.
2. **Architectural Sanctuary Split Hero** — Refined asymmetrical editorial hero. Left column: mono location eyebrow ('BOARD-CERTIFIED DERMATOLOGY · [CITY]'), poised Fraunces H1 ([HERO_HEADLINE], clamp 40px-64px), calm 2-sentence philosophy emphasizing unrushed 45-minute assessments and transparent care, primary Deep Botanical Pine CTA ('Book Initial Consultation') + secondary hairline CTA ('Take 60s Prep Quiz'), and 3 crisp clinical trust ledgers ('45-Min Unrushed Consults', 'Board-Certified Physicians', 'Published Transparent Fees'). Right column: full-bleed framed architectural reception photograph (./images/hero-sanctuary.webp) with floating bottom-left calm caption pill ('Pearl District Sanctuary · Mon–Sat').
   Layout: 12-column editorial grid (6 cols typography + 6 cols 4:3/16:10 architectural sanctuary photo, fits cleanly above the fold at 1440x900). On 390x844 mobile, stacks cleanly with sanctuary photo visible immediately below headline and CTAs.
   Motion: Subtle warm hover framing; zero opacity-0 scroll hiding.
3. **Concern-Filterable Treatment Catalog** — Interactive catalog of 8 evidence-grounded dermatology & skin-health treatments filterable by 6 concern pills ('All Treatments', 'Barrier & Sensitivity', 'Tone & Clarity', 'Texture & Renewal', 'Preventive Skin Checks', 'Calm Facials'). Each treatment card displays category eyebrow, Fraunces title, concise plain-English explanation (zero cure claims), mono metadata row (Duration e.g. '45 min', Typical Downtime e.g. 'Zero downtime' or '24–48h mild redness', Transparent Fee e.g. '$260'), and a 'Select for Consultation' action button that pre-fills that treatment inside the booking drawer.
   Layout: 1240px Warm Alabaster section with horizontal scrollable filter pill strip and responsive 2-column (or 3-column) equal-height Travertine-bordered treatment cards.
   Motion: Crisp filter pill transition and active terracotta border highlight.
4. **Signature Interactive 4-Step Consultation Prep Quiz** — Deep Botanical Pine (#16302A) architectural centerpiece section. Guides prospective patients through 4 thoughtful, zero-pressure steps: (1) Primary skin focus (Barrier comfort, Even tone, Gentle texture renewal, Annual skin check), (2) Skin reactivity profile (Resilient, Seasonal sensitivity, Highly reactive), (3) Preferred recovery window (Zero downtime only, Weekend mild recovery okay), (4) Care rhythm (Single seasonal visit, Quarterly preventive plan). On completion, renders a bespoke Personal Discussion Checklist with 2 suggested consultation topics, smart questions to ask their dermatologist, preparation tips, and a one-click 'Attach Checklist & Book Visit' button that carries their preferences straight into the Booking Drawer (also persisted to localStorage with a clean Reset Quiz option).
   Layout: 12-column Deep Botanical Pine panel (5 cols calm editorial guidance + frosted formulations still-life ./images/formulations-glass.webp, 7 cols Warm Alabaster interactive quiz card with step progress indicator).
   Motion: Smooth progress bar fill and crisp question panel transition.
5. **Transparent Pricing Guide & Sanctuary Spaces** — Two-part editorial transparency section on Warm Alabaster & Travertine Sand. Top: interactive Fee Schedule tabs ('Medical & Diagnostic', 'Aesthetic & Light', 'Barrier Facials') showing clean tabular rows with treatment name, session time, what is included, and exact published fee (no hidden add-ons, with clear note that diagnostic consultations start at [CONSULTATION_FEE]). Bottom: architectural two-up gallery showcasing the serene Treatment Suite (./images/treatment-suite.webp) and oak-paneled Consultation Lounge (./images/consultation-lounge.webp) with calm spatial captions.
   Layout: 1240px container: clean bordered pricing ledger above a 12-column architectural gallery (5 cols 4:3 treatment suite + 7 cols 16:9 consultation lounge).
   Motion: Crisp tab underline slide.
6. **Board-Certified Specialists & Online Booking Flow** — Top: 2 generous horizontal editorial specialist profiles anchored by warm environmental portraits: Dr. Linnea Chen, MD, FAAD (./images/doctor-portrait-1.webp — Medical & Barrier Dermatology, 12 years clinical practice) and Dr. Henrik Lindstrom, MD (./images/doctor-portrait-2.webp — Procedural & Preventive Skin Health, 15 years clinical practice), each with credentials, language spoken, care philosophy quote, and 'Request with Dr. ...' button. Bottom: embedded + drawer-accessible Online Consultation Request panel where visitors choose Specialist, Focus Area (auto-filled from catalog or quiz), Preferred Day & Morning/Afternoon Window, enter fictional contact details, and receive an instant calm Appointment Reference Pass persisted in localStorage.
   Layout: 1240px section: 2-column specialist editorial cards (3:4 portrait beside bio) followed by a Travertine Sand consultation request studio card.
   Motion: Instant confirmation pass reveal with subtle pine checkmark.
7. **Calm Clinic Footer** — [BRAND] wordmark, [CITY] clinic address, [CONTACT_EMAIL], Mon–Sat consultation hours, clear non-emergency medical notice, and #section links. Strictly zero VibeFather watermark or calendar years.
   Layout: Compact 3-column Deep Botanical Pine (#16302A) footer.
   Motion: None.

## Assets
- image: Download https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/hero-sanctuary.webp to public/images/hero-sanctuary.webp — Sunlit architectural dermatology reception sanctuary with fluted travertine desk, lime plaster walls, and olive tree (Hero). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/treatment-suite.webp to public/images/treatment-suite.webp — Calm sunlit clinical treatment suite with pale oak millwork, linen chair, and diffused frosted window light (Sanctuary gallery). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/formulations-glass.webp to public/images/formulations-glass.webp — Editorial still-life of unlabeled frosted amber glass ampoules and ceramic vessels on warm travertine stone (Consultation Prep Quiz). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/consultation-lounge.webp to public/images/consultation-lounge.webp — Serene consultation lounge with pale oak table, warm boucle chairs, limestone alcove, and sheer linen daylight curtains (Sanctuary gallery). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/doctor-portrait-1.webp to public/images/doctor-portrait-1.webp — Environmental editorial portrait of fictional female dermatologist in dark sage clinical linen coat in sunlit travertine corridor (Specialist 1). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/doctor-portrait-2.webp to public/images/doctor-portrait-2.webp — Environmental editorial portrait of fictional male dermatologist in ivory clinical jacket inside pale oak consultation room (Specialist 2). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- icon: lucide-react (ISC) for calendar, clock, sparkles, check, shield, filter, arrow, and clinic hours icons.
- font: Self-hosted via @fontsource/fraunces, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not make medical cure claims, guaranteed outcome promises, or display invasive clinical before/after skin close-ups.
- Do not put a tight facial close-up photograph in the hero.
- Do not render 'Template by VibeFather' or any VibeFather watermark/mention anywhere in the site.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.
- Do not hide sections with clip-path or opacity:0 waiting for scroll observers.
- Do not load CDN fonts, external image URLs, or backend APIs; no source maps in dist/.
- Do not display copyright years or specific calendar years on cards or footers.

---
— Prompt by VibeFather · https://vibefather.ai/t/dermatology-aesthetic-clinic-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
