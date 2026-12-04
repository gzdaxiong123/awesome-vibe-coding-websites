# Event Ticket Digital Invite Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A live 3D-tilting designer for conference passes, VIP event tickets and digital invitations called [STUDIO_NAME], pre-loaded with '[EVENT_TITLE]' for attendee '[ATTENDEE_NAME]' ('[PASS_TIER]', '[VENUE_LINE]'). Users live-edit event title, attendee name, role/tier, seat/gate, date/time, venue, custom accent color swatch and 5 distinct art styles (defaulting to bright collector-grade 'Minimal Gallery Pass' with warm cream/ink/cobalt/vermilion craft, plus 'Holographic Tech Pass', 'Editorial Wedding Invite', 'Vinyl Concert Stub' and 'Neon Hackathon Badge'). Live preview features smooth 3D pointer-tilt + metallic sheen and a deterministic procedurally generated SVG QR matrix updating on every keystroke. Exports a crisp 2x high-DPI PNG card natively via HTML5 Canvas (zero CORS taint) and supports clean @media print sheet output.

- Audience: Event organizers, indie conference hosts, wedding planners, design studios and community builders creating shareable digital passes and invites.
- Goal: Offer a delightful, zero-login browser pass studio whose 3D ticket preview feels physical and exports print-sharp PNG/PDF assets in one click.
- Tone: Tactile print-object craft, crisp studio precision, celebratory elegance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/space-grotesk (600, 700), @fontsource/instrument-serif (400), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Write a clean deterministic SVG/Canvas QR matrix generator (src/qrMatrix.ts) deriving a realistic 21x21 QR pattern with proper 3 corner finder squares from the ticket serial/attendee string—zero external API calls so Canvas PNG export never taints.
  - Build a native high-DPI Canvas PNG exporter (src/exportTicket.ts) drawing the exact active ticket style, perforated notches, custom geometric pattern, typography and QR code to a crisp 2x PNG download, plus a @media print cut-sheet stylesheet.

## Variables
- [STUDIO_NAME] — Studio app name (default: "PassForge"). Invented ticket & invite studio name
- [EVENT_TITLE] — Default event title (default: "Systems & Craft Summit"). Main headline printed on the ticket
- [ATTENDEE_NAME] — Default attendee name (default: "Elena Vance"). Fictional guest or speaker name
- [PASS_TIER] — Default pass badge (default: "SPEAKER · ALL ACCESS"). VIP or ticket tier tag
- [VENUE_LINE] — Venue & hall line (default: "Pier 27 Pavilion · San Francisco"). Event venue location
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/event-ticket-digital-invite-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Workbench Charcoal `#121418` — Neutral dark studio stage making all 5 ticket paper & foil finishes pop cleanly
- Inspector Carbon `#1A1D24` — Left live editor rail and top studio bar
- Gallery Cotton Stock (Default Ticket) `#FAF7F0` — Default Minimal Gallery Pass surface — tactile off-white paper avoiding generic purple-on-black defaults
- Signal Vermilion `#E63946` — Default accent swatch, primary Export 2x PNG button and ticket serial foil
- Electric Cobalt `#2563EB` — Selectable accent swatch and architectural ticket ruling
- Emerald Verified `#10B981` — Live '2x PNG Ready' status pill, QR verified stamp and export confirmation toast
- Hairline Border `#272C36` — Crisp 1px neutral studio dividers

### Typography
- Tech/conference ticket headlines and studio branding: Space Grotesk (OFL), weights 600/700
- Editorial Wedding Invite & Minimal Gallery display serif: Instrument Serif (OFL), weights 400
- Editor labels, venue details and attendee metadata: Inter (OFL), weights 400/500/600
- Ticket serial (#SC-0842), gate/row codes, barcode digits and export specs: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Crisp studio workbench on 1440x900 desktop: 52px top command bar (Brand, Orientation toggle 'Horizontal Stub | Vertical Lanyard', Mint '● 2x PNG Ready' pill, 'Print Sheet' button, primary Vermilion 'Download PNG (2x)' button), 360px clean scrollable Left Editor Rail, and commanding centered 3D Ticket Stage with generous ticket scale and crisp subtle perspective hint ('Move pointer to inspect foil tilt · Flip Back'). On 390x844 mobile: compact single-row top bar + full-width generous ticket stage right above the fold + clean single-line bottom tabs ('Style', 'Details', 'Accent', 'Export').
- Radius: Tactile physical object curves: 18px on ticket body with crisp circular semi-circle perforated tear notches between main pass and QR stub, 8px on studio controls and style cards.
- Motion: Smooth 3D CSS perspective tilt & diagonal iridescent specular sheen following pointer coordinates over the ticket (plus a 'Flip Back / Inspect Terms' button; clean flat display under prefers-reduced-motion).
- Motion: Instant style morph across all 5 distinct ticket designs.
- Imagery: Rich procedural print-object craft: perforated semicircular tear-stub cutouts, crisp micro-guilloché architectural security SVG line art, tactile foil badge seal, 21x21 deterministic SVG QR code matrix, vertical linear barcode strip and subtle paper grain texture—zero empty ticket zones!

## Pages & Sections
### [STUDIO_NAME] — Event Ticket & Digital Invite Designer (`index.html`)
1. **Top Studio Toolbar** — 52px crisp neutral bar featuring [STUDIO_NAME] ticket-notch SVG emblem, orientation switch ('Horizontal Ticket' vs 'Vertical Badge'), 'Randomize Serial' button, Emerald '● 2x PNG Ready' status badge, 'Print Sheet' button and prominent Vermilion 'Download PNG (2x)' button triggering immediate Canvas PNG download + emerald success toast.
   Layout: Full-width top bar; compact single-row mobile header keeping Download immediately visible.
   Motion: Toast pop on export.
2. **Left Live Pass Editor Rail** — Scrollable 360px inspector cleanly structured into 3 compact groups: (1) 'Art Style (5 Presets)' miniature visual cards defaulting to 'Minimal Gallery Pass' (warm cream cotton stock + crisp architectural lines + vermilion foil stamp), alongside 'Holographic Tech Pass' (iridescent dark metallic prism), 'Editorial Wedding Invite' (ivory letterpress serif & botanical hairline), 'Vinyl Concert Stub' (retro ochre/black analog stub) and 'Neon Hackathon Badge' (obsidian + acid lime terminal grid); (2) 'Accent Foil Color' 6 vibrant swatch circles; (3) 'Event & Attendee Details' compact auto-sized inputs for Event Title ([EVENT_TITLE]), Attendee ([ATTENDEE_NAME]), Pass Tier ([PASS_TIER]), Seat/Gate ('Row A · Gate 04'), Schedule ('Oct 18 · 18:30') and Venue ([VENUE_LINE]).
   Layout: Clean 2-col compact input grid; switches to single-line tabbed mobile panel ('Style', 'Details', 'Accent', 'Export') below the preview stage on 390px.
   Motion: Zero-lag live ticket preview sync.
3. **Centered Interactive 3D Ticket Preview Stage** — Expansive architectural dot-grid stage centered around the large, hyper-detailed, physically proportioned 3D-tilting Event Ticket (default Horizontal Stub ~680×320px on desktop, cleanly scaled edge-to-edge on mobile). Main left body displays the style-specific procedural guilloché artwork, bold '[EVENT_TITLE]', prominent '[PASS_TIER]' foil seal, '[ATTENDEE_NAME]', Seat/Gate/Time grid and '[VENUE_LINE]'. Separated by authentic semicircular top/bottom punch notches and a dashed perforation rule, the right stub displays the crisp live-generated 21x21 SVG QR Code, rotated ticket serial number ('#PF-2048'), verified emerald check and mini linear barcode. Directly below the stage sit compact controls: 'Flip Front / Back' (revealing venue entry map mini-SVG & guest check-in instructions on the reverse!) and '3D Tilt: On/Off'.
   Layout: Commanding centered stage dominating the first screen on both 1440x900 desktop and 390x844 mobile.
   Motion: Smooth 3D pointer tilt, specular foil reflection sweep and 180° card flip.

## Assets
- icon: Lucide React icons (lucide-react, ISC license) for download PNG, printer, ticket, rotate/flip, shuffle, checkmarks and sparkles.
- font: Self-hosted via @fontsource/space-grotesk, @fontsource/instrument-serif, @fontsource/inter and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not default to a dark purple-on-black glow card; boot directly into the bright, collector-grade 'Minimal Gallery Pass' warm cotton-stock style so all 5 styles stand out sharply.
- Do not render any 'Template by VibeFather' or third-party watermark text on the ticket, stub, or studio chrome.
- Do not wrap mobile inspector tab labels onto two lines (use crisp single words: 'Style', 'Details', 'Accent', 'Export').
- Do not call any external QR code API or load external images that would taint HTML5 Canvas export.
- Do not load CDN fonts or emit source maps; configure Vite with base: './' and sourcemap: false.

---
— Prompt by VibeFather · https://vibefather.ai/t/event-ticket-digital-invite-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
