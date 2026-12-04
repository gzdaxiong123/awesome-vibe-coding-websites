# AI Voice Notes Meeting Summary App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true full-bleed responsive mobile-first AI voice notes and meeting summary PWA called [BRAND] for [USER_NAME] ([WORKSPACE_LABEL]), pre-loaded with realistic transcribed notes led by '[FEATURED_NOTE]'. Mobile uses a clean 4-tab bottom bar (Notes, Record, Actions, Search); desktop uses an adaptive split-pane studio (left sidebar + note list + active note/recorder stage). Includes a tactile simulated live voice recorder with animated HTML5 canvas waveform, pause/resume, timestamp bookmarks and instant AI synthesis into the note library; diarized speaker transcript with custom SVG portrait avatars, AI executive summary, checkable action items persisted in localStorage, interactive playback scrubber, tag filters, keyword search and working Markdown (.md) export.

- Audience: Product managers, founders, journalists, researchers and indie builders prototyping AI voice memo or meeting assistant mobile apps.
- Goal: Deliver a tactile, native-feeling mobile-first PWA starter that works immediately offline with simulated live voice capture and rich meeting synthesis.
- Tone: Calm late-night studio audio craft, crisp typography, tactile coral/mint feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/plus-jakarta-sans (600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store 5 realistic seeded voice notes (including '[FEATURED_NOTE]'), diarized speaker segments, AI summaries, key decisions and 9 actionable tasks in src/content.ts; persist new recordings, checked actions, bookmarks and edits in localStorage.
  - Simulate the live acoustic waveform using requestAnimationFrame on an HTML5 <canvas> (with a clean static equalizer fallback under prefers-reduced-motion) so recording demos seamlessly without requesting microphone permissions.

## Variables
- [BRAND] — App name (default: "Cadence"). Invented AI voice notes PWA name
- [USER_NAME] — Workspace owner name (default: "Samira Haddad"). Fictional workspace user
- [WORKSPACE_LABEL] — Workspace label (default: "Product Strategy · Core"). Short workspace subtitle
- [FEATURED_NOTE] — Top pre-selected voice note (default: "Q3 Pricing Tier & Enterprise Packaging Sync"). Title of default opened meeting summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-voice-notes-meeting-summary-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-voice-notes-meeting-summary-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-voice-notes-meeting-summary-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
