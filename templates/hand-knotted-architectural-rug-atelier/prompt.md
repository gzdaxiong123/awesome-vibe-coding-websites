# Hand-Knotted Architectural Rug Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Serene architectural textile flagship for [BRAND], a fictional hand-knotted Tibetan wool and raw silk rug weaving house in [STUDIO_CITIES]. Opens into a sunlit brutalist gallery hero anchored by a monumental sculptural relief wool rug in raw ecru and slate-indigo (./images/hero-sculptural-wool-rug.webp) with calm uncluttered plaster negative space on the left framing Fraunces display typography, knot-density specs, and primary actions to the Interactive Loom & Acoustic Studio and Architect Swatch Box Drawer. Flows through a Signature Interactive Loom Knot-Density & Acoustic Pile Studio (select Knot Density 100 / 150 / 200 KPSI, Fiber Blend 100% Highland Wool / 70% Wool + 30% Raw Mulberry Silk / Undyed Raw Boucle, Relief Profile Flat Loop / Sculpted High-Low Cut / Cathedral Rib, and Custom Room Size 200x300 / 250x350 / 300x400 cm while rendering a live SVG pile-height relief cross-section and room acoustic absorption NRC curve, total hand-tied knot count, loom weeks, and trade price saved into a slide-over Architect Swatch Box Drawer persisted in localStorage), a Three-Plate Architectural Editions Gallery (Wool & Raw Silk Pile Relief, Botanical Dye Skein Library, Sunlit Architectural Salon Installation), a Cedar Loom & Hand-Carving Craft Protocol (./images/upright-timber-loom.webp and ./images/carving-shears-swatches.webp) detailing the 4-stage weaving cycle, and a Trade Specification & Custom Loom Inquiry Band.

- Audience: Architectural textile houses, bespoke hand-knotted rug ateliers, interior architecture studios, and collectible craft galleries.
- Goal: Showcase hand-knotted pile architecture, botanical dye permanence, and acoustic room performance while converting architects and collectors into custom loom commissions and swatch-box requests.
- Tone: Quiet, tactile, architectural, sunlit — Tibetan loom craft meets European gallery minimalism.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 knot-density tiers, 3 fiber blends with acoustic NRC frequency curves, 3 relief profiles, 3 room dimensions, 3 core architectural editions, and 4 weaving stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Weaving house name (default: "Loom & Basalt"). Fictional architectural hand-knotted rug atelier name
- [STUDIO_CITIES] — Studio & loom cities (default: "Zurich & Patan"). Fictional architectural showroom and weaving workshop cities
- [HERO_HEADLINE] — Hero headline (default: "Architecture underfoot, knotted by hand in highland wool."). 7-10 word quiet architectural textile headline
- [RUG_BASE] — Starting edition price (default: "€4,200"). Starting 200x300cm hand-knotted edition price
- [STUDIO_EMAIL] — Trade specification email (default: "trade@loombasalt.example"). Fictional architectural trade email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hand-knotted-architectural-rug-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/hand-knotted-architectural-rug-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/hand-knotted-architectural-rug-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
