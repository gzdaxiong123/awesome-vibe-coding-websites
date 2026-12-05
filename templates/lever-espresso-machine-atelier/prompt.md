# Lever Espresso Machine Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Milanese industrial-luxury flagship for [BRAND], a fictional mechanical lever espresso machine engineering house in [ATELIER_CITY]. Opens into a dramatic honed-basalt hero anchored by a mirror-brushed stainless-steel spring-lever espresso machine with oiled walnut handle and twin brass gauges (./images/hero-lever-espresso-basalt.webp) with deep obsidian negative space on the left framing Fraunces display typography, boiler thermal telemetry, and primary actions to the Interactive Extraction Curve Studio and Build Allocation Drawer. Flows through a Signature Interactive Lever Extraction Curve Simulator & Atelier Trim Configurator (select Lever Architecture Dual-Spring 9-Bar Classic / Direct Manual Variable Pressure / Twin-Group Studio, choose Roast Profile Light Nordic / Medium Milanese / Traditional Ristretto, pick Chassis Finish Brushed 316L Steel / Matte Obsidian / Raw Copper, and choose Wood Trim Italian Walnut / Smoked Oak / Ebony while watching a live animated SVG Bar-Pressure vs Seconds Extraction Curve redraw pre-infusion ramp, peak 9.2-bar plateau, natural spring pressure decay, thermal boiler mass kg, dry weight, allocation lead weeks, and bespoke price saved into a slide-over Allocation Dossier Drawer persisted in localStorage), a Three-Plate Engineering & Extraction Showcase (Naked Portafilter Golden Crema, Twin Analog Brass Pressure Gauges, CNC Naval Brass Thermo-Siphon Internals), a Walnut Portafilter Kit & Milanese Tasting Salon spread (./images/walnut-portafilter-kit.webp and ./images/milanese-tasting-bar.webp) with a 4-stage Bench-Calibration Protocol, and a Private Tasting Workshop & Allocation Inquiry Band.

- Audience: Luxury espresso hardware houses, bespoke industrial design manufacturers, specialty coffee engineering brands, and architectural hospitality specifiers.
- Goal: Project Milanese machining rigor, tactile spring-lever extraction authority, and timeless material permanence while converting collectors and cafés into configured build allocations.
- Tone: Architectural, precision-machined, sensory-rich, restrained — Milanese industrial engineering monograph meets ritual coffee bar.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 lever architectures with exact SVG extraction pressure curve coordinates (0–36s, 0–10 bar), 3 roast presets, 3 chassis metals, 3 wood trims, 3 numbered machine models, and 4 bench-calibration stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Espresso atelier name (default: "Leva Officina"). Fictional Milanese lever espresso engineering house name
- [ATELIER_CITY] — Engineering city (default: "Milan & Turin"). Fictional Italian workshop cities
- [HERO_HEADLINE] — Hero headline (default: "Nine bars of silence, milled from solid brass and steel."). 7-11 word industrial-luxury headline
- [MACHINE_BASE] — Starting machine price (default: "€5,400"). Starting numbered single-group lever machine price
- [ATELIER_EMAIL] — Workshop inquiry email (default: "officina@levaofficina.example"). Fictional engineering house email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/lever-espresso-machine-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/lever-espresso-machine-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/lever-espresso-machine-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
