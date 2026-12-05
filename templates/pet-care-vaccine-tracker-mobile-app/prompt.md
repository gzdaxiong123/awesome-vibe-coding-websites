# Pet Care Vaccine Tracker Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true responsive mobile-first pet health record and daily care companion PWA for [BRAND]. Strictly adheres to mobile-app craft standards: NEVER draw a fake phone bezel or device frame — the viewport IS the app. On mobile (<768px), renders a crisp native-feeling 4-tab bottom bar (Home, Health, Daily, Pets) with >=44px touch targets and smooth drawers; on tablet & desktop (>=768px), expands into a sleek left navigation rail + spacious split overview dashboard. Pre-populated on first load with 3 beloved fictional pets (Milo — Golden Retriever, Nori — British Shorthair Cat, Pippa — Miniature Dachshund) showcased with cohesive warm studio portraits. Features an instant Multi-Pet Switcher pill bar in the header, Upcoming Vaccine & Flea/Tick Prevention Reminders with one-tap Mark-Done and an Add Vaccine/Treatment drawer, an interactive SVG Weight Trend Chart with Add-Weigh-In input, a Daily Feeding / Medication / Walk Checklist with live completion ring, a tap-to-copy Emergency Vet & Microchip Card, and Editable Care Notes — all persisted cleanly in localStorage.

- Audience: Pet wellness startups, modern veterinary companion apps, pet-care subscription brands, and consumer PWA builders.
- Goal: Turn scattered paper vet receipts and daily feeding routines into a joyful, calm, ultra-clear mobile-first companion pet parents genuinely love opening.
- Tone: Warm, reassuring, impeccably organized — gentle wellness companion without clinical coldness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (400, 500, 600, 700), @fontsource/fraunces (500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all 3 pre-populated pets, vaccine/flea records, weight histories, daily care routines, emergency vet clinic card, and care notes in src/content.ts with clean localStorage persistence.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Pet care app name (default: "PawLedger"). Fictional pet health tracker app name
- [HOUSEHOLD_NAME] — Household greeting (default: "Clara's Pack"). Fictional pet owner household label
- [PRIMARY_VET] — Primary vet clinic (default: "Meadowbrook Animal Care"). Fictional primary vet clinic name
- [EMERGENCY_PHONE] — 24h emergency phone (default: "(555) 014-8820"). Fictional 24-hour emergency vet phone
- [SUPPORT_EMAIL] — Support email (default: "hello@pawledger.example"). Fictional app support email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pet-care-vaccine-tracker-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Cream Parchment `#FCF9F2` — Primary warm app background
- Sage Meadow `#2A6F56` — Primary completed-care accent, active nav tab & health verified badges
- Warm Apricot `#E07A47` — Upcoming due-soon vaccine highlight, streak ring & primary quick-action CTA
- Soft Oat Card `#F3EDE1` — Subtle navigation rail, pet switcher strip & stat containers
- Crisp Porcelain `#FFFFFF` — Elevated vaccine cards, daily checklist rows & emergency vet card
- Espresso Ink `#1F2421` — Primary readable headings & body ink

### Typography
- App greeting, pet names & warm headlines: Fraunces (OFL), weights 500/600
- Health ledger, checklists, tabs & modals: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Microchip IDs, dosages, weights (kg) & reminder intervals: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Viewport-native app shell: mobile (<768px) uses spacious single-column cards above a fixed 64px bottom tab bar; desktop (>=768px) uses a 224px left rail + 12-column adaptive dashboard workspace.
- Radius: Warm tactile 16px pet & health cards, 12px action drawers, full-pill pet switcher avatars.
- Motion: Smooth checklist check-off strikethrough, live SVG weight line update, and instant multi-pet switch crossfade; honors prefers-reduced-motion.
- Imagery: Six cohesive warm studio editorial photographs on calm neutral linen/sand backdrops: cheerful Golden Retriever portrait (Milo), calm British Shorthair cat portrait (Nori), playful Miniature Dachshund portrait (Pippa), minimalist ceramic pet feeding bowls, woven leather dog leash & brass tag, and cozy sleeping cat on oat knit throw.

## Pages & Sections
### [BRAND] — Pet Care & Vaccine Tracker (`index.html`)
1. **Adaptive PWA Navigation & Multi-Pet Switcher Header (No Fake Phone Bezel)** — Mobile (<768px): compact header showing [BRAND] paw mark + interactive Multi-Pet Switcher avatar pills (Milo / Nori / Pippa) and fixed 64px 4-tab bottom bar (Home, Health, Daily, Pets) with >=44px touch targets. Desktop (>=768px): 224px Soft Oat left rail with [BRAND], [HOUSEHOLD_NAME], 4 navigation links, quick '+ Log Care' button, and instant active-pet card.
   Layout: Full viewport native web-app shell (100dvh, zero phone bezel mockup, zero horizontal overflow).
   Motion: Crisp avatar ring transition when switching active pet.
2. **Home Overview: Active Pet Spotlight, Next Due Care & Emergency Vet Card** — Top spotlight card featuring the active pet's studio portrait (./images/pet-milo.webp, ./images/pet-nori.webp, or ./images/pet-pippa.webp), breed, weight, microchip mono badge, and Daily Care Progress Ring (e.g. '4 / 5 Today'). Below: 'Up Next' urgent Vaccine & Flea/Tick reminder cards with one-tap 'Mark Done' buttons, quick Daily Routine preview, and a crisp Emergency Vet Card displaying [PRIMARY_VET], [EMERGENCY_PHONE] (tap-to-copy with feedback), clinic hours, and allergy alert strip.
   Layout: Adaptive 1-col stack on mobile → 12-col split workspace (7 cols spotlight + reminders / 5 cols quick checklist + emergency vet card) on desktop.
   Motion: Smooth progress ring sweep on task completion.
3. **Health Records: Interactive Vaccine Ledger & SVG Weight Trend Chart** — Full Health view for the selected pet. Top: filterable Vaccine & Preventive Care Ledger (All, Due Soon, Completed) covering Core Vaccines (Rabies, DHPP / FVRCP), Flea & Tick, Heartworm, and Dental Checkups — each row supports one-tap 'Mark Done' (moves status & updates last-given interval) plus '+ Add Health Record' drawer. Bottom: interactive SVG Weight Trend Chart plotting the last 6 weigh-ins against the pet's healthy target range band, paired with an inline 'Log New Weight (kg)' input that updates the SVG curve live and persists to localStorage.
   Layout: Two-column balanced split on desktop; clean vertical cards on mobile.
   Motion: Animated SVG weight path update and record status transition.
4. **Daily Care Checklist, Editable Care Notes & Pets Directory** — Daily tab pairs warm editorial lifestyle imagery (./images/care-bowls.webp, ./images/care-leash.webp) with interactive Morning & Evening routines (Feeding, Fresh Water, Walk / Enrichment, Dental Chew, Supplements) with tap-to-toggle checkmarks, 'Reset Today' button, and an inline Editable Care & Sitter Notes editor (auto-saved to localStorage with 'Saved' pill). Pets tab lists all 3 household pets with full studio cards (plus ./images/care-nap.webp ambiance banner), editable allergies/diet tags, and an '+ Add Pet' modal that adds a new pet profile immediately to the Multi-Pet Switcher.
   Layout: Spacious 2-column grid on desktop; clean touch-friendly cards on mobile.
   Motion: Tactile checkbox tick and auto-save confirmation badge.

## Assets
- image: Download https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/pet-milo.webp to public/images/pet-milo.webp — Warm natural-light studio portrait of a cheerful Golden Retriever dog wearing a plain woven sage collar against soft oat linen backdrop (Milo profile). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/pet-nori.webp to public/images/pet-nori.webp — Warm natural-light studio portrait of a serene blue-gray British Shorthair cat with amber eyes seated neatly against a soft cream plaster backdrop (Nori profile). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/pet-pippa.webp to public/images/pet-pippa.webp — Warm natural-light studio portrait of an alert chocolate-and-tan Miniature Dachshund wearing a plain terracotta collar against warm sand backdrop (Pippa profile). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/care-bowls.webp to public/images/care-bowls.webp — Sunlit minimalist photograph of two matte cream stoneware pet food and water bowls on a pale oak stand (Daily Feeding header). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/care-leash.webp to public/images/care-leash.webp — Warm editorial still-life photograph of a coiled braided sage cotton rope dog leash with solid brushed brass clasp resting on pale wood bench (Daily Walks card). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/care-nap.webp to public/images/care-nap.webp — Cozy sunlit editorial photograph of a ginger tabby cat curled peacefully asleep on a chunky oat wool knit blanket in warm morning sunlight (Pets directory banner). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- icon: lucide-react (ISC) for home, heart-pulse, check-square, paw-print, syringe, phone, scale, plus, and copy icons.
- font: Self-hosted via @fontsource/plus-jakarta-sans, @fontsource/fraunces, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- NEVER wrap the app in a fake phone bezel, notch, or device mockup frame — the browser viewport IS the app.
- Do not make medical diagnosis or prescription dosage claims; frame all reminders clearly as personal care record tracking.
- Do not start with an empty pet roster — pre-populate all 3 pets with complete realistic records on first paint.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere in the app.
- Do not use bare directory links like href='./' — keep all navigation cleanly in-app.
- Do not load external CDN fonts, external image URLs, or backend APIs; no source maps in dist/.
- Do not display copyright years or specific calendar years on cards or footers (use relative intervals like 'Due in 12 days' or 'Every 12 months').

---
— Prompt by VibeFather · https://vibefather.ai/t/pet-care-vaccine-tracker-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
