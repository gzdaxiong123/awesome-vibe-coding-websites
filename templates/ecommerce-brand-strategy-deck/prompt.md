# Ecommerce Brand Strategy Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A boardroom-grade 11-slide 16:9 interactive presentation deck for [BRAND], a fictional direct-to-consumer specialty home-coffee hardware brand ([FLAGSHIP_SKU]) preparing its omnichannel expansion strategy. Strictly honors VibeFather Interactive Slide Deck craft standards: restrained executive text density per slide (scannable bold metrics, clean architectural photography, crisp SVG visualizations — never cramped walls of text), full keyboard navigation (← / → / Space / Home / End), touch swipe, subtle bottom progress bar + slide counter ('01 / 11'), G key opening a live 11-slide Thumbnail Overview Grid, N key toggling a floating Speaker Notes + Live Presentation Timer drawer, F key toggling Fullscreen, and a dedicated Print / Save PDF button powered by a clean 16:9 @media print stylesheet (one crisp slide per landscape page with all UI chrome hidden). Highlights include Slide 07's Signature Interactive Channel-Mix Revenue Simulator (sliders for DTC Storefront %, Specialty Retail Partners %, Whole-Bean Subscription Attach %, and Boutique Hospitality % that dynamically compute 3-Year Projected Revenue, Blended Gross Margin %, LTV:CAC Ratio, and animate a multi-year SVG revenue stack chart).

- Audience: DTC brand founders, ecommerce growth leads, retail strategy consultants, and consumer product pitch teams.
- Goal: Fuse luxury Braun-meets-Kinfolk coffee hardware photography with a crisp, investor-ready interactive omnichannel strategy presentation that exports cleanly to PDF.
- Tone: Executive clarity, tactile industrial design authority, disciplined typography — zero generic slide clip-art or bloated bullet walls.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 600, italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all 11 slide definitions, speaker notes, variable defaults, customer segment data, unit economics numbers, channel-mix financial model parameters, retail expansion cities, and Q4 launch milestones in src/content.ts.
  - Download all 6 generated coffee-hardware photographs into public/images/ and reference via ./images/<file>.
  - Include a dedicated @media print stylesheet in src/index.css that hides all presentation chrome and renders every one of the 11 slides at crisp 16:9 landscape proportions (break-after: page).

## Variables
- [BRAND] — Coffee hardware brand (default: "Kettler & Brew"). Fictional specialty home-coffee brand
- [FLAGSHIP_SKU] — Hero product name (default: "Forma Precision Brewer"). Flagship countertop coffee equipment name
- [DECK_TITLE] — Presentation title (default: "Omnichannel Growth & Retail Strategy"). Executive strategy deck headline
- [TARGET_ARR] — 3-year revenue target (default: "$42M Target GMV"). Headline financial ambition
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ecommerce-brand-strategy-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Espresso Walnut `#1C1613` — Cover slide, dark hardware chapters, interactive simulator console & primary ink
- Warm Crema Oat `#F6F1E9` — Primary luminous editorial slide canvas
- Toasted Linen `#EAE1D3` — Subtle stat cards, comparison columns & table surfaces
- Roasted Terracotta `#C45D35` — Primary accent bars, revenue curve highlight, active channel markers & progress bar
- Brushed Brass `#C89D5C` — Secondary luxury data accent on dark Espresso Walnut slides
- Roast Umber `#5C4D44` — Secondary captions, axis labels & slide footnotes (AA contrast verified)

### Typography
- Slide display titles & hero metrics: Fraunces (OFL), weights 400/600
- Concise slide points, labels & speaker notes: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Slide index (01/11), LTV/CAC ratios, margins & timers: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Viewport-centered 16:9 slide stage (aspect-[16/9], max-w-[1280px]) surrounded by a calm Espresso Walnut presentation desk; strictly fits without internal overflow at 1440x900 desktop and cleanly adapts into swipeable full-height presentation cards on 390x844 mobile.
- Radius: Crisp editorial framing (6px-12px) with hairline 1px stone/brass rules and generous slide margins.
- Motion: Smooth directional slide crossfade/glide on keyboard or click navigation.
- Motion: Live SVG stacked revenue bars and animated KPI numerals inside Slide 07's Channel-Mix Simulator; honors prefers-reduced-motion.
- Imagery: Six cohesive medium-format specialty coffee industrial-design photographs: sculptural matte-black countertop espresso machine (Cover), minimalist gooseneck electric kettle with walnut handle, precision conical burr grinder detail, unbleached molded-pulp luxury unboxing packaging, sunlit flagship retail tasting bar interior, and warm morning pour-over ritual table.

## Pages & Sections
### [BRAND] — [DECK_TITLE] (`index.html`)
1. **Minimal Deck Control Bar & Shortcuts Overlay** — Subtle unobtrusive bottom control dock showing Prev/Next arrows, clickable slide indicator ('01 / 11'), thin Roasted Terracotta progress bar, Grid button ('G'), Speaker Notes + Live Timer toggle ('N'), Fullscreen ('F'), and 'Print / PDF' button calling window.print(). Keyboard handler supports ArrowLeft, ArrowRight, Space, Home, End, G, N, F, and Escape (ignored while editing inputs).
   Layout: Fixed bottom translucent control strip (hidden during @media print).
   Motion: Smooth progress bar width transition.
2. **Slides 01–04: Cover, Market Shift, Flagship Lineup & Customer Personas** — Slide 01 (Cover — Espresso Walnut dark slide): full-bleed right-aligned espresso machine photograph (./images/hero-espresso.webp), Fraunces title '[BRAND] · [DECK_TITLE]', subtitle featuring [FLAGSHIP_SKU] & [TARGET_ARR], mono confidential board deck tag. Slide 02 (The Countertop Shift — Warm Crema Oat): 3 oversized Fraunces market stat callouts ('68% Brew Specialty at Home', '$410 Avg Hardware Basket', '3.4x Consumable Attach') paired with morning pour-over ritual photo (./images/ritual-pourover.webp). Slide 03 (Core Hardware Ecosystem): crisp 3-column showcase with ./images/hero-espresso.webp ([FLAGSHIP_SKU] $640), ./images/kettle-studio.webp (Arc Gooseneck Kettle $195), and ./images/grinder-macro.webp (Burr-01 Precision Grinder $290) plus gross margin badges (58%–64%). Slide 04 (Three High-LTV Buyer Segments): clean 3-column architectural cards comparing Ritual Architects, Design Upgraders, and Boutique Hospitality Buyers with AOV, repeat rate, and acquisition channel.
   Layout: Each slide strictly proportioned for a crisp 16:9 frame with generous whitespace and <=60 words of punchy executive copy per slide.
   Motion: Crisp slide transition.
3. **Slides 05–08: Unit Economics, Packaging Craft, Interactive Channel-Mix Simulator & Retail Expansion Map** — Slide 05 (Unit Economics & LTV:CAC Bridge): clean SVG waterfall chart breaking down $640 AOV → 61% Gross Margin → $78 Blended CAC → 4.8x 24-Month LTV:CAC with consumable bean-subscription uplift. Slide 06 (Unboxing & Packaging Moat): editorial spread anchored by ./images/packaging-craft.webp showcasing zero-plastic molded pulp trays, embossed tasting booklet, and 18% lower freight volume. Slide 07 (SIGNATURE INTERACTIVE SLIDE — Omnichannel Revenue & Margin Simulator): Espresso Walnut interactive financial board with 4 tactile range sliders (DTC Web Mix %, Specialty Retail Doors count 20–180, Bean Subscription Attach Rate 15%–65%, Average Hardware AOV $320–$780) + 3 one-click Scenarios ('DTC-First', 'Balanced Omnichannel', 'Retail Scale') updating a crisp SVG 3-Year Revenue Stack Chart, Blended Gross Margin %, EBITDA Margin %, and Payback Months in real time. Slide 08 (North America & Europe Retail Flagship Map): code-drawn stylized SVG hub map pairing 6 target flagship cities with the sunlit tasting-bar interior photo (./images/retail-bar.webp).
   Layout: Slide 07 uses a clean 12-column split (5 cols tactile sliders + presets, 7 cols live SVG chart & 4 KPI tiles) fitting cleanly inside 16:9 without scroll.
   Motion: Real-time SVG bar height interpolation on Slide 07.
4. **Slides 09–11: Q4 Holiday Launch Calendar, Capital Allocation & Executive Summary** — Slide 09 (Seasonal Q4 & Holiday Launch Cadence): horizontal 4-quarter visual milestone track from Q1 Supply Tooling through Q4 Holiday Gift Box & Pop-Up Bars. Slide 10 (Growth Investment & Guardrails): clean 2-column capital allocation breakdown (40% Inventory & Tooling, 30% Creator & Retail Display, 20% R&D Gen-2 Grinder, 10% Working Reserve) with clear payback guardrails. Slide 11 (Closing Commitment — Espresso Walnut dark slide): distilled 3-point board takeaway, [TARGET_ARR] headline anchor, and clean closing contact line with one-click 'Print / Export PDF' & 'Restart Deck' actions.
   Layout: Consistent 16:9 editorial grid with numbered mono slide headers across all 11 slides.
   Motion: Clean slide transition.

## Assets
- image: Download https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/hero-espresso.webp to public/images/hero-espresso.webp — Sculptural matte-espresso and brushed steel countertop home espresso machine with warm walnut portafilter handle in moody architectural studio light (Cover & Lineup). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/kettle-studio.webp to public/images/kettle-studio.webp — Minimalist matte terracotta-charcoal electric gooseneck pour-over kettle with turned walnut handle on honed travertine counter (Product Lineup). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/grinder-macro.webp to public/images/grinder-macro.webp — Precision industrial-design studio photograph of a sleek matte anodized charcoal single-dose electric coffee grinder with knurled brass adjustment collar (Product Lineup). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/packaging-craft.webp to public/images/packaging-craft.webp — Editorial unboxing still-life of unbleached molded-pulp sustainable hardware packaging, terracotta kraft box, and matte stoneware tasting cup, strictly blank unbranded surfaces (Packaging Slide). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/retail-bar.webp to public/images/retail-bar.webp — Sunlit architectural specialty coffee hardware flagship retail showroom with fluted warm oak tasting bar, stoneware ceramics, and calm plaster walls (Retail Expansion Slide). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/ritual-pourover.webp to public/images/ritual-pourover.webp — Golden morning sunlight illuminating a handmade ribbed ceramic pour-over dripper steaming gently over a glass carafe on a travertine kitchen island (Market Shift Slide). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- icon: lucide-react (ISC) for chevron-left, chevron-right, layout-grid, sticky-note, maximize, printer, sliders, and trending-up icons.
- font: Self-hosted via @fontsource/fraunces, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not overcrowd slides with walls of text or vertical scrollbars inside a 16:9 desktop slide.
- Do not omit keyboard navigation (ArrowLeft/ArrowRight/Space/Home/End), G overview grid, N speaker notes + timer, F fullscreen, or 16:9 @media print PDF support.
- Do not reference any real coffee equipment brands or real retail chains.
- Do not render 'Template by VibeFather' or any VibeFather watermark/mention anywhere in the deck.
- Do not use bare directory links like href='./' — every internal link must be '#slide-1' or './index.html'.
- Do not load CDN fonts, external image URLs, or backend APIs; no source maps in dist/.
- Do not display specific calendar years like 2025 or 2026 on slides — use Year 1 / Year 2 / Year 3 and Q1–Q4.

---
— Prompt by VibeFather · https://vibefather.ai/t/ecommerce-brand-strategy-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
