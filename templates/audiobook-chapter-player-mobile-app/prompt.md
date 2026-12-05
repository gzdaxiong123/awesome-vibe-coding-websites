# Audiobook Chapter Player Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true responsive mobile-first audiobook library and chapter listening PWA for [BRAND]. Strictly adheres to mobile-app craft standards: NEVER draw a fake phone bezel or device frame — the viewport IS the app. On mobile (<768px), renders a warm native-feeling 4-tab bottom bar (Listening, Library, Browse, Notes) with a persistent Mini-Player bar docked cleanly right above the tabs; on tablet & desktop (>=768px), expands into a sleek left navigation rail + spacious Now-Playing player stage alongside Chapter List & Timestamped Notes split panes. Pre-populated on first load with 6 original literary audiobooks backed by 6 cohesive minimalist fine-press studio cover photographs (zero embedded text on covers so titles & authors render cleanly in UI). Features a genuinely playable **Web Audio API synthesized ambient chapter preview engine** (zero external MP3/WAV files — starts cleanly on user Play tap with distinct calming tonal chapters, animated subtle waveform bars, real-time progress scrubber, -15s / +15s skip controls, Playback Speed pills `0.8x` / `1.0x` / `1.25x` / `1.5x` / `2.0x` / `2.5x`, Sleep Timer `Off` / `15m` / `30m` / `End of Chapter`, and a one-tap '+ Clip Bookmark' button that saves the exact chapter & timestamp into Notes). Includes a weekly Listening-Time SVG bar chart and Want-to-Listen / Listening / Finished shelf management persisted in localStorage.

- Audience: Audio storytelling startups, indie audiobook publishers, podcast/narration apps, and evening reading PWA designers.
- Goal: Create an intimate, tactile, distraction-free late-night literary listening room that actually plays calming synthesized chapter audio in the browser.
- Tone: Warm candlelight library, refined literary calm, tactile hi-fi audio craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all 6 fictional audiobooks, chapter lists, narrator credits, pre-seeded timestamped clip bookmarks, weekly listening minutes, and the Web Audio synthesized ambient chapter preview engine in src/content.ts and src/audioEngine.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Audiobook app name (default: "Folio & Hum"). Fictional audiobook player PWA name
- [LISTENER_NAME] — Member display name (default: "Nora Vance"). Fictional listener profile name
- [TAGLINE] — Editorial app subtitle (default: "Unabridged chapters for quiet evenings."). Short warm literary listening tagline
- [DAILY_GOAL_MIN] — Daily listening target (default: "45 min / day"). Daily reading/listening goal label
- [SUPPORT_EMAIL] — Listener support email (default: "care@foliohum.example"). Fictional support email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/audiobook-chapter-player-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Deep Espresso Walnut `#151210` — Primary warm evening dark listening canvas
- Warm Vellum Slate `#211C18` — Elevated chapter drawers, library shelf cards & persistent mini-player
- Burnished Amber Bookmark `#DF9A4C` — Primary Play button, active scrubber fill, speed pill & bookmark pins
- Soft Ivory Ink `#F4EFE6` — High-contrast book titles, chapter labels & readable prose notes
- Muted Parchment Gray `#A99F93` — Narrator credits, timestamps & secondary metadata
- Sage Completion `#6CA689` — Finished shelf badge, sleep timer active indicator & listening streak

### Typography
- Book titles, chapter headings & warm literary display accents: Fraunces (OFL), weights 400/500/600
- Player controls, library tabs, notes & browse cards: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Chapter timestamps (14:22 / 38:10), speed (1.25x) & sleep timer countdown: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Viewport-native app shell: mobile (<768px) stacks active player / library cleanly above persistent mini-player + 64px bottom tabs; desktop (>=768px) uses a 228px left rail + fluid split Now-Playing & Chapter/Notes workspace.
- Radius: Refined 14px book cover art frames, 12px player cards, full-pill speed/timer chips.
- Motion: Gentle equalizer/waveform bar animation synced while Web Audio is actively playing, smooth scrubber glide, and crisp sheet transitions; honors prefers-reduced-motion.
- Imagery: Six cohesive minimalist fine-press editorial book cover art photographs from a unified warm studio shoot — tactile linen, ceramic, botanical, architectural, maritime, and astronomical minimalist objects on matte cloth covers with ZERO text so titles & authors overlay or sit cleanly beneath.

## Pages & Sections
### [BRAND] — Audiobook Chapter Player (`index.html`)
1. **Adaptive PWA Navigation & Persistent Mini-Player (No Fake Phone Bezel)** — Mobile (<768px): fixed 64px bottom tab bar (Listening, Library, Browse, Notes) with >=44px touch targets and a docked Mini-Player strip (active cover thumb, book/chapter title, live play/pause button, amber hairline progress bar) visible whenever viewing Library, Browse, or Notes. Desktop (>=768px): 228px Warm Vellum left rail with [BRAND], [LISTENER_NAME], 4 nav destinations, weekly listening goal summary ([DAILY_GOAL_MIN]), and quick audio status pill.
   Layout: Full viewport native web-app shell (100dvh, zero phone mockup frame, zero horizontal overflow).
   Motion: Smooth mini-player show/hide and subtle play indicator.
2. **Listening Stage: Playable Web Audio Chapter Player & Chapter List** — Focused Now-Playing room displaying the active audiobook's minimalist cover art (./images/cover-harbor.webp etc.), Fraunces book title, narrator credit, chapter selector (`Ch. 03 · Low Tide on the Causeway`), interactive scrubbable timeline slider with mono elapsed/remaining timestamps, tactile -15s / Play-Pause / +15s transport buttons wired to the Web Audio synthesized ambient chapter preview engine (starts cleanly on user click, subtle soothing acoustic-drone cadence adjusted by playback speed), Playback Speed selector (`0.8x`–`2.5x`), Sleep Timer popover (`Off`, `15m`, `30m`, `End of Chapter`), Mute toggle, and one-tap '+ Bookmark Clip' button that saves current book, chapter & timestamp into Notes with an optional short note.
   Layout: Split two-column studio on desktop (Now-Playing player left + scrollable Chapter List & Bookmarks right); crisp focused vertical player + chapter sheet on mobile.
   Motion: Subtle animated audio waveform bars while playing.
3. **Library Shelves & Weekly Listening Statistics** — Shelf filter pills (All, Listening, Want to Listen, Finished) organizing the 6 pre-loaded audiobooks with crisp cover tiles, progress bars, quick 'Move Shelf' selector, and instant 'Play' action. Top/side compact Listening Stats card shows [DAILY_GOAL_MIN] streak, total hours this week, and a clean 7-day SVG Listening-Time Bar Chart — all persisted in localStorage.
   Layout: Responsive 2-3 column shelf grid alongside clean SVG weekly bar chart.
   Motion: Crisp shelf filter & progress bar update.
4. **Browse Curated Editions & Timestamped Clip Bookmarks / Notes** — Browse tab lets users filter the 6 curated literary editions by mood/genre (Essays, Architecture, Natural History, Quiet Fiction, Biography) with expandable synopsis drawers and '+ Add to Library' / 'Preview Chapter' buttons. Notes tab displays all saved Timestamped Clip Bookmarks (pre-seeded with 4 rich literary highlights plus user-added clips) where tapping any timestamp badge immediately jumps the player to that book, chapter & exact second, plus inline edit/delete and [SUPPORT_EMAIL] listener info.
   Layout: Spacious editorial list & card layout adapting smoothly between mobile and desktop.
   Motion: Instant jump-to-timestamp feedback toast.

## Assets
- image: Download https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-harbor.webp to public/images/cover-harbor.webp — Minimalist fine-press studio square cover photograph of calm slate-blue tide lines and a small pale river stone on textured warm linen (Book 1 cover). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-botanical.webp to public/images/cover-botanical.webp — Minimalist fine-press studio square cover photograph of a single pressed dried eucalyptus branch on matte warm terracotta handmade cotton paper (Book 2 cover). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-architecture.webp to public/images/cover-architecture.webp — Minimalist fine-press studio square cover photograph of sunlit travertine stone arch shadow geometry in warm ivory and espresso tones (Book 3 cover). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-astronomy.webp to public/images/cover-astronomy.webp — Minimalist fine-press studio square cover photograph of a delicate brushed-brass astrolabe ring resting on deep midnight-charcoal wool cloth (Book 4 cover). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-ceramics.webp to public/images/cover-ceramics.webp — Minimalist fine-press studio square cover photograph of a solitary sculptural matte celadon stoneware vessel in dramatic chiaroscuro candlelight shadow (Book 5 cover). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- image: Download https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-forest.webp to public/images/cover-forest.webp — Minimalist fine-press studio square cover photograph of misty golden-hour cedar pines silhouetted over calm amber mountain valley (Book 6 cover). Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.
- icon: lucide-react (ISC) for headphones, play, pause, rotate-ccw, rotate-cw, bookmark, moon, library, compass, and volume icons.
- font: Self-hosted via @fontsource/fraunces, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- NEVER wrap the app in a fake phone bezel, notch, or device mockup frame — the browser viewport IS the app.
- Do not load external MP3/WAV audio files — synthesize warm ambient chapter previews purely via Web Audio API after user gesture.
- Do not reference real audiobook platforms, copyrighted books, or real living authors.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere in the app.
- Do not use bare directory links like href='./' — keep all navigation cleanly in-app.
- Do not load external CDN fonts, external image URLs, or backend APIs; no source maps in dist/.
- Do not display copyright years or specific calendar years on books or notes.

---
— Prompt by VibeFather · https://vibefather.ai/t/audiobook-chapter-player-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
