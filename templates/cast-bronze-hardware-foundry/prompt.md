# Cast-Bronze Hardware Foundry

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Sculptural foundry flagship for [BRAND], a fictional architectural sand-cast silicon-bronze hardware house in [FOUNDRY_CITY]. Opens into a raking-daylight architectural hero anchored by a fluted dark oil-rubbed cast-bronze monolithic door pull mounted on honed pale travertine and oak (./images/hero-cast-bronze-pull.webp) with calm left limestone negative space framing Fraunces display typography, C65500 silicon-bronze alloy metrics, and primary actions to the Interactive Living Patina Studio and Architect Sample Box Drawer. Flows through a Signature Interactive Living Patina Aging Timeline & Hardware Specifier (scrub a 0-to-25 Year Living Oxidation Slider, select Hardware Piece 1200mm Pivot Pull / Weighted Mortise Lever / Fluted Cabinet Bar, pick Living Patina Burnished Silicon Bronze / Oil-Rubbed Umber / Coastal Verdigris / Raw White Bronze, and choose Door Substrate Honed Travertine / Charred Oak / Pale Plaster while watching a live SVG Architectural Door Elevation & 25-Year Patina Color Shift Preview morph bronze surface tone, solid cast weight kg, projection clearance mm, foundry lead weeks, and trade unit price saved into a slide-over Spec Binder Drawer persisted in localStorage), a Three-Plate Foundry & Realized Architecture Monograph (1,080°C Molten Bronze Crucible Pour, Five-Plate Living Patina Spectrum Board, Museum Travertine & Bronze Handrail), a Green-Sand Molding & Hand-Chasing Bench section (./images/sand-cast-levers-bench.webp and ./images/bronze-cabinet-hardware.webp) with a 4-stage Foundry Protocol, and an Architect Sample Box & Specification Band.

- Audience: Architectural hardware foundries, bespoke metal fabricators, residential and museum architects, and luxury interior specifiers.
- Goal: Project solid sand-cast material gravitas, living patina authenticity, and architectural schedule precision while converting specifiers into configured hardware binders and patina sample boxes.
- Tone: Sculptural, mineral-grounded, tactile, architectural-exact — European bronze foundry meets museum monograph.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 hardware forms with architectural mm dimensions, 4 living bronze patinas with 0/5/15/25-year hex oxidation keyframes, 3 door substrates, 3 realized architectural commissions, and 4 foundry casting stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Bronze foundry name (default: "Fonderie Brume"). Fictional architectural cast-bronze foundry name
- [FOUNDRY_CITY] — Foundry location (default: "Antwerp & Verona"). Fictional European bronze foundry cities
- [HERO_HEADLINE] — Hero headline (default: "Solid sand-cast bronze that records every passing hand."). 7-10 word tactile architectural headline
- [PULL_BASE] — Starting lever set price (default: "€640"). Starting weighted mortise lever or pull trade price
- [FOUNDRY_EMAIL] — Trade specification email (default: "spec@fonderiebrume.example"). Fictional foundry inquiry email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cast-bronze-hardware-foundry in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cast-bronze-hardware-foundry?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cast-bronze-hardware-foundry · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
