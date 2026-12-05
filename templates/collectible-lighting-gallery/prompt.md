# Collectible Lighting Gallery

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Contemporary architectural design gallery flagship for [BRAND] in [GALLERY_CITY] presenting [EXHIBITION_TITLE]. Opens into a museum-lit hero pairing full-bleed exhibition photography of a luminous carved alabaster lamp with refined serif typography, current exhibition dates/hours strip, and direct paths to the Interactive Ambient Illumination Dimmer and Numbered Object Catalogue. Features a Signature Interactive Daylight-to-Dusk Ambient Illumination Dimmer (slide color temperature from 5600K Gallery Daylight down to 2400K Candlelit Twilight or tap Daylight / Golden Hour / Evening presets to watch the exhibition room backdrop, architectural lighting vignette, and luminaire warmth transform seamlessly in real time), a Filterable Limited-Edition Object Catalogue (filter 6 numbered collectible works by Category — Lighting, Bronze Furniture, Ceramic Vessels — and Status — Available / Private Collection; click any object to open a slide-over Provenance & Private Acquisition Drawer showing edition number e.g. 'Edition 3 of 12', dimensions, material origin, and a Private Inquiry form saved to localStorage), a Curatorial Exhibition Essay modal, and a Private Viewing Appointment modal.

- Audience: Collectible design galleries, sculptural lighting studios, contemporary furniture ateliers, and architectural interior curators.
- Goal: Capture the serene tactile silence of a Chelsea or Marais collectible design gallery while demonstrating how alabaster and bronze transform across daylight and twilight.
- Tone: Curatorial, hushed, architectural, deeply tactile — museum monograph authority.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all gallery variables, 6 numbered collectible works with dimensions/editions/provenance, illumination dimmer presets (5600K / 3200K / 2400K), curatorial essays, and viewing appointment slots in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Design gallery name (default: "Galerie Solaire"). Fictional collectible design gallery name
- [EXHIBITION_TITLE] — Current exhibition title (default: "Nocturne in Stone & Cast Bronze"). Fictional seasonal exhibition title
- [HERO_HEADLINE] — Hero headline (default: "Sculptural light and monolithic form in numbered editions."). 6-10 word curatorial display headline
- [GALLERY_CITY] — Gallery locations (default: "Antwerp · New York · Kyoto"). Fictional exhibition cities
- [DIRECTOR_EMAIL] — Acquisitions email (default: "acquisitions@galeriesolaire.example"). Fictional gallery director email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/collectible-lighting-gallery in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/collectible-lighting-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/collectible-lighting-gallery · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
