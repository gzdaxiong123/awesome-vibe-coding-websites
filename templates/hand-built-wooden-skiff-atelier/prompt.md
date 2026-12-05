# Hand-Built Wooden Skiff Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Crisp Nordic boatyard flagship for [BRAND], a fictional clinker-built Sitka spruce and mahogany rowing skiff workshop in [BOATYARD_FJORD]. Opens into a sunlit whitewashed pine boathouse hero anchored by a slender varnished wooden clinker skiff on timber trestles opening onto misty fjord water (./images/hero-clinker-wooden-skiff.webp) with calm pale timber negative space on the left framing Fraunces display typography, hull-mass specs, and primary actions to the Interactive Hull Lines Studio and Build Slot Dossier Drawer. Flows through a Signature Interactive Hull Lines & Hydrodynamic Drag Studio (select Skiff Class 4.8m Solo Fjord Wherry / 5.4m Coastal Touring Skiff / 6.1m Tandem Expedition Shell, Planking Timber Quarter-Sawn Sitka Spruce / Western Red Cedar / Larch & Mahogany Sheer, and Joinery Hand-Peened Copper Clinker Rivets / Glued Lapstrake while plotting a live SVG Naval Architecture Hull Sheerline & Midship Section plus Hydrodynamic Resistance Curve across 3–6 knots, dry hull weight kg, wetted surface sqm, and bespoke commission quote saved into a slide-over Build Slot Dossier Drawer persisted in localStorage), a Three-Plate Coastal Rowing Fleet & Oar Craft Gallery (Dawn Fjord Moored Skiff, Hand-Spokeshaved Laminated Spruce Oars, Varnished Mahogany Thwart & Bronze Oarlocks), a Steam-Bending & Copper Clinker Riveting Protocol (./images/copper-clinker-rivets-macro.webp and ./images/boatbuilder-planes-bench.webp), and a Boatyard Build-Slot & Sea-Trial Inquiry Band.

- Audience: Traditional wooden boatbuilders, coastal rowing craft studios, Nordic maritime design houses, and wooden-hull rowing enthusiasts.
- Goal: Celebrate featherweight clinker spruce joinery, hand-peened copper permanence, and silent fjord rowing efficiency while converting rowers into custom hull build slots and coastal sea trials.
- Tone: Brisk, salt-aired, architectural, enduring — misty Scandinavian boathouse meets traditional naval architecture.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 coastal rowing skiff classes with SVG sheerline paths and 3–6kt drag curves, 3 planking timbers, 2 fastening methods, 3 fleet showcase plates, and 4 boatbuilding stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Boatyard name (default: "Strake & Rove"). Fictional Scandinavian clinker wooden rowing skiff boatyard name
- [BOATYARD_FJORD] — Coastal boatyard location (default: "Orust & Bergen"). Fictional Nordic coastal boatbuilding locations
- [HERO_HEADLINE] — Hero headline (default: "Featherweight Sitka spruce clinched in solid copper for silent water."). 7-10 word Nordic wooden boatbuilding headline
- [SKIFF_BASE] — Starting solo skiff price (default: "€16,800"). Starting 4.8m solo clinker wooden rowing skiff price
- [BOATYARD_EMAIL] — Build slot desk email (default: "loft@strakerove.example"). Fictional wooden boatyard email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hand-built-wooden-skiff-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/hand-built-wooden-skiff-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/hand-built-wooden-skiff-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
