# Tactile Audio Hardware Launch Page

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An industrial-minimalist tactile product launch page for [BRAND]'s fictional portable field-recorder and pocket synthesizer '[PRODUCT_MODEL]' (priced at [PRICE_USD], '[BATCH_LABEL]', tagline '[HERO_TAGLINE]'). The hero features a full playable precision hardware chassis rendered in SVG/CSS/Canvas with 3 draggable rotary knobs (synthesizing crisp Web Audio detent ticks as they rotate), physical latching toggle switches, tactile pad/key triggers with real procedural Web Audio synth/drum playback (starts strictly on click, always-visible audio mute toggle), and a live dot-matrix monochrome LCD oscilloscope canvas. Includes an interactive Anodized Colorway Picker updating the chassis finish live, Acoustic Engineering Specs with an exploded SVG blueprint, Modular Magnetic Accessories cards, Sound Engine Breakdown and a sticky Preorder Configuration Bar.

- Audience: Industrial design studios, consumer electronics startups, audio hardware makers and creative technologists launching flagship physical products.
- Goal: Create an unforgettable tactile product launch showcase where every dial, switch and sound pad responds physically under the cursor and finger.
- Tone: Swiss-German industrial precision, tactile craft, understated hardware confidence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Build a clean zero-dependency Web Audio synthesizer module (src/audioEngine.ts) that lazily creates AudioContext on first user click, provides mechanical rotary detent ticks, switch clacks, polyphonic chord/synth tones (modulated live by the Cutoff, Grit and Reverb knobs), percussion triggers and an AnalyserNode feeding the dot-matrix LCD canvas—respecting a global Mute toggle at all times.
  - Centralize all copy, acoustic specifications, 4 modular accessories, 3 anodized colorways and interactive synth presets in src/content.ts.

## Variables
- [BRAND] — Hardware maker brand (default: "Monoform"). Invented industrial audio brand
- [PRODUCT_MODEL] — Hardware model code (default: "PF-01 Field"). Short alphanumeric hardware model
- [PRICE_USD] — Launch price (default: "$389"). Unit retail price
- [HERO_TAGLINE] — One-line product statement (default: "Tactile pocket synthesizer & 32-bit field deck."). Concise industrial launch tagline
- [BATCH_LABEL] — Shipping batch label (default: "Batch 01 · Limited Run"). Batch availability indicator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-audio-hardware-launch-page in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tactile-audio-hardware-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
Inspired by Tactile Audio Hardware Launch Page — https://bencho.dev/
— Prompt by VibeFather · https://vibefather.ai/t/tactile-audio-hardware-launch-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
