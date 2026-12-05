# Bespoke Acoustic Luthier Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Museum-grade editorial atelier website for [BRAND], a fictional master acoustic luthier studio in [ATELIER_CITY] crafting hand-carved concert string instruments. Opens into a dramatic chiaroscuro full-bleed hero anchored by a macro photograph of a carved amber oil-varnished violin scroll (./images/hero-violin-scroll.webp) with calm left walnut-shadow breathing room for Fraunces display typography, tonewood provenance markers, and primary paths to the Tonewood Resonance Comparator and Custom Commission Waitlist. Flows through a Signature Interactive Tonewood Acoustic Resonance Comparator (click across 4 aged tonewoods — Val di Fiemme Spruce, Bosnian Flame Maple, Western Red Cedar, Madagascar Rosewood — watching a live 5-band SVG Harmonic Resonance Curve smoothly morph across Fundamental Warmth, Overtone Shimmer, Hall Projection, Sustain Decay, and Bow/Pluck Attack alongside density kg/m³, sound velocity m/s, and ideal instrument pairing), a Curated Instrument Bench Archive (filterable by Violin, Classical Guitar, Cello, Viola, with varnish coat specs, body length, and interactive 'Configure Commission' button feeding a slide-over Commission Waitlist Drawer persisted in localStorage), a Three-Chapter Bench Craft Spread (Carving & Graduating, Natural Oil Varnish, Acoustic Chamber Voicing), an Air-Dried Timber Vault Ledger (listing split billets, air-seasoned years, and reserve status with zero specific calendar dates), and Private Listening Room Appointment details.

- Audience: Independent master luthiers, fine acoustic guitar and violin makers, artisanal musical instrument workshops, and bespoke heritage craft studios.
- Goal: Convey quiet mastery, acoustic science, and museum-caliber woodworking beauty while converting concert musicians into private listening-room appointments and custom instrument commissions.
- Tone: Chiaroscuro, reverent, tactile, acoustically precise — Cremona workshop bench meets fine chamber hall.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all brand variables, 4 tonewood acoustic datasets (with harmonic response curves, density, sound velocity), 4 bespoke instrument models, 3 bench craft stages, and 5 timber vault billet rows in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Luthier studio name (default: "Bottega Bellini"). Fictional acoustic luthier atelier name
- [ATELIER_CITY] — Workshop city (default: "Brescia, Northern Italy"). Fictional European or artisan craft city
- [HERO_HEADLINE] — Hero headline (default: "Carved by hand from thirty-year Alpine spruce."). 6-10 word poetic craft display headline
- [COMMISSION_BASE] — Starting commission fee (default: "€14,500"). Starting bespoke instrument commission price
- [ATELIER_EMAIL] — Atelier inquiry email (default: "bench@bottegabellini.example"). Fictional workshop inquiry email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-acoustic-luthier-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-acoustic-luthier-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-acoustic-luthier-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
