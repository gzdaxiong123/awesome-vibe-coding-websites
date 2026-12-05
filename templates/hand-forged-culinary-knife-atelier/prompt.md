# Hand-Forged Culinary Knife Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Sensory direct-to-consumer forge flagship for [BRAND], a fictional Japanese-Nordic bladesmith studio in [FORGE_CITY] forging small-batch Damascus folded-steel chef knives. Opens into a dramatic full-bleed low-key hero anchored by a wet-slate Damascus chef knife macro photograph (./images/hero-damascus-knife.webp) with calm left obsidian space for Fraunces display typography, steel alloy & Rockwell hardness readouts, and primary paths to the Blade Geometry Inspector and Forged Collection. Flows through a Signature Interactive Blade Geometry & Bevel Cross-Section Inspector (switch across 5 blade profiles — 210mm Gyuto, 175mm K-Tip Bunka, 165mm Vegetable Nakiri, 240mm Slicing Sujihiki, 130mm Precision Petty — watching a crisp SVG blade cross-section bevel diagram & spine-to-edge taper morph dynamically alongside Rockwell HRC gauge, edge angle degrees, balance point mm, blade weight g, and culinary task fit), a Curated Five-Knife Forged Collection (each card letting visitors pick their octagonal handle wood — Charred Hinoki, Smoked Walnut, Ancient Bog Oak — and add directly into a slide-over Atelier Bag Drawer persisted in localStorage with live quantity and subtotal), a Three-Stage Forge & Metallurgy Spread (Coal-Fired Forge Welding, 67-Layer Etched Steel Grain, Ceramic Whetstone Honing Ritual), and a Batch Forging Ledger + Lifetime Resharpening Mail-In Protocol.

- Audience: Independent culinary bladesmiths, artisan Damascus knife ateliers, specialty Japanese kitchenware boutiques, and luxury culinary craft storefronts.
- Goal: Make serious cooks and collectors feel the balance, steel craft, and forge discipline through museum-grade dark-slate photography and an interactive metallurgy bevel explorer.
- Tone: Disciplined, forged, razor-clean, tactile — Kyoto whetstone stillness meets Nordic steel craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 5 blade geometry datasets (bevel angle, HRC, spine taper mm, balance mm, weight g), 5 forge collection SKUs with 3 handle wood options, 3 forge craft stages, and whetstone grit care steps in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Bladesmith atelier name (default: "Kurokawa & Nord"). Fictional hand-forged culinary knife studio name
- [FORGE_CITY] — Forge city (default: "Takefu & Malmö"). Fictional forge location
- [HERO_HEADLINE] — Hero headline (default: "Sixty-seven folded layers quenched for a lifetime edge."). 6-10 word crisp bladesmith headline
- [FLAGSHIP_PRICE] — 210mm Gyuto retail price (default: "$420"). Flagship chef knife retail price
- [FORGE_EMAIL] — Atelier contact email (default: "forge@kurokawanord.example"). Fictional forge customer email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hand-forged-culinary-knife-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/hand-forged-culinary-knife-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/hand-forged-culinary-knife-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
