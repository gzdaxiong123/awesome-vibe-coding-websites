# Physics Gesture Task Workspace

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A physics-driven personal task and focus workspace app called [BRAND] for [WORKSPACE_OWNER] (active sprint '[FOCUS_SPRINT]', daily target '[DAILY_GOAL]'). Features spring-animated pointer drag-to-reorder tasks, horizontal swipe / slingshot-pull-to-complete gesture with crisp procedural Web Audio chimes (opt-in on click, always-visible mute toggle in top bar), a tactile notched priority dial slider (P1/P2/P3), Today / Upcoming / Someday / Archive views, working ⌘K quick-capture command palette, interactive 25-minute Focus Session timer with live SVG Daily Momentum Ring, and daylight/dark theme toggle—pre-seeded with 8 realistic fictional tasks persisted in localStorage.

- Audience: Product designers, engineers, founders and creative technologists building tactile productivity tools and gesture-rich web apps.
- Goal: Demonstrate how crisp spring physics, physical gestures and restrained Web Audio feedback turn an everyday task workspace into a memorable product.
- Tone: Calm studio craft, tactile precision, joyful yet distraction-free.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/plus-jakarta-sans (600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Create a zero-dependency Web Audio micro-sound module (src/soundEngine.ts) synthesizing soft wooden detent ticks on priority dial / reorder drops, subtle elastic tension ticks on slingshot pull, and a clean warm two-note harmonic chime on task completion—lazily initialized on first click and strictly silenced when muted.
  - Store 8 realistic pre-seeded tasks across Today, Upcoming and Someday plus sprint metadata in src/content.ts and persist all additions, reorders, completions, theme and sound mute state in localStorage.

## Variables
- [BRAND] — Workspace app name (default: "Tactil"). Invented tactile task workspace name
- [WORKSPACE_OWNER] — Workspace user name (default: "Theo Alverez"). Fictional designer/engineer owner
- [FOCUS_SPRINT] — Current sprint label (default: "Design System Q3"). Short active project label
- [DAILY_GOAL] — Daily completion goal (default: "5 tasks"). Momentum ring daily target
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/physics-gesture-task-workspace in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/physics-gesture-task-workspace?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
Inspired by Physics Gesture Task Workspace — https://bencho.dev/
— Prompt by VibeFather · https://vibefather.ai/t/physics-gesture-task-workspace · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
