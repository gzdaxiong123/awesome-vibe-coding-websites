# Architectural Thermal Spa Retreat

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Hushed architectural luxury flagship for [BRAND], a fictional Nordic-Japanese thermal bathhouse and cedar sauna sanctuary in [LOCATION]. Opens into a breathtaking atmospheric hero anchored by full-bleed photography of a steaming dark basalt pool framed by charred timber walls, serene serif typography, live spring water temperature strip (`41°C Thermal · 88°C Cedar Sauna · 7°C Cold Plunge`), and instant access to the Ritual Circuit Planner and Soaking Pass Reservation Drawer. Flows through a Three-Chamber Architectural Tour (Thermal Basalt Hall, Slatted Hinoki Sauna, Open-Air Cold Plunge Courtyard & Tea Lounge), a signature Interactive Thermal Circuit Planner (select Ritual Pace — Restorative 60m, Nordic Contrast 90m, Deep Twilight 120m — to inspect exact temperature transitions, physiological guidance, and run a calm interactive phase countdown timer), an Architectural Material Dossier (Shou Sugi Ban Cedar, Honed Volcanic Basalt, Spring Mineral Telemetry), Seasonal Soaking Pass & Private Suite Cards opening a slide-over Reservation Drawer (date window, guest count 1–4, pass selection, botanical tea pairing, persisted in localStorage with instant booking folio code), and Quiet Etiquette FAQ.

- Audience: Architectural bathhouses, luxury wellness resorts, boutique Nordic saunas, ryokan thermal retreats, and hospitality architects.
- Goal: Evoke tactile quietude, warm cedar steam, and Peter Zumthor-grade architectural stillness that turns visitors into high-intent soaking reservations.
- Tone: Whispered, architectural, elemental, deeply restorative — zero wellness cliches or loud spa discounts.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all sanctuary variables, 3 thermal circuit rituals with phase durations/temperatures, 4 architectural material specs, soaking pass tiers, botanical add-ons, and etiquette FAQs in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Sanctuary name (default: "Kuro & Cedar"). Fictional architectural bathhouse name
- [LOCATION] — Sanctuary location (default: "Hood River Gorge · Pacific Northwest"). Fictional scenic location
- [HERO_HEADLINE] — Hero headline (default: "Architecture shaped by steam, dark basalt, and quiet water."). 6-10 word serene architectural headline
- [DAY_PASS_PRICE] — Soaking pass starting price (default: "$95"). Starting soaking pass price string
- [CONCIERGE_EMAIL] — Sanctuary concierge email (default: "sanctuary@kurocedar.example"). Fictional reservation email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architectural-thermal-spa-retreat in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architectural-thermal-spa-retreat?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architectural-thermal-spa-retreat · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
