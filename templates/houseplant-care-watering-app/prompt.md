# Houseplant Care Watering App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A warm, sunlit responsive houseplant care schedule PWA for [BRAND] — never wrapped in a fake phone bezel (the viewport itself is the app: 4-tab bottom navigation bar on mobile <768px for Today / My Plants / Guide / Journal; adaptive left botanical rail + spacious split detail workspace on tablet & desktop >=768px). Opens immediately into a populated Today Care Queue anchored by cohesive golden-hour indoor plant photography (6 distinct apartment specimens: Monstera Deliciosa, Olive Standard Tree, Fiddle Leaf Fig, Silver Satin Pothos, Terracotta Rubber Plant, and String of Pearls) grouped by Room (Sunlit Living Room, East Bedroom, Kitchen Sill, Studio Shelf). Users check off or swipe-to-water overdue and due-today tasks (Water, Mist, Fertilize, Rotate) to advance a live Botanical Care Progress Ring, filter plants by room or light level, inspect per-species Water / Light / Humidity / Soil Moisture guides, log new leaves or pruning notes in the Growth Journal, and add custom plants via a bottom-sheet modal — with every state mutation persisted cleanly in localStorage.

- Audience: Houseplant collectors, lifestyle app makers, indie mobile PWA builders, and interior botanical brands.
- Goal: Deliver a tactile, calm, daily-use mobile-first botanical app that pairs Kinfolk-grade indoor plant photography with genuinely satisfying watering tracking.
- Tone: Warm sunlit apartment calm, tactile clay & leaf clarity — zero cluttered gamification badges or sterile utility tables.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all variable defaults, 6 richly populated indoor plants mapped 1:1 to their photographs, watering/misting schedules, 4 apartment rooms, species care profiles, and starter growth journal entries in src/content.ts.
  - Download all 6 generated sunlit indoor plant photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — App name (default: "Leafwell"). Fictional houseplant care PWA name
- [HOME_NAME] — Home garden title (default: "Westside Apartment"). Default home or greenhouse label
- [OWNER_NAME] — Plant keeper name (default: "Clara"). Fictional greeting first name
- [SEASON_MODE] — Current season cadence (default: "Spring Growth"). Seasonal watering schedule mode
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/houseplant-care-watering-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Greenhouse Pine `#1A3A2B` — Left desktop navigation rail, active status pills, primary action buttons & care ring
- Sunlit Parchment `#F7F3EB` — Warm daylight main app canvas
- Oat Linen Card `#EFE9DC` — Elevated plant cards, room filter chips & desktop inspector pane
- Terracotta Clay `#C86442` — Overdue watering indicators, pot warmth accent & misting callouts
- Morning Dew Sage `#4E7A61` — Completed watering checkmarks, humidity meters & healthy foliage indicators
- Loam Charcoal `#1A221D` — Primary high-contrast typography on Sunlit Parchment

### Typography
- Greeting headings, plant nicknames & botanical headers: Fraunces (OFL), weights 400/600
- App UI controls, schedules & care notes: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Watering intervals, humidity %, foot-candles & log dates: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: True 3-breakpoint responsive PWA shell: mobile (<768px) full-bleed scroll feed with fixed 64px 4-tab bottom navigation (>=44px touch targets) and bottom-sheet drawers; desktop (>=768px) fixed 240px Greenhouse Pine left rail + 2-column fluid main garden view and persistent right plant-detail inspector.
- Radius: Soft organic botanical framing (14px-20px cards, full pill room chips and watering actions) with subtle 1px warm clay-stone dividers.
- Motion: Satisfying circular SVG progress ring fill and water-droplet ripple bounce when marking a plant watered.
- Motion: Smooth tab switch across Today, My Plants, Guide, and Journal plus crisp bottom-sheet Add-Plant drawer; respects prefers-reduced-motion.
- Imagery: Six cohesive sunlit apartment indoor plant photographs shot in one consistent morning-sunlight editorial style: Monstera in cream ceramic planter, indoor Olive tree in terracotta pot, Fiddle Leaf Fig by pale oak sill, trailing Silver Satin Pothos on walnut shelf, glossy Rubber Plant in stoneware vessel, and cascading String of Pearls by a linen-draped window.

## Pages & Sections
### [BRAND] — [HOME_NAME] · Houseplant Care Schedule (`index.html`)
1. **Adaptive PWA Navigation Shell (Bottom Tabs on Mobile / Left Rail on Desktop)** — 4 core app views: (1) Today (daily watering & misting checklist + SVG progress ring), (2) My Plants (visual room-grouped collection gallery + search & room pills), (3) Care Guide (interactive light/humidity/soil diagnostic filter across species), (4) Journal (chronological foliage growth log with quick note composer). Plus a prominent '+ Add Plant' button opening a responsive modal/bottom sheet. Mobile (<768px) renders a clean fixed bottom tab bar with >=44px tap targets; desktop (>=768px) renders a Greenhouse Pine (#1A3A2B) left sidebar displaying [BRAND], [HOME_NAME], [SEASON_MODE] toggle ('Spring Growth' vs 'Winter Rest' adjusting cadence labels), and navigation links. Strictly zero fake phone bezel.
   Layout: Full-viewport responsive app shell (zero horizontal overflow at 390x844 and 1440x900).
   Motion: Crisp active pill slide.
2. **Today Watering & Misting Queue (Default Active View)** — Top Greenhouse Banner Card: warm greeting ('Good morning, [OWNER_NAME]'), live SVG Care Progress Ring (e.g. '3 of 6 tasks complete today'), Room filter chips ('All Rooms', 'Living Room', 'Bedroom', 'Kitchen', 'Studio'), and one-click 'Water All Due' / 'Reset Demo Day' utility. Below: grouped Overdue (Terracotta Clay accent) and Today Care Cards showing each plant's bespoke photograph thumbnail, nickname & Latin species, room tag, action badge (Water 250ml / Mist Leaves / Rotate 90°), and tactile 'Mark Watered' / swipe-complete pill button that animates to Done and updates localStorage. On desktop, clicking any plant opens its rich Care & Moisture Inspector in the right split pane.
   Layout: Mobile: single-column spacious cards; Desktop: 12-column split (7 cols Today care queue + 5 cols sticky Selected Plant Care Inspector with large 4:3 plant photo, soil moisture slider, and next-7-day schedule strip).
   Motion: Smooth SVG ring progress interpolation and celebratory water-drop checkmark.
3. **My Plants Collection & Room Gallery** — Filterable visual grid of all 6+ plants mapped 1:1 to their photographs (./images/plant-monstera.webp, ./images/plant-olive.webp, ./images/plant-fiddle.webp, ./images/plant-pothos.webp, ./images/plant-rubber.webp, ./images/plant-pearls.webp) with Room tabs, quick search input, and health badges ('Thriving', 'Thirsty Today', 'New Leaf'). Clicking any plant opens its full care detail card showing pot diameter, soil mix, watering cadence, last watered timestamp, and quick 'Water Now' or 'Log Growth Note' buttons.
   Layout: 2-column grid on mobile, 3-column gallery on desktop inside the main workspace.
   Motion: Subtle photo scale on hover.
4. **Species Light & Humidity Care Guide** — Interactive botanical reference where users filter plants by Sunlight Level ('Bright Direct', 'Bright Indirect', 'Low-Light Friendly') and Pet Safety ('Pet Safe', 'Keep Elevated'). Displays crisp visual meter bars for Light intensity, Humidity preference (%), Soil dryness threshold, and seasonal fertilizer cadence.
   Layout: Filter strip above clean 2-column botanical guide cards with mono environmental specs.
   Motion: Crisp meter bar reveal.
5. **Growth Journal & Add-Plant Bottom Sheet** — Journal view: timeline of care milestones ('Unfurled 4th fenestrated leaf on Monstera', 'Repotted Olive Tree into 28cm terracotta', 'Trimmed trailing Pothos vines') plus an inline composer to append new observations tagged to any plant (persisted in localStorage). Add-Plant Modal/Sheet: lets users add a custom plant (Name, Species, Room, Watering interval days, Light level, Photo preset selector) straight into Today and My Plants.
   Layout: Clean chronological journal feed with plant thumbnails + accessible modal/bottom sheet for adding plants.
   Motion: Smooth drawer reveal and instant list insertion.

## Assets
- image: Download https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-monstera.webp to public/images/plant-monstera.webp — Lush Monstera deliciosa in matte oatmeal ceramic planter bathed in golden morning apartment light (Plant 1). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-olive.webp to public/images/plant-olive.webp — Sculptural indoor potted Olive tree in handmade warm terracotta pot beside sunlit lime-plaster wall (Plant 2). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-fiddle.webp to public/images/plant-fiddle.webp — Healthy Fiddle Leaf Fig in woven stoneware planter standing on pale oak flooring near a sheer linen window (Plant 3). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-pothos.webp to public/images/plant-pothos.webp — Trailing Silver Satin Pothos cascading gracefully from a matte sage stoneware pot on a warm walnut wall shelf (Plant 4). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-rubber.webp to public/images/plant-rubber.webp — Glossy deep-burgundy Ficus elastica rubber plant in textured travertine ceramic pot on a sunlit kitchen console (Plant 5). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-pearls.webp to public/images/plant-pearls.webp — Cascading String of Pearls succulent spilling over a small unglazed terracotta vessel on a bright sunlit windowsill (Plant 6). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- icon: lucide-react (ISC) for droplet, sun, wind, leaf, book-open, calendar, plus, check, and home icons.
- font: Self-hosted via @fontsource/fraunces, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Never draw a fake smartphone bezel, notch, or device mockup frame around the app — the viewport itself IS the responsive PWA.
- Do not load an empty Today queue or empty collection on first visit; pre-populate all 6 plants with realistic schedules.
- Do not render 'Template by VibeFather' or any VibeFather watermark/mention anywhere in the site.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.
- Do not load CDN fonts, external image URLs, or backend APIs; no source maps in dist/.
- Do not display copyright years or specific calendar years on cards or footers.

---
— Prompt by VibeFather · https://vibefather.ai/t/houseplant-care-watering-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
