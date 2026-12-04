# Motion Graphics Explainer Landing Page

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A single-page landing page for [BRAND], [PRODUCT]. The hero is a player frame holding a 60-second motion-graphics explainer film that is drawn live in the browser from inline SVG plus one small canvas: no video file, no image files, no audio files. The film is storyboarded in five chapters ([CHAPTERS]) on one master timeline with a real player around it: play / pause, a scrubbable timeline with five chapter segments, captions, a synthesized soundtrack with mute, replay and keyboard control. The paused first frame is a finished poster (headline, shapes, product name), so the first screen looks complete as a still screenshot before anything plays. Below the hero, four feature sections each reuse one scene from the film as a looping illustration that runs only while it is on screen, then beta numbers, pricing, an FAQ accordion and an early-access sign-up, all in the same flat four-color poster language: tomato, cobalt, cream and ink black. Write all copy for the default variable values below; if the values are changed, rewrite every piece of copy (including the words inside the film, the captions and the task cards) to fit them, keeping the same lengths, counts and timing. Keep all copy in one content file.

- Audience: [AUDIENCE]. Most arrive from a shared link on a phone, give the page one glance and decide from the first screen whether to press play.
- Goal: Make the product understood in one minute of film, or in one look at the poster frame for visitors who never press play, then collect an email for early access.
- Tone: Quick, confident and a little funny. Short sentences, plain verbs, no exclamation marks, no corporate filler. The film reads like a motion designer's storyboard: one idea per beat, said once.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: gsap 3.13 or newer (core, ScrollTrigger, MorphSVGPlugin) (GSAP standard license (free, commercial use allowed)), lucide-react (ISC), @fontsource-variable/bricolage-grotesque (OFL-1.1), @fontsource-variable/instrument-sans (OFL-1.1), @fontsource/dm-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - vite.config.ts: base './', build.outDir 'dist', build.sourcemap false, default minification. One entry, index.html. Nothing from src/ is copied into dist/.
  - tailwind.config: replace the default palette (theme.colors, not extend) with exactly tomato #FF5A36, cobalt #2341FF, cream #FFF4E0, ink #14110F, plus transparent and currentColor. Add fontFamily display ('Bricolage Grotesque Variable'), text ('Instrument Sans Variable') and mono ('DM Mono'). Never use opacity modifiers on colors (no bg-ink/50) and no shadow, blur or gradient utilities.
  - Fonts are self-hosted from the Fontsource packages. Text and mono: import '@fontsource-variable/instrument-sans' and '@fontsource/dm-mono/400.css' and '500.css' in main.tsx. Display: declare the @font-face yourself in src/styles/fonts.css from the file files/bricolage-grotesque-latin-wdth-normal.woff2 inside the Fontsource package (font-family 'Bricolage Grotesque Variable', font-weight 200 800, font-stretch 75% 100%, font-display block), and preload that same woff2 from index.html with a link rel=preload as=font crossorigin so it is fetched once and the poster headline first paints in the display face, never in a fallback.
  - index.html sets the html and body background to #FFF4E0 in an inline style, so the page is cream from the first byte and never flashes white or black. No loader, splash, skeleton or spinner anywhere.
  - Register plugins once in main.tsx: gsap.registerPlugin(ScrollTrigger, MorphSVGPlugin), imported from 'gsap/ScrollTrigger' and 'gsap/MorphSVGPlugin'. Shapes that morph are authored as path elements.
  - File layout: src/content.ts (every string on the page and in the film: captions with start and end times, chapter labels, ramble words, transcript, tasks, pricing, FAQ); src/film/Stage.tsx (the three stage layers); src/film/scenes/ (Poster, Ramble, Tap, Words, Sort, Sting: each exports its SVG group and a build function that adds its tweens to a timeline); src/film/timeline.ts (buildFilm returns the paused master timeline, exactly 60 seconds, with labels ch1 to ch5 at 0, 12, 22, 36 and 50); src/film/wave.ts (the canvas waveform); src/film/Player.tsx (controls, captions, keyboard); src/audio/ (score data and the Web Audio engine); src/sections/ (everything below the hero).
  - Timeline time is the single source of truth. SVG, canvas waveform, counters, captions, active chapter and soundtrack position are all derived from the master timeline's time. No setTimeout, CSS keyframes or free-running requestAnimationFrame loops inside the film. Seeking to a time t must draw exactly the same frame whether it was reached by playing or by scrubbing; pad the timeline so its duration is exactly 60.
  - The feature loops are separate GSAP timelines built by the same scene build functions with a loop option. Do not duplicate scene drawing code.
  - Sound uses the browser's Web Audio API only. The AudioContext and the audio module are created lazily on the first press of Play, never on page load.
  - Initial JavaScript is at most 200 KB gzipped. The poster frame is part of the first React render (static SVG attributes equal to frame 0), not something GSAP has to set up before it becomes visible.
  - Add public/favicon.svg (a tomato circle with an ink check mark) and a plain title: [BRAND] - [HEADLINE]. Write ASSETS.md at the project root listing the three fonts, the icon set and GSAP with source, author and license.

## Variables
- [BRAND] — App name (default: "Burble"). Invented name, one word, 10 letters or fewer. It is the wordmark in the poster frame and the closing logo sting.
- [PRODUCT] — What it is, in one line (default: "an app that turns rambling voice memos into finished to-do lists"). Completes the sentence '[BRAND] is ...'. The film tells it in five beats: messy input, capture, input becomes text, items sort into a week, payoff.
- [AUDIENCE] — Who it is for (default: "people who think out loud: freelancers, parents and team leads with a full week"). Used to pick examples, task names and testimonials.
- [HEADLINE] — Poster headline (default: "Say it messy. Get it sorted."). Exactly two short sentences, 14 characters or fewer each. Line one is set in ink, line two in cobalt, on the poster frame and in the logo sting.
- [CHAPTERS] — Five chapter labels (default: "The ramble, The tap, The words, The sort, The list"). Comma-separated, in film order (problem, capture, input to text, sorting, payoff), 14 characters or fewer each.
- [PRO_PRICE] — Middle plan price per month (default: "$6"). With currency sign.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/motion-graphics-explainer-landing-page in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/motion-graphics-explainer-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
Inspired by Post about a motion-graphics explainer film drawn entirely in code by an AI model from a short prompt by @MatthewBerman — https://agihunt.info/en/p/1a1c1b7a7367252d9ae2c698d71
— Prompt by VibeFather · https://vibefather.ai/t/motion-graphics-explainer-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
