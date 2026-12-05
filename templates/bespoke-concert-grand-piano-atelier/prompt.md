# Bespoke Concert Grand Piano Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Luminous European concert-atelier flagship for [BRAND], a fictional hand-built alpine spruce concert grand piano workshop in [ATELIER_CITY]. Opens into a sunlit lime-plaster recital hero anchored by an unbranded satin-ebony concert grand piano with raised lid revealing golden cast-bronze harp and pale spruce soundboard (./images/hero-concert-grand-piano.webp) with calm pale negative space on the left framing Cormorant Garamond display typography, string-tension readouts, and primary actions to the Interactive Harmonic Overtones Studio and Instrument Dossier Drawer. Flows through a Signature Interactive Harmonic Overtones & Touch-Weight Studio (select Piano Length 188cm Salon / 225cm Chamber / 278cm Concert Grand, Soundboard Timber Val di Fiemme Alpine Spruce / Bavarian High-Altitude Spruce, and Hammer Voicing Warm Lyric / Balanced Recital / Brilliant Symphonic while plotting a live SVG Harmonic Overtone Decay Curve across partials 1–8 alongside string tension tonnes, key down-weight grams 48g–54g, soundboard crown mm, and bespoke commission quote saved into a slide-over Instrument Dossier Drawer persisted in localStorage), a Three-Plate Acoustics & Craft Gallery (Copper-Wound Bass Strings & Bronze Harp Macro, Virgin Merino-Wool Hammer Action, Sunlit Chamber Recital Loft), an Alpine Spruce Soundboard & Voicing Bench Protocol (./images/alpine-spruce-soundboard.webp and ./images/voicing-tools-bench.webp), and a Private Recital Room Audition & Selection Inquiry Band.

- Audience: Bespoke concert grand piano workshops, recital hall acoustic directors, conservatory pianists, and architectural acoustic studios.
- Goal: Celebrate high-altitude alpine spruce resonance, hand-voicing nuance, and generational rim craftsmanship while converting pianists and halls into private recital auditions and bespoke instrument commissions.
- Tone: Resonant, architectural, contemplative, exact — Viennese recital loft meets alpine timber acoustics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 grand piano models (188/225/278 cm) with harmonic decay curves, 2 alpine spruce soundboards, 3 voicing profiles, 3 acoustic showcase plates, and 4 piano-making stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Piano atelier name (default: "Klang & Fichte"). Fictional European concert grand piano maker name
- [ATELIER_CITY] — Workshop city (default: "Graz & Innsbruck"). Fictional Alpine European piano-building cities
- [HERO_HEADLINE] — Hero headline (default: "High-altitude spruce voiced by hand for living resonance."). 7-10 word poetic acoustic craft headline
- [PIANO_BASE] — Starting salon grand price (default: "€118,000"). Starting 188cm hand-built salon grand commission price
- [ATELIER_EMAIL] — Recital room email (default: "audition@klangfichte.example"). Fictional piano atelier audition email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-concert-grand-piano-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-concert-grand-piano-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-concert-grand-piano-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
