# Fine-Paper & Letterpress Bindery

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Archival editorial flagship for [BRAND], a fictional botanical cotton-rag paper mill, cast-iron letterpress atelier, and hand-stitched monograph bindery in [PRESS_CITY]. Opens into a quiet raking-light hero showcasing thick handmade deckle-edge cotton sheets, a linen monograph, and a vermilion seal stone on pale oak (./images/hero-deckle-cotton-folio.webp) with calm left unbleached-linen negative space framing Fraunces display typography, cotton-rag archival metrics, and primary actions to the Interactive Edition Specifier and Sample Swatch Drawer. Flows through a Signature Interactive Paper Stock & Letterpress Edition Specifier (switch 3 Mill Stocks — 600gsm Pure Cotton Rag, 240gsm Translucent Kozo Mulberry, 420gsm Flax Deckle — choose 3 Impression Methods — Deep Blind Deboss 420µm, Two-Color Carbon & Vermilion, Heated Brass Foil — and select 3 Bindery Stitches — Exposed Linen Kettle-Stitch, Four-Hole Stab Binding, Archival Clamshell Portfolio — plus Edition Run 25 / 100 / 250 copies while watching a crisp tactile SVG Folio & Deboss Depth Blueprint update sheet texture, deckle edge profile, bite depth in microns, neutral pH 7.4 archival longevity, press setup hours, and edition quote saved into a slide-over Swatch & Print Dossier Drawer persisted in localStorage), a Three-Plate Press & Bindery Archive (Blind-Debossed 600gsm Relief Macro, Cast-Iron Platen Letterpress, Exposed Kettle-Stitch Linen Spine), a Mill-to-Bindery Craft Process pairing the Brass Type Case (./images/brass-type-case.webp) and Timber Paper-Drying Loft (./images/paper-drying-loft.webp), and a Sample Swatch Folio & Monograph Commission Band.

- Audience: Fine-art printers, bespoke stationery and monograph publishers, architectural monograph studios, bookbinders, and luxury hospitality brands commissioning tactile print collateral.
- Goal: Evoke the physical weight, cotton fiber grain, and rhythmic silence of letterpress printing and hand bookbinding while converting publishers and designers into configured print-run and sample-folio requests.
- Tone: Tactile, archival, hushed, calligraphic-precise — Kyoto washi mill meets Italian cotton rag printshop.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 paper stocks with gsm/pH/caliper specs, 3 impression methods with micron bite depth, 3 hand-binding stitches, 3 curated archival editions, and 4 mill-to-bindery stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Paper mill & bindery name (default: "Karta & Platen"). Fictional cotton paper mill and letterpress bindery name
- [PRESS_CITY] — Printshop city (default: "Kyoto & Bologna"). Fictional paper mill and press cities
- [HERO_HEADLINE] — Hero headline (default: "Hand-pulled cotton rag pressed with enduring iron relief."). 6-10 word tactile editorial headline
- [EDITION_BASE] — Starting edition price (default: "€1,450"). Starting 25-copy bespoke monograph or invitation edition price
- [PRESS_EMAIL] — Bindery inquiry email (default: "colophon@kartaplaten.example"). Fictional printshop email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fine-paper-letterpress-bindery in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/fine-paper-letterpress-bindery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/fine-paper-letterpress-bindery · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
