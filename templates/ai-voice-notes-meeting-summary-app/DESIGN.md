---
name: "AI Voice Notes Meeting Summary App"
colors:
  deep_plum_ink: "#111019"
  frosted_studio_surface: "#1B1928"
  elevated_plum_card: "#242136"
  signal_coral: "#FF5C5C"
  action_mint: "#34D399"
  soft_lavender_accent: "#A78BFA"
  crisp_chalk: "#F4F3FA"
  subtle_plum_hairline: "#2D2942"
typography:
  app_mark_note_titles_and_section_headers: { family: "Plus Jakarta Sans", weights: [600, 700] }
  summaries_transcript_dialogue_and_task_descriptions: { family: "Inter", weights: [400, 500, 600] }
  recording_timer_waveform_timestamps_04_18_duration_pills_and_tags: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "True full-bleed responsive PWA (never wrapped inside a decorative phone mockup!). Desktop 1440x900 uses a clean 3-column adaptive layout: slim 220px left rail (Brand, New Recording CTA, Nav, Tags, Workspace stats) + 330px searchable Notes Feed + expansive active Note Detail & Waveform Studio pane. Mobile 390x844 uses a crisp compact top bar (<= 56px), full-width active view and a native 64px 4-tab bottom bar (Notes, Record, Actions, Search) with elevated coral Record trigger."
radius: "Warm tactile consumer-app geometry: 16px on audio player and summary cards, 12px on note list items and transcript bubbles, 999px on record button, tag pills and scrub handles."
---

# AI Voice Notes Meeting Summary App — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Deep Plum Ink** `#111019` — Primary full-bleed dark studio canvas
- **Frosted Studio Surface** `#1B1928` — Note cards, transcript panels, summary blocks and mobile bottom nav
- **Elevated Plum Card** `#242136` — Selected note row, interactive waveform player and active pills
- **Signal Coral** `#FF5C5C` — Record button, live recording pulse, active waveform bars and highlight bookmarks
- **Action Mint** `#34D399` — Completed action checkmarks, AI summary verified badges and Markdown export toast
- **Soft Lavender Accent** `#A78BFA` — Secondary speaker badges and active timestamp highlights
- **Crisp Chalk** `#F4F3FA` — High-contrast primary text
- **Subtle Plum Hairline** `#2D2942` — Crisp 1px pane dividers

## Typography
- **App mark, note titles and section headers** — Plus Jakarta Sans (OFL), weights 600/700. Self-host the font files.
- **Summaries, transcript dialogue and task descriptions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Recording timer, waveform timestamps (04:18), duration pills and tags** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: True full-bleed responsive PWA (never wrapped inside a decorative phone mockup!). Desktop 1440x900 uses a clean 3-column adaptive layout: slim 220px left rail (Brand, New Recording CTA, Nav, Tags, Workspace stats) + 330px searchable Notes Feed + expansive active Note Detail & Waveform Studio pane. Mobile 390x844 uses a crisp compact top bar (<= 56px), full-width active view and a native 64px 4-tab bottom bar (Notes, Record, Actions, Search) with elevated coral Record trigger.
- Radius: Warm tactile consumer-app geometry: 16px on audio player and summary cards, 12px on note list items and transcript bubbles, 999px on record button, tag pills and scrub handles.

## Motion
- Smooth 60fps simulated acoustic waveform canvas during recording and active audio scrubber playback.
- Crisp action-item check completion spring and slide-up mobile recorder sheet (instant under prefers-reduced-motion).

## Imagery
Rich code-drawn acoustic studio visuals: high-DPI interactive waveform scrubber bar with clickable chapter bookmarks, animated live recording spectrum canvas, and custom minimal SVG editorial portrait avatars for every meeting speaker (zero plain initials circles!).

## Tone
Calm late-night studio audio craft, crisp typography, tactile coral/mint feedback.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-voice-notes-meeting-summary-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
