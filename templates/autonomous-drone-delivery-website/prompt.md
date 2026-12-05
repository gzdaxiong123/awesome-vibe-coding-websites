# Autonomous Drone Delivery Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A modern B2B and municipal aviation website for [BRAND], a fictional autonomous medical and rural cold-chain drone delivery operator ([AIRFRAME_NAME]). Opens into a breathtaking golden-hour mountain-aviation hero photograph of a sleek white carbon-composite VTOL delivery aircraft lifting cleanly over an alpine valley, paired with Space Grotesk display typography and direct access to the Signature Interactive Flight-Corridor Coverage Simulator. Inside the Simulator, hospital logistics leads choose 1 of 3 regional dispatch hubs (Valley Regional Depot, Coastal Ferry Hub, Highland Medical Base), select a destination rural clinic on a richly drawn topographic SVG flight map, and drag a Cold-Chain Payload Weight slider (0.5 kg to 4.5 kg) — dynamically animating the parabolic flight arc, recalculating Autonomous Air ETA vs Mountain Road Van ETA (e.g. 11 min vs 64 min), Energy Used (kWh), Battery Reserve %, and CO2 Saved per 100 sorties. Includes an Interactive Airframe Telemetry & Redundancy Blueprint, Acoustic Noise Comparison Chart (62 dB at 40m vs delivery van & helicopter), 3 Partner Regional Health Network Case Studies, and a Municipal Pilot Deployment Inquiry Drawer persisted in localStorage.

- Audience: Autonomous aviation startups, hospital logistics directors, rural health networks, and municipal transport planners.
- Goal: Pair museum-grade aerospace industrial photography with a credible, interactive flight-corridor ROI and time-savings simulator that turns regional health leaders into pilot deployments.
- Tone: Calm Swiss-Nordic aerospace engineering, humanitarian medical clarity, zero military or hype clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all copy, variable defaults, 3 dispatch hubs, 6 destination clinics with real distances/road-vs-air formulas, airframe telemetry specs, noise comparison bars, and 3 partner clinic case studies in src/content.ts.
  - Download all 6 generated aviation photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Aviation company name (default: "StrataWing"). Fictional autonomous medical drone operator
- [AIRFRAME_NAME] — Flagship VTOL aircraft name (default: "SW-4 MedLift VTOL"). Fictional autonomous cargo aircraft model
- [HERO_HEADLINE] — Hero editorial headline (default: "Cold-chain diagnostics delivered across mountain corridors in eleven minutes."). 7-12 word crisp logistics headline
- [CRUISE_RANGE] — Round-trip range spec (default: "110 km Range"). Autonomous flight range metric
- [CONTACT_EMAIL] — Municipal partnerships email (default: "corridors@stratawing.example"). Fictional B2B partnerships email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/autonomous-drone-delivery-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/autonomous-drone-delivery-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/autonomous-drone-delivery-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
