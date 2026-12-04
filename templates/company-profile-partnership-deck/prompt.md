# Company Profile Partnership Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide company credentials, brand profile and business partnership deck for fictional modular clean-energy engineering company [COMPANY_NAME] ('[TAGLINE]', scale '[HEADLINE_METRIC]', offices '[HQ_CITIES]'). Anchored by 6 cohesive architectural & industrial studio photographs downloaded locally into public/assets/. Includes mission & metrics, an interactive clickable Global Footprint SVG Map (5 regional hubs updating live telemetry), core capabilities, 3 photo-backed project spotlights, an interactive Partnership Tier Comparator table (3 partner tracks with clickable scale switcher), executive endorsements, certifications matrix and closing contact slide. Supports Arrow/Space/swipe nav, G overview grid, N speaker notes + timer, F fullscreen and landscape 16:9 @media print PDF.

- Audience: B2B founders, business development executives, enterprise partnership directors and clean-tech engineering firms pitching institutional partners.
- Goal: Provide a calm, boardroom-ready international company credentials web deck that pairs architectural photography with interactive regional and partner-tier exploration.
- Tone: International corporate clarity, architectural poise, verifiable engineering rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/plus-jakarta-sans (600, 700, 800), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 6 cohesive architectural webp photographs from Assets into public/assets/ and load strictly via ./assets/<file>.
  - Centralize all 12 slides, 5 clickable global hub datasets, 3 interactive partnership tiers, certifications and speaker notes in src/content.ts; include a dedicated landscape 16:9 @media print stylesheet.

## Variables
- [COMPANY_NAME] — Fictional company name (default: "Varde Gridworks"). Invented clean-energy engineering company
- [HEADLINE_METRIC] — Headline deployment metric (default: "2.4 GW Modular Storage Deployed"). Primary credential scale figure
- [TAGLINE] — Corporate positioning line (default: "Modular grid-scale clean energy infrastructure engineered for rapid deployment."). Concise one-line mission
- [HQ_CITIES] — Global hub cities (default: "Oslo · Munich · Seattle"). Short international city line
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/company-profile-partnership-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Architectural Stone `#F6F4EF` — Primary 16:9 slide stage surface
- Desk Linen Surround `#EAE6DD` — Outer presentation viewport matte and card framing
- Charcoal Slate `#16181D` — Primary headings, technical specifications and dark contrast slide
- Deep Emerald `#0F766E` — Primary brand accent, active map hubs, tier highlights and verified badges
- Weathered Copper `#C26D3D` — Secondary engineering highlights, data callouts and slide progress bar
- Muted Graphite `#4B5563` — Readable secondary corporate copy
- Stone Hairline `#D8D3C8` — Crisp 1px international grid lines

### Typography
- Slide titles, section headers and hero KPI figures: Plus Jakarta Sans (OFL), weights 600/700/800
- Corporate narrative, project specs and partnership matrices: Inter (OFL), weights 400/500/600
- MW metrics, ISO codes, slide folio and presenter timer: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Crisp 16:9 international grid stage filling the 1440x900 viewport cleanly (tight balanced padding with ZERO excessive vertical dead space!), compact bottom presenter HUD (slide counter, G Overview, N Notes/Timer, F Fullscreen, Print PDF). Clean vertical stacking with legible figure captions on 390x844 mobile.
- Radius: Crisp architectural precision: 6px on slide stage and photography plates, 4px on spec badges and map hub pills.
- Motion: Smooth horizontal slide cross-fade (200ms; instant under prefers-reduced-motion).
- Motion: Interactive hub pulse & live telemetry update on the Slide 04 Global Footprint SVG Map.
- Imagery: 6 cohesive architectural & clean-energy photographs (hq-architecture, modular-battery, solar-facade, offshore-wind, engineering-lab, microgrid-valley) each deployed uniquely across dedicated slides + bespoke geometric SVG world footprint map and illustrated executive portrait avatars on testimonials.

## Pages & Sections
### [COMPANY_NAME] — Corporate Credentials & Partnership Deck (`index.html`)
1. **Slide 01 — Architectural Corporate Cover Spread** — Commanding 16:9 split cover filling the full stage height cleanly: Left (50%) features emerald mono eyebrow 'COMPANY PROFILE & PARTNERSHIP CREDENTIALS', bold Plus Jakarta Sans headline '[COMPANY_NAME]', concise '[TAGLINE]', horizontal copper rule, prominent credential strip ('[HEADLINE_METRIC] · 18 Countries · 99.94% Grid Uptime') and bottom line '[HQ_CITIES]'. Right (50%) displays full-bleed './assets/hq-architecture.webp' edge-to-edge with crisp architectural spec caption ('HQ PAVILION · OSLO FJORD').
   Layout: Balanced 50/50 architectural cover with tight stage padding and zero empty dead bands.
   Motion: Immediate clean display on load.
2. **Slides 02–05 — Mission & Scale, Engineering Lab, Interactive Global Footprint Map & Core Capabilities** — Slide 02 (Mission & Track Record): crisp 4-KPI executive grid ('2.4 GW Deployed', '42 Utility Partners', '11-Week Modular Install', '0.0 Lost-Time Safety Rate') over strategic mission pillars. Slide 03 (Hardware Engineering & R&D): asymmetric spread pairing './assets/engineering-lab.webp' with 3 modular engineering differentiators. Slide 04 (Interactive Global Footprint Map): bespoke clean SVG world map plotting 5 clickable emerald/copper regional hubs ('Nordics · 840 MW', 'DACH Industrial · 620 MW', 'Pacific Northwest · 480 MW', 'Iberia Solar-Storage · 290 MW', 'East Asia Coastal · 170 MW') — clicking any hub immediately updates the right-hand Regional Credential Card with live capacity, flagship client sector and local service SLA! Slide 05 (Core Capabilities): 4 modular system architecture columns (Grid Storage Blocks, Photovoltaic Facades, Microgrid Controllers, Lifecycle O&M).
   Layout: Varied Swiss corporate grid spreads.
   Motion: Interactive hub selection on Slide 04.
3. **Slides 06–08 — Three Photo-Backed Project Spotlights** — Slide 06 (Spotlight 01 — Nordic Fjord Grid Storage): full-height split with './assets/modular-battery.webp' + technical spec sheet ('180 MWh · Commissioned in 9 Weeks · −42k tCO2/yr'). Slide 07 (Spotlight 02 — Alpine Zero-Carbon Campus): asymmetric vertical spread featuring './assets/solar-facade.webp' + building-integrated energy telemetry. Slide 08 (Spotlight 03 — North Sea Offshore Hybrid & Valley Microgrid): dual visual spread pairing './assets/offshore-wind.webp' and './assets/microgrid-valley.webp' with resilience outcomes.
   Layout: Architectural case-study spreads using each photograph uniquely.
   Motion: Clean slide transitions.
4. **Slides 09–12 — Interactive Partnership Tiers, Testimonials, Certifications & Contact** — Slide 09 (Interactive Partnership Tier Comparison): clickable tier highlight switcher ('Regional Systems Integrator', 'Co-Development Joint Venture', 'Enterprise Microgrid Host') + project scale toggle ('50 MW', '150 MW', '500 MW') dynamically updating deployment timeline, capex share, warranty term and co-engineering SLA across a crisp 3-column comparison matrix. Slide 10 (Partner Endorsements): 3 fictional utility & industrial executive quotes with bespoke illustrated SVG portrait busts (never flat initials!). Slide 11 (Certifications, Compliance & ESG): crisp structured 6-tile grid (ISO 9001, ISO 14001, IEC 62933 Safety, UL 9540A, EU Taxonomy Aligned, Zero-Waste Recycling). Slide 12 (Global Partnerships Contact): dramatic charcoal (#16181D) closing spread with '[COMPANY_NAME]', '[HQ_CITIES]', partnerships desk email, clickable 'Copy Partner Desk Email' and 'Print / Save PDF' CTA.
   Layout: Structured corporate closing spreads + compact 46px bottom presenter HUD (Prev/Next, 01/12, G Grid, N Notes & Timer, F Fullscreen, Print PDF).
   Motion: Interactive tier/scale toggle updates on Slide 09.

## Assets
- image: Download https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/hq-architecture.webp to public/assets/hq-architecture.webp (alt: Minimalist Nordic limestone and timber clean-energy headquarters pavilion overlooking calm fjord). Used on Slide 01.
- image: Download https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/modular-battery.webp to public/assets/modular-battery.webp (alt: Neat row of matte charcoal and brushed aluminum modular grid-scale energy storage units). Used on Slide 06.
- image: Download https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/solar-facade.webp to public/assets/solar-facade.webp (alt: Contemporary alpine building clad in dark emerald-slate solar glass and anodized copper fins). Used on Slide 07.
- image: Download https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/offshore-wind.webp to public/assets/offshore-wind.webp (alt: Minimalist white offshore wind turbines rising from misty northern sea at morning light). Used on Slide 08.
- image: Download https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/engineering-lab.webp to public/assets/engineering-lab.webp (alt: Bright minimalist clean-energy engineering lab with oak benches and machined copper components). Used on Slide 03.
- image: Download https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/microgrid-valley.webp to public/assets/microgrid-valley.webp (alt: Aerial view of contemporary Nordic eco-industrial campus with timber buildings and microgrid). Used on Slide 08.
- icon: Lucide React icons (lucide-react, ISC license) for presenter HUD, globe, shield check, copy and print.
- font: Self-hosted via @fontsource/plus-jakarta-sans, @fontsource/inter and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not render any 'Template by VibeFather' or third-party watermark text inside slide headers, footers, or the presenter HUD.
- Do not leave excessive vertical empty padding above/below slide content inside the 16:9 stage; balance typography and full-bleed photos cleanly.
- Do not hotlink images at runtime; download all 6 webp files into public/assets/ and reference via ./assets/<file>.
- Do not use real energy company trademarks (Siemens, Tesla, ABB, Vestas, Schneider); keep company and partners strictly fictional.
- Do not load CDN fonts or emit source maps; configure Vite with base: './' and sourcemap: false.

---
— Prompt by VibeFather · https://vibefather.ai/t/company-profile-partnership-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
