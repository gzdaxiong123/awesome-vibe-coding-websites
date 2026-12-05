# Local Secondhand Marketplace App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true responsive mobile-first neighborhood secondhand goods marketplace PWA for [BRAND] serving [NEIGHBORHOOD]. Strictly adheres to mobile-app craft standards: NEVER draw a fake phone bezel or device frame — the browser viewport IS the app. On mobile (<768px), renders a crisp native-feeling 4-destination bottom tab bar (Browse, Sell, Inbox, Profile) with >=44px touch targets and smooth bottom-sheet drawers; on tablet & desktop (>=768px), adapts into a sleek left navigation rail + spacious split catalog & item detail view. Pre-populated on first paint with 8 rich neighborhood listings backed by 6 cohesive daylight editorial photographs (mid-century oak armchair, vintage rangefinder camera, commuter steel bicycle, stoneware ceramics set, walnut vinyl turntable, handwoven wool rug). Features live search, Category pills (All, Furniture, Cameras, Bikes, Ceramics, Audio, Home), Max Distance slider (1–15 km), Condition filter (Mint, Gently Used, Vintage), one-tap heart Favorites, Item Detail view with a Make-an-Offer drawer that opens a live simulated Buyer-Seller Chat Thread in Inbox (with quick-reply offers and automated realistic seller counter/accept responses), and a step-by-step Post-an-Item Sell flow that publishes new items directly into Browse — all persisted in localStorage.

- Audience: Consumer marketplace startups, local circular-economy apps, neighborhood classifieds teams, and mobile PWA designers.
- Goal: Feel like an authentic, calm, Kinfolk-grade neighborhood resale app that works effortlessly on both mobile thumbs and desktop split screens.
- Tone: Warm, neighborly, trustworthy, clutter-free — zero sketchy classifieds noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (400, 500, 600, 700), @fontsource/fraunces (500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all seed listings, fictional neighbors, neighborhood distance zones, pre-populated Inbox conversation threads, and simulated seller reply logic cleanly organized in src/content.ts and src/mockMarketAdapter.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Marketplace app name (default: "Stoop & Pine"). Fictional local secondhand marketplace name
- [NEIGHBORHOOD] — Local area name (default: "Eastside & Harbor District"). Fictional neighborhood pickup area
- [TAGLINE] — Header subtitle (default: "Well-kept goods within a 15-minute walk."). Short local marketplace tagline
- [MEMBER_NAME] — Demo member name (default: "Hannah Lin"). Fictional signed-in neighbor name
- [SUPPORT_EMAIL] — Community email (default: "neighbors@stooppine.example"). Fictional community support email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/local-secondhand-marketplace-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Sunlit Chalk White `#FBF9F5` — Primary app canvas
- Warm Oat Surface `#F1ECE3` — Left rail, filter chips, seller cards & chat bubbles
- Forest Moss `#1F5C45` — Primary action buttons, active tab indicator & verified neighbor badge
- Terracotta Offer `#C95B3C` — Price drop / Make-an-Offer highlight, unread dot & saved favorite heart
- Charcoal Ink `#1A1D1B` — Primary high-contrast headings & item prices
- Warm Stone Border `#E3DDD2` — Clean 1px card hairlines & tab bar borders

### Typography
- Brand wordmark & warm editorial section greetings: Fraunces (OFL), weights 500/600
- Product cards, filter chips, chat & sell wizard UI: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Prices, pickup km radius & timestamps: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Viewport-native app shell: mobile (<768px) uses single/two-column feed with 72px bottom tab safe padding; desktop (>=768px) renders a 220px left rail + fluid catalog grid + sticky 400px right Item Detail / Offer inspector panel.
- Radius: Tactile 14px photo cards, 12px drawers, full-pill condition & category filters.
- Motion: Smooth bottom-sheet slide-up on mobile and crisp split-pane crossfade on desktop.
- Motion: Tactile heart favorite bounce and instant chat bubble appearance; honors prefers-reduced-motion.
- Imagery: Six cohesive daylight editorial photographs of pre-loved design objects photographed on warm neutral limestone/oak surfaces: sculpted oak armchair, vintage silver rangefinder camera, forest-green steel commuter bicycle, matte stoneware ceramic vessels, minimalist walnut vinyl turntable, and handwoven terracotta-and-cream wool rug.

## Pages & Sections
### [BRAND] — Neighborhood Secondhand Marketplace (`index.html`)
1. **Adaptive PWA Navigation Shell (No Fake Phone Bezel)** — Mobile (<768px): sleek 56px top location header ([BRAND] + [NEIGHBORHOOD] radius chip + Search toggle) and fixed 64px bottom tab bar with 4 destinations (Browse, Sell, Inbox with live unread badge, Profile) with >=44px touch targets. Desktop (>=768px): clean 220px Warm Oat left rail with [BRAND] mark, 4 nav destinations, member summary ([MEMBER_NAME]), and instant '+ Post Item' CTA.
   Layout: Full viewport native web-app shell (100dvh, zero phone mockup frame, zero horizontal overflow at 390px and 1440px).
   Motion: Crisp active Forest Moss pill indicator.
2. **Browse Feed & Filter Bar + Live Item Detail / Make-an-Offer Drawer** — Pre-populated with 8 well-crafted local listings backed by the 6 cohesive photos (each showing crisp 4:3 photo, title, mono price, condition badge — Mint / Gently Used / Vintage — walking distance e.g. '0.6 km · Oak St', and favorite heart toggle). Top filter controls: search input, scrollable Category pills, Condition filter, and Max Distance slider (1–15 km) with instant result count. Clicking any item opens the Item Detail panel (split right pane on desktop; slide-up sheet on mobile) showing full notes, pickup window, verified neighbor card, Save button, and 'Make an Offer' button that opens a quick price slider + note composer and immediately spawns/opens a live chat thread in Inbox.
   Layout: Responsive 2-column grid on mobile/tablet and split catalog + detail pane on desktop.
   Motion: Smooth drawer transition and live filter count update.
3. **Step-by-Step Sell Listing Creator** — Clean 3-step posting flow: Step 1 (Pick a crisp studio placeholder photo or item category), Step 2 (Title, Asking Price, Condition pill, Pickup Neighborhood, Honest Condition Notes), Step 3 (Preview Listing Card & Publish). Publishing immediately prepends the new listing to Browse and persists to localStorage with a 'Listed in [NEIGHBORHOOD]' toast.
   Layout: Centered 640px focused sheet with step progress indicator.
   Motion: Clean step transition.
4. **Live Simulated Buyer-Seller Inbox & Neighbor Profile** — Inbox view comes pre-populated with 2 realistic local pickup conversations plus any new threads created via Make-an-Offer. Sending a message or tapping quick-offer chips ('Can pick up today?', 'Offer -10%', 'Is it still available?') appends the message and triggers a realistic simulated neighbor reply after 650ms (persisted in localStorage). Profile view shows [MEMBER_NAME]'s verified neighbor badge, Saved Favorites grid (click to open detail or unsave), My Active Listings (with Mark as Sold toggle), and local pickup safety tips + [SUPPORT_EMAIL].
   Layout: Split thread list + active conversation on desktop; clean list-to-thread toggle on mobile.
   Motion: Instant message bubble append with subtle typing indicator.

## Assets
- image: Download https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-armchair.webp to public/images/item-armchair.webp — Daylight editorial photograph of a pre-loved mid-century sculpted solid oak lounge armchair with woven linen cushion (Browse listing). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-camera.webp to public/images/item-camera.webp — Daylight editorial photograph of a classic unbranded brushed-silver 35mm rangefinder film camera with tan leather strap on travertine stone (Browse listing). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-bicycle.webp to public/images/item-bicycle.webp — Daylight editorial photograph of a well-kept matte forest-green steel city commuter bicycle with honey leather saddle leaning against warm sunlit plaster wall (Browse listing). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-ceramics.webp to public/images/item-ceramics.webp — Daylight editorial photograph of a nested set of four handmade speckled stoneware ceramic bowls and pitcher on an oak credenza (Browse listing). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-turntable.webp to public/images/item-turntable.webp — Daylight editorial photograph of a minimalist walnut-plinth belt-drive vinyl turntable with matte black aluminum platter on sunlit linen cabinet (Browse listing). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-rug.webp to public/images/item-rug.webp — Daylight editorial photograph of a neatly folded and partially unrolled handwoven wool flatweave rug in warm terracotta, cream, and sage stripes on pale oak floorboards (Browse listing). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- icon: lucide-react (ISC) for search, compass, plus-circle, message-circle, user, heart, map-pin, sliders, and check icons.
- font: Self-hosted via @fontsource/plus-jakarta-sans, @fontsource/fraunces, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- NEVER wrap the app in a fake phone bezel, notch, or device mockup frame — the browser viewport IS the app.
- Do not reference any real resale platforms, classifieds brands, or trademarked camera/furniture brands.
- Do not start with empty lists or blank onboarding screens — first paint must show rich neighborhood listings.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere in the app.
- Do not use bare directory links like href='./' — keep all navigation cleanly in-app or '#section'.
- Do not load external CDN fonts, external image URLs, or backend APIs; no source maps in dist/.
- Do not display copyright years or specific calendar years on cards or timestamps.

---
— Prompt by VibeFather · https://vibefather.ai/t/local-secondhand-marketplace-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
