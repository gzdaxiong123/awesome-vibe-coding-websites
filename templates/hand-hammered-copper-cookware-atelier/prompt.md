# Hand-Hammered Copper Cookware Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Luminous Normandy coppersmith flagship for [BRAND], a fictional hand-hammered 3mm tin-lined solid copper cookware atelier in [ATELIER_TOWN]. Opens into a sunlit limestone kitchen hero anchored by graduated heavy hand-hammered copper saucepans with forged matte-black cast-iron riveted handles (./images/hero-hammered-copper-pans.webp) with calm left pale-limestone negative space framing Fraunces display typography, 401 W/mK copper conductivity readouts, and primary actions to the Interactive Thermal Response Comparator and Kitchen Suite Dossier Drawer. Flows through a Signature Interactive Copper Gauge & Thermal Conductivity Comparator (toggle Primary Metal 3.0mm Hand-Hammered Copper / 2.0mm Bistro Copper / Tri-Ply Stainless / Enameled Cast Iron, select Vessel Shape 20cm Saucepan / 26cm Sauteuse / 32cm Oval Braiser, and choose Handle Metallurgy Forged Cast Iron / Solid Sand-Cast Bronze while watching a crisp live SVG Thermal Heat-Up & Burner-Off Cool-Down Curve compare sauce reduction responsiveness against competing metals alongside wall gauge mm, dry mass kg, pure tin melting ceiling 232°C, and bespoke price saved into a slide-over Kitchen Suite Drawer persisted in localStorage), a Three-Plate Coppersmith & Vessels Monograph (Hand-Planished Dimples & Solid Copper Rivets, Mirror-Bright Hand-Wiped Pure Tin Interior, Heirloom Oval Roasting Braiser), a Stake-Anvil Workshop & Culinary Studio Rail section (./images/coppersmith-anvils-bench.webp and ./images/hanging-copper-rail.webp) with a 4-stage Coppersmith & Lifetime Re-Tinning Protocol, and a Kitchen Suite & Re-Tinning Registry Inquiry Band.

- Audience: Heirloom copper cookware ateliers, bespoke culinary hardware makers, professional restaurant outfitters, and fine kitchen design houses.
- Goal: Celebrate thermal precision, hand-planished copper permanence, and generational re-tinning care while converting chefs and home cooks into configured heirloom vessel suites.
- Tone: Luminous, tactile, culinary-exact, enduring — Normandy coppersmith bench meets calm French limestone kitchen.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 4 cookware metallurgy profiles with SVG heating/cooling thermal curve arrays, 3 vessel shapes with exact mm/liter/kg specs, 2 handle metals, 3 heirloom vessels, and 4 coppersmithing stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Coppersmith atelier name (default: "Cuivre & Marteau"). Fictional Normandy hand-hammered copper cookware atelier name
- [ATELIER_TOWN] — Workshop region (default: "Villedieu & Lyon"). Fictional French metalworking studio cities
- [HERO_HEADLINE] — Hero headline (default: "Three millimeters of hammered copper for instant flame control."). 7-10 word tactile culinary craft headline
- [VESSEL_BASE] — Starting saucepan price (default: "€460"). Starting 20cm hand-hammered tin-lined copper saucepan price
- [ATELIER_EMAIL] — Workshop inquiry email (default: "forge@cuivremarteau.example"). Fictional coppersmith email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hand-hammered-copper-cookware-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/hand-hammered-copper-cookware-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/hand-hammered-copper-cookware-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
