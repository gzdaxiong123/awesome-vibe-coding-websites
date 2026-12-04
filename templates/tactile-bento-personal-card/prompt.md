# Tactile Bento Personal Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile Bento-grid personal card and mini-resume hub for fictional indie product designer & builder [PERSON_NAME] ([ROLE_TAGLINE], based in [CITY_TZ], handle [HANDLE]). Modular interactive Bento tiles include: Portrait & Bio hero tile with bespoke editorial SVG portrait + live ticking local clock + availability pill, working Download vCard (.vcf) & Print Bio PDF triggers, 2 playable Mini-Project Showcase tiles with interactive code-drawn UI previews, Draggable/Reorderable Skill Chips tile, Career Highlights mini-timeline tile, Stylized Vector City Map tile with interactive zoom/pin, Now/Toolbox tile, and working Book-a-Chat slide-over drawer. Features optional subtle procedural Web Audio interaction clicks (opt-in on click, always-visible top-bar Mute toggle) and a crisp monochrome A4 @media print bio sheet.

- Audience: Indie product designers, design engineers, solo founders and creative freelancers wanting a memorable all-in-one personal hub and downloadable card.
- Goal: Pack personal identity, interactive work samples, contact card download (.vcf) and a printable mini-resume into one impeccably balanced Bento grid.
- Tone: Warm, tactile, playful yet razor-sharp design-engineer polish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/plus-jakarta-sans (600, 700, 800), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Build a tiny zero-dependency procedural Web Audio click/pop module (src/sound.ts) initialized lazily on first user interaction and controlled by an always-visible top-bar Mute toggle.
  - Implement genuine client-side vCard 3.0 (.vcf) Blob download containing [PERSON_NAME], role, email and website, plus a clean monochrome A4 @media print mini-resume sheet.

## Variables
- [PERSON_NAME] — Builder full name (default: "Nora Lindholm"). Fictional indie designer/builder name
- [ROLE_TAGLINE] — Role & craft line (default: "Product Designer & Indie UI Builder"). Short personal positioning
- [CITY_TZ] — City and timezone (default: "Portland, OR · PST"). Displayed alongside live clock
- [HANDLE] — Short social handle (default: "@nora.craft"). Consistent profile handle
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-bento-personal-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Studio Canvas `#F7F5F0` — Primary tactile paper desk background
- Porcelain Tile `#FFFFFF` — Elevated Bento card surfaces with soft tactile borders
- Obsidian Ink `#14161B` — Primary display typography, dark contrast map/clock tiles and print ink
- Cobalt Craft `#2563EB` — Primary Book-a-Chat CTA, active skill highlight and interactive UI preview accents
- Tangerine Spark `#F97316` — Playable showcase highlight, map beacon and accent sticker badges
- Live Emerald `#10B981` — Available-for-projects live pulse dot and vCard downloaded toast
- Stone Border `#E6E2D8` — Crisp 1px tactile card edge dividers

### Typography
- Name display, tile headings and large KPI numerals: Plus Jakarta Sans (OFL), weights 600/700/800
- Bio summary, project descriptions and timeline items: Inter (OFL), weights 400/500/600
- Live digital clock (09:42:18 PST), handle, years and vCard tag: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Tightly engineered symmetric 12-column Bento grid inside max-w-[1120px] (zero ragged empty bottom holes—every row packs to a crisp rectangle!). Slim aligned top utility bar (max-w-[1120px]) with Sound On/Mute toggle, Print Bio PDF button and Download .vcf CTA. Collapses smoothly to a single/2-column tactile Bento stack on 390x844 mobile with zero overflow.
- Radius: Generous tactile Bento curvature: 22px on Bento tiles, 12px on nested UI previews and buttons, 999px on draggable skill chips and live status pill.
- Motion: Springy hover lift (translateY -3px + crisp shadow) on Bento tiles, playful tactile click scale on chips, and draggable/clickable skill chip reordering.
- Motion: Smooth slide-over Book-a-Chat drawer and live ticking clock (clean static fallbacks under prefers-reduced-motion).
- Imagery: Zero plain initials circles: warm bespoke editorial SVG portrait of [PERSON_NAME] in the Hero Bio tile, rich code-drawn miniature UI interactive widgets inside both Featured Project tiles (e.g., live miniature color-contrast widget + miniature audio/slider deck), and an illustrated minimalist vector architectural city map tile with glowing pulse marker.

## Pages & Sections
### [PERSON_NAME] — [ROLE_TAGLINE] (`index.html`)
1. **Aligned Top Bar — Audio Toggle, Print Bio & Save vCard** — Slim 56px top bar strictly aligned to max-w-[1120px]: left displays '[HANDLE]' + emerald live status pill ('Available for Q3 Projects'); right has 'Sound: Ready / Muted' tactile toggle, 'Print Bio PDF' button (calling window.print() into a crisp A4 sheet) and cobalt 'Save vCard (.vcf)' button (genuinely downloading a .vcf contact file + emerald confirmation toast).
   Layout: Clean single-row bar; stays airy and aligned on desktop and mobile.
   Motion: Soft Web Audio detent click when audio enabled.
2. **Row 1 Bento — Hero Portrait & Bio Tile (7 cols) + Live Timezone & Map Tile (5 cols)** — Left Hero Tile (7 cols): warm bespoke SVG editorial portrait illustration of [PERSON_NAME] beside bold display headline '[PERSON_NAME]', cobalt subtitle '[ROLE_TAGLINE]', crisp 2-line craft manifesto, and 2 quick buttons ('Book a 20-min Chat' opening the interactive scheduling drawer + 'Copy Email'). Right Tile (5 cols, dark Obsidian Ink contrast card): crisp stylized minimal SVG city street-grid map of '[CITY_TZ]' with tangerine glowing beacon, interactive map zoom toggle ('City' / 'Neighborhood') and live ticking monospace local clock + weather/studio mood pill.
   Layout: Balanced equal-height 7:5 Bento top row immediately anchoring the first viewport.
   Motion: Ticking seconds colon and smooth map zoom scale.
3. **Row 2 Bento — Two Playable Mini-Project Showcase Cards (4 + 4 cols) + Career Highlights Tile (4 cols)** — Tile A ('ChromaGrid — Live Design Token Lab', 4 cols): features an ACTUAL interactive mini UI widget right inside the Bento card (click 3 tactile color dots to live-tint a miniature specimen preview!) + live metric pill ('4.8k GitHub Stars'). Tile B ('PulseTimer — Tactile Menu-Bar Focus App', 4 cols): features an interactive clickable mini countdown ring right inside the tile + badge ('12k Active Users'). Tile C ('Career Highlights', 4 cols): crisp 4-role compact timeline (Independent Studio, Latticework Labs Senior Product Designer, Northwind Craft UI Designer, Studio Koma Intern) with mono years.
   Layout: Symmetric 4+4+4 equal-height middle Bento row.
   Motion: Playable mini-widgets directly inside cards with tactile Web Audio pop.
4. **Row 3 Bento — Draggable Skill Chips Playground (6 cols) + Social & Book-a-Chat CTA Tile (6 cols)** — Left Tile (6 cols): 'Craft & Toolkit — Drag or Click to Prioritize' featuring 10 tactile colorful pill chips (Design Systems, React & TypeScript, Motion Physics, Web Audio UI, Figma Prototyping, Micro-Interactions, CSS Architecture, Accessibility, Brand Direction, Design Tokens) that users can genuinely drag-and-drop or click-shuffle with spring motion and soft audio ticks! Right Tile (6 cols): crisp cobalt/tangerine accented 'Start a Conversation' card combining 4 direct links (GitHub, X/Twitter, Read.cv/Portfolio, Email) with quick-pick intro slots ('Product Sprint', 'Design System Audit', 'Advisory') that pre-fill and open the working **Book-a-Chat Slide-Over Drawer**.
   Layout: Symmetric 6+6 bottom Bento row terminating cleanly in a level rectangle (zero ragged tail!).
   Motion: Draggable chip reorder and slide-over Book-a-Chat drawer.

## Assets
- icon: Lucide React icons (lucide-react, ISC license) for download vCard, printer, volume/mute, map pin, calendar, copy and arrows.
- font: Self-hosted via @fontsource/plus-jakarta-sans, @fontsource/inter and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not render any 'Template by VibeFather' or third-party watermark text inside tiles, header, or printed bio.
- Do not leave uneven gaps or ragged dangling tiles at the bottom of the 12-column Bento grid on 1440x900 desktop.
- Do not use plain letter initials circles for [PERSON_NAME]; render a warm bespoke SVG editorial portrait illustration.
- Do not auto-play audio on page load; initialize Web Audio strictly on user click with a visible Sound toggle.
- Do not load CDN fonts or emit source maps; configure Vite with base: './' and sourcemap: false.

---
Inspired by Tactile Bento Personal Card — https://bencho.dev/
— Prompt by VibeFather · https://vibefather.ai/t/tactile-bento-personal-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
