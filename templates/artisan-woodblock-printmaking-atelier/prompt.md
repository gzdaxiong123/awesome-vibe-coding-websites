# Artisan Woodblock Printmaking Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Serene Kyoto-inspired mokuhanga woodblock printmaking flagship for [BRAND], a fictional hand-carved cherry-wood and kozo-washi edition house in [STUDIO_CITY]. Opens into a sunlit hinoki workbench hero anchored by a deeply carved abstract-wave mountain-cherry woodblock beside a bamboo-sheath baren and fresh indigo-and-ochre relief print (./images/hero-carved-cherry-woodblock.webp) with calm negative space on the left framing Fraunces display typography, block-pass metrics, and primary actions to the Interactive Multi-Block Registration Studio and Print Folio Drawer. Flows through a Signature Interactive Multi-Block Color Registration & Edition Studio (individually toggle 4 Carved Woodblock Passes: 01 Sumi Key Block / 02 Prussian Indigo Wave Pass / 03 Raw Ochre Horizon Pass / 04 Vermilion Mineral Accent, choose Kozo Washi Weight 42gsm Thin Kozo / 68gsm Museum Hosho / 90gsm Heavy Echizen, and pick Burnishing Pressure Whisper Bokashi / Crisp Solid while inspecting a live layered SVG Woodblock Print Registration Proof showing kento corner alignment marks, pigment translucency overlap, edition count, and folio price saved into a slide-over Print Folio Drawer persisted in localStorage), a Three-Plate Editions & Pigment Library (Damp Kozo Washi Drying Rails, Mineral Pigment Ceramic Bowls, Sunlit Hinoki Printmaking Studio), a Cherry-Wood Carving & Baren Burnishing Protocol (./images/cherry-woodblock-macro.webp and ./images/woodblock-gouges-linen.webp), and a Collector Folio & Artist Residency Inquiry Band.

- Audience: Fine-art woodblock printmaking ateliers, archival paper print publishers, contemporary gallery curators, and edition collectors.
- Goal: Illustrate multi-block kento registration precision, water-based mineral pigment translucency, and kozo fiber permanence while converting collectors into signed edition acquisitions and studio visits.
- Tone: Quiet, tactile, disciplined, atmospheric — sunlit Kyoto printmaking bench meets museum edition monograph.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 4 toggleable woodblock passes with mineral pigment SVG layers, 3 kozo paper weights, 2 bokashi pressure modes, 3 limited print editions, and 4 mokuhanga craft stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Printmaking atelier name (default: "Sakura & Kento"). Fictional Japanese-inspired woodblock printmaking studio name
- [STUDIO_CITY] — Workshop city (default: "Kyoto & Matsumoto"). Fictional Japanese woodblock printmaking workshop cities
- [HERO_HEADLINE] — Hero headline (default: "Seasoned mountain cherry carved to print living mineral color."). 7-10 word quiet printmaking craft headline
- [PRINT_BASE] — Starting edition price (default: "¥48,000"). Starting multi-block limited edition print price
- [STUDIO_EMAIL] — Folio desk email (default: "folio@sakurakento.example"). Fictional printmaking studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisan-woodblock-printmaking-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisan-woodblock-printmaking-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisan-woodblock-printmaking-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
