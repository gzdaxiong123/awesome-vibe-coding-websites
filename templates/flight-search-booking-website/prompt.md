# Flight Search Booking Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A complete, editorial flight search and end-to-end booking website for [BRAND], a fictional boutique international carrier based out of [HOME_HUB]. Opens into a full-bleed golden-hour aviation hero photograph overlooking sunlit clouds above a coastal horizon, with an immediately usable glassmorphic Flight Search Engine (toggle Round-Trip / One-Way / Multi-City, swap Origin/Destination IATA codes across 4 curated flagship routes — Lisbon LIS, Kyoto KIX, Reykjavik KEF, Zurich ZRH — select passengers & Cabin Class: Signature Suite vs Essential Main). Below the fold flows seamlessly into an Interactive 7-Day Flexible Date Fare Matrix (click any date cell to recalculate fares), Filterable Live Flight Results (filter by Nonstop / 1 Stop, Departure Time window, and Cabin Class), a Signature Interactive SVG Aircraft Cabin Seat-Map Selector (detailed A321-style fuselage diagram with clickable 1-2-1 Signature Business lie-flat seats in Champagne Brass and 2-3-2 Essential Main seats showing seat pitch, window/aisle tag, occupied seats, and live seat-upgrade fare delta), Baggage & Nordic/Mediterranean Dining Add-Ons, and a Passenger Checkout & Printable Digital Boarding Pass generator (with crisp SVG barcode, gate/seat/boarding-group readout, @media print styling, and localStorage booking persistence).

- Audience: Boutique airlines, travel booking platforms, luxury hospitality operators, and aviation UX teams.
- Goal: Elevate typically noisy flight search interfaces into a serene, Monocle-grade booking flagship with real multi-step seat-map and boarding-pass interactivity.
- Tone: Calm Swiss-European hospitality, aviation precision, tactile clarity — zero blinking countdown timers or discount-aggregator clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 600, italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all copy, variable defaults, 4 editorial destinations mapped 1:1 to their photographs, 7-day fare matrix prices, 8 realistic flight itineraries, cabin seat-map occupancy & pricing layout, dining/baggage add-ons, and sample passenger defaults in src/content.ts.
  - Download all 6 generated aviation and destination photographs into public/images/ and reference via ./images/<file>.
  - Add a clean @media print rule so clicking 'Print Boarding Pass' prints only the crisp boarding pass ticket.

## Variables
- [BRAND] — Airline name (default: "Vespera Air"). Fictional boutique airline name
- [HOME_HUB] — Primary hub city & IATA (default: "Zurich (ZRH)"). Departure hub airport
- [HERO_HEADLINE] — Hero editorial headline (default: "Unhurried long-haul flights designed like a quiet hotel."). 6-10 word poised travel headline
- [CARRIER_CODE] — 2-letter flight prefix (default: "VS"). Fictional 2-letter flight number code
- [CONCIERGE_EMAIL] — Travel desk email (default: "desk@vesperaair.example"). Fictional concierge email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/flight-search-booking-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/flight-search-booking-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/flight-search-booking-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
