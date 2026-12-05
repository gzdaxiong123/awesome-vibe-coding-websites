# Boutique Stay Booking Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true responsive mobile-first boutique hotel, design cabin, and hot-spring villa booking web app (PWA) for [BRAND], curating architectural stays along [REGION]. Strictly NO fake phone bezel or device frame — the viewport itself is the app. On mobile (< 768px), displays a crisp sunlit search header, scrollable architectural category pills (All, Cabins, Coastal, Design Lofts, Hot Springs), curated stay feed cards with 6 unique architectural photographs, and a fixed 4-tab native bottom bar (Explore, Trips, Wishlist, Profile) with >= 44px touch targets. On tablet/desktop (>= 768px), transforms into a sleek left navigation rail + split view pairing the curated stay cards alongside a finely crafted interactive stylized SVG Coastal Map with live price pins (clicking or hovering any pin highlights and focuses that stay!). Tapping any stay opens a rich Stay Detail Drawer/View with full photography, architectural highlights, amenities grid, custom SVG editorial host portrait (never an initials circle), interactive Dual-Date Check-In/Check-Out Calendar with live nightly + cleaning + coastal tax calculator, guest count picker, and an Instant Reserve button that saves a confirmed trip into localStorage and displays a scannable Digital Check-In Boarding Pass with door code, check-in window, and crisp SVG QR code.

- Audience: Hospitality startups, boutique villa collectives, travel founders, and indie builders launching curated booking apps or mobile-first PWAs.
- Goal: Deliver an unmistakable architectural hospitality experience on both 390px mobile and 1440px desktop with real end-to-end search, map-pin sync, pricing calculation, wishlist persistence, and digital check-in passes.
- Tone: Sunlit, serene, editorial hospitality, warm architectural authority.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all copy, variable defaults, 6 architectural stays (each mapped 1:1 to its own photograph and SVG map coordinates), calendar pricing rules, pre-seeded upcoming trip boarding pass, and host profiles in src/content.ts.
  - Isolate localStorage persistence (reservations, wishlist IDs, traveler preferences) inside src/lib/storage.ts.
  - Download all 6 generated architectural photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Booking brand name (default: "Hearthstay"). Fictional boutique hospitality app name
- [REGION] — Featured travel region (default: "Pacific & Aegean Coasts"). Curated destination region
- [TAGLINE] — App discovery subtitle (default: "Architectural cabins, coastal lofts, and quiet retreats."). Short editorial tagline
- [CURRENCY] — Display currency symbol (default: "$"). Currency symbol for nightly rates
- [MEMBER_NAME] — Default sample traveler (default: "Clara Lindqvist"). Fictional logged-in sample guest name
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/boutique-stay-booking-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/boutique-stay-booking-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/boutique-stay-booking-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
