# Cafe Boba Mobile Ordering App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true full-bleed responsive mobile-first specialty coffee and boba tea pickup ordering PWA called [BRAND] ('[STORE_LOCATION]'), spotlighting signature drink '[HERO_DRINK]' and '[LOYALTY_CLUB]'. Mobile uses a clean 4-tab bottom bar (Order, Rewards, Orders, Profile); desktop uses a clean top bar + spacious menu grid + sticky right Order Bag & Active Queue rail (never a fake phone frame). Anchored by 6 cohesive studio beverage & pastry photographs (each used uniquely on the menu with zero adjacent repeated photos!). Includes category jump pills, an interactive Drink Customization Bottom Sheet/Modal (size, hot/iced, ice level, sweetness %, milk swap, toppings with live price calculation), an interactive 8-stamp Loyalty Card, persistent localStorage Order Bag & mock Checkout, and an animated Live Pickup Queue Ticket screen ('#A-204 · Crafting -> Ready').

- Audience: Specialty cafes, matcha bars, boba tea brands, food-tech builders and hospitality designers shipping mobile pickup apps.
- Goal: Deliver an appetizing, tactile pickup ordering PWA starter with realistic drink customization and pickup tracking ready out of the box.
- Tone: Warm artisanal cafe hospitality, crisp modern clarity, appetizing studio polish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/plus-jakarta-sans (600, 700, 800), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 6 cohesive beverage & pastry webp photographs from Assets into public/assets/ and load them strictly via relative ./assets/<file> paths.
  - Store the 6 unique flagship photo menu items, customization options & upcharges, loyalty stamp rewards and 2 seeded past orders in src/content.ts; pre-seed 1 customizable item in the Order Bag and an active sample pickup ticket option persisted in localStorage.

## Variables
- [BRAND] — Cafe & tea house name (default: "Sora Tea & Espresso"). Invented specialty cafe/boba name
- [STORE_LOCATION] — Pickup location & ETA (default: "Capitol Hill · Pickup in 4 min"). Compact store pickup bar subtitle
- [HERO_DRINK] — Signature seasonal drink (default: "Ceremonial Oat Matcha Cloud"). Featured hero drink name
- [LOYALTY_CLUB] — Loyalty program title (default: "Leaf & Bean Stamp Card"). Name of 8-stamp rewards club
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cafe-boba-mobile-ordering-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cafe-boba-mobile-ordering-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cafe-boba-mobile-ordering-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
