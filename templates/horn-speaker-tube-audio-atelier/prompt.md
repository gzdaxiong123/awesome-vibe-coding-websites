# Horn Speaker & Tube Audio Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Warm audiophile craft flagship for [BRAND], a fictional horn loudspeaker and vacuum-tube amplifier atelier in [STUDIO_CITY]. Opens into a golden-twilight cedar listening room hero anchored by a monumental oiled-walnut and stacked Baltic-birch exponential horn speaker (./images/hero-birch-horn-speaker.webp) with calm smoked-walnut negative space on the left framing Fraunces display typography, 101dB sensitivity readouts, and primary actions to the Interactive Room Acoustics Configurator and Audition Dossier Drawer. Flows through a Signature Interactive Listening Room Acoustics & Tube Pairing Configurator (slide Room Area 18–65 m², pick Horn Architecture Compact Coaxial 96dB / Reference Birch Tractrix 101dB / Twin-Bass Field-Coil 104dB, choose Tube Topology 300B 8W SET / 2A3 3.5W Triode / KT88 28W Push-Pull, and select Timber Veneer Oiled Walnut / Smoked Oak / Baltic Birch while updating a live SVG Frequency-Response 28Hz–22kHz & Dispersion Plot, headroom SPL dB, sensitivity efficiency, lead weeks, and bespoke pair estimate saved into a slide-over Listening Dossier Drawer persisted in localStorage), a Three-Plate Craft & Metallurgy Monograph (Glowing 300B Triode Filaments, Point-to-Point Silver Turret Wiring, Laminated Birch Horn Throat Craft), a Stepped Attenuator & Tokyo-Copenhagen Listening Salon section (./images/stepped-attenuator-panel.webp and ./images/japanese-listening-salon.webp) with a 4-stage 120-Hour Burn-In Protocol, and a Private Listening Audition Band.

- Audience: Bespoke hi-fi loudspeaker makers, audiophile tube amplifier workshops, listening-bar architects, and luxury acoustic craft houses.
- Goal: Convey warm triode intimacy, hand-laminated acoustic woodcraft, and precision point-to-point electronics while converting audiophiles and architects into room-matched audition dossiers.
- Tone: Warm, hushed, resonant, analog-exact — Tokyo jazz-kissa intimacy meets Danish cabinetmaking.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 horn architectures, 3 tube amplifier topologies, 3 timber finishes, SVG frequency-response curve points, 3 reference systems, and 4 workshop calibration stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Audio atelier name (default: "Klang & Kissa"). Fictional Japanese-Danish horn audio studio name
- [STUDIO_CITY] — Workshop cities (default: "Kyoto & Aarhus"). Fictional horn and tube workshop cities
- [HERO_HEADLINE] — Hero headline (default: "Birch acoustic horns voiced for single-ended triode warmth."). 7-10 word evocative audio craft headline
- [SYSTEM_BASE] — Starting system price (default: "€14,800"). Starting bespoke horn pair or integrated 300B system price
- [STUDIO_EMAIL] — Listening room email (default: "listening@klangkissa.example"). Fictional studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/horn-speaker-tube-audio-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/horn-speaker-tube-audio-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/horn-speaker-tube-audio-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
