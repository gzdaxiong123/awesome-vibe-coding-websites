# B2B Wholesale Catalog Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A refined B2B wholesale trade catalog and ordering studio for [BRAND], a fictional artisanal stoneware ceramics & hospitality tableware workshop in [STUDIO_REGION]. Opens into a full-bleed sunlit kiln-studio hero photograph displaying stacked speckled stoneware plates and celadon bowls, paired with Fraunces display typography and an interactive Trade Account Bar where hospitality buyers can toggle 'Guest Catalog View' vs one-click 'Sign In as Trade Partner (Harbor Bistro · Net-30 Terms Unlocked)' (persisted in localStorage — unlocking 15% trade pricing, Net-30 invoicing, and priority kiln firing allocation!). Flows cleanly through a Filterable Wholesale Collection Catalog (Dinnerware, Bowls & Vessels, Coffee & Tea, Table Carafes; 6 SKUs mapped 1:1 to bespoke studio photography) with interactive Glaze Swatch selectors (Raw Speckled Sand, Ash Celadon, Kiln Basalt, Iron Oxide) and live 3-tier Volume Case-Pack Pricing (1–4 Cases / 5–14 Cases / 15+ Cases auto-recalculating unit & case cost), a Signature Rapid Quick-Order by SKU Matrix (filter/search by SKU code e.g. KK-101, enter case quantities directly in tabular rows with live MOQ validation and one-click 'Add All Cases to Quote Basket'), a slide-over Request-a-Quote Wholesale Basket showing total pieces, pallet weight estimate, Net-30 eligibility, and PO submission confirmation, plus a dedicated 'Print / Save Line Sheet PDF' view formatted cleanly via @media print.

- Audience: Hospitality tableware suppliers, independent ceramics workshops, restaurant procurement directors, and boutique wholesale B2B brands.
- Goal: Transform utilitarian B2B wholesale catalogs into a serene Kinfolk-grade trade showroom with real case-pack tier math, SKU quick ordering, and printable line sheets.
- Tone: Tactile clay honesty, calm Japanese-Nordic architectural discipline, crisp wholesale specification clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 600, italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store all copy, variable defaults, 6 artisanal stoneware SKUs with exact dimensions/case-pack counts/MOQs/3-tier pricing/glaze options, kiln firing specs, and sample hospitality buyer profile in src/content.ts.
  - Download all 6 generated ceramic studio photographs into public/images/ and reference via ./images/<file>.
  - Add a dedicated @media print stylesheet so clicking 'Print Line Sheet' produces a clean multi-row wholesale specification sheet with navigation chrome hidden.

## Variables
- [BRAND] — Ceramics supplier name (default: "Kama & Kiln"). Fictional artisanal ceramics workshop name
- [STUDIO_REGION] — Workshop location (default: "Kyoto & Portland"). Fictional studio cities
- [HERO_HEADLINE] — Hero editorial headline (default: "High-fire stoneware crafted for restaurants that serve with restraint."). 7-12 word editorial trade headline
- [LEAD_TIME] — Standard firing lead time (default: "3–4 Weeks Kiln Dispatch"). Wholesale fulfillment turnaround
- [TRADE_EMAIL] — Trade desk email (default: "trade@kamakiln.example"). Fictional wholesale account email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/b2b-wholesale-catalog-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/b2b-wholesale-catalog-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/b2b-wholesale-catalog-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
