---
name: "Tactile SaaS Landing Page"
colors:
  porcelain_canvas: "#F9F8F6"
  pure_surface: "#FFFFFF"
  obsidian_canvas: "#111214"
  obsidian_card: "#1A1C20"
  electric_cobalt: "#2563EB"
  coral_pop: "#FF5A36"
  ink_primary: "#111214"
  slate_muted: "#52525B"
typography:
  display_headings: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  body_copy: { family: "Inter", weights: [400, 500, 600] }
  telemetry_metrics_and_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Generous vertical rhythm (88px–120px between sections on desktop, 56px on mobile) inside a 1160px centered container with 24px horizontal padding and crisp 1px borders (#E4E4E7 light / #27272A dark)."
radius: "Soft tactile geometry: 24px on showcase trays and cards, 9999px on the dynamic-island nav pill, sound toggle and control buttons, 14px on inner interactive modules."
---

# Tactile SaaS Landing Page — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Porcelain Canvas** `#F9F8F6` — Light mode page background
- **Pure Surface** `#FFFFFF` — Light mode cards, floating island and interactive trays
- **Obsidian Canvas** `#111214` — Dark mode page background and light mode primary button fill
- **Obsidian Card** `#1A1C20` — Dark mode elevated cards and island surface
- **Electric Cobalt** `#2563EB` — Primary accent for active springs, sliders, focus rings and workflow badges
- **Coral Pop** `#FF5A36` — Secondary kinetic accent for live pulse dots, drag highlights and hero highlight chip
- **Ink Primary** `#111214` — Light mode primary text (dark mode text #F4F4F5)
- **Slate Muted** `#52525B` — Light mode secondary text (dark mode muted #A1A1AA)

## Typography
- **Display headings** — Plus Jakarta Sans (OFL), weights 600/700/800. Self-host the font files.
- **Body copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry, metrics and code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Generous vertical rhythm (88px–120px between sections on desktop, 56px on mobile) inside a 1160px centered container with 24px horizontal padding and crisp 1px borders (#E4E4E7 light / #27272A dark).
- Radius: Soft tactile geometry: 24px on showcase trays and cards, 9999px on the dynamic-island nav pill, sound toggle and control buttons, 14px on inner interactive modules.

## Motion
- All spring interactions use physical stiffness/damping curves (stiffness: 420, damping: 28, mass: 0.8) via Motion rather than linear transitions.
- Every pressable button scales smoothly to 0.96 on pointer down with a subtle synthesized click when audio is enabled.
- Morphing dynamic-island nav expands smoothly via shared layout transitions without pushing page content down.
- Honor prefers-reduced-motion: disable spring bounce, auto-float and drag throw inertia when reduced motion is requested.

## Imagery
100% crisp code-drawn interactive UI surfaces, spring-curve SVG graphs, geometric brand mark and tactile widget previews — zero stock photos or raster screenshots.

## Tone
Precise, playful-yet-disciplined, tactile, confident and concise — zero corporate fluff.

---
Inspired by Bencho-Inspired Tactile Micro-Interaction SaaS Landing Page — https://bencho.dev/
— Prompt by VibeFather · https://vibefather.ai/t/tactile-saas-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
