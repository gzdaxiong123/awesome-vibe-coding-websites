---
name: "Real Estate Investment Offering Deck"
colors:
  limestone_charcoal: "#16181A"
  warm_travertine: "#F4F1EA"
  alabaster_card: "#FCFBF8"
  burnished_bronze: "#B07D4F"
  institutional_emerald: "#1E6B52"
  graphite_muted: "#555B61"
  stone_rule: "#DCD6CA"
typography:
  editorial_slide_headlines_cover_title: { family: "Cormorant Garamond", weights: [500, 600] }
  body_copy_bullet_points_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  financial_metrics_cap_rates_irr_slide_counters: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "True 16:9 centered architectural presentation stage on desktop (fitting 100% cleanly within 1440x900 with subtle dark obsidian matte letterbox + compact 44px bottom HUD bar); on mobile (390x844), gracefully adapts into a full-bleed swipeable card deck with zero text clipping or horizontal overflow."
radius: "Architectural sharpness (2px-6px on slides, charts, and photography frames; pill switches strictly for scenario toggles and HUD controls)."
---

# Real Estate Investment Offering Deck — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Limestone Charcoal** `#16181A` — Dark monograph slides (Cover, Gallery, Closing) & presenter HUD
- **Warm Travertine** `#F4F1EA` — Primary light editorial slide canvas for financial tables & charts
- **Alabaster Card** `#FCFBF8` — Elevated KPI & calculator panels on Travertine canvas
- **Burnished Bronze** `#B07D4F` — Architectural rules, slide indices, active tabs & capital stack accent
- **Institutional Emerald** `#1E6B52` — Positive IRR deltas, upside scenario bars & completion indicators
- **Graphite Muted** `#555B61` — Secondary captions & axis labels on Travertine (WCAG AA >= 4.5:1)
- **Stone Rule** `#DCD6CA` — Crisp 1px financial table and architectural grid rules

## Typography
- **Editorial slide headlines & cover title** — Cormorant Garamond (OFL), weights 500/600. Self-host the font files.
- **Body copy, bullet points & UI controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Financial metrics, cap rates, IRR & slide counters** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: True 16:9 centered architectural presentation stage on desktop (fitting 100% cleanly within 1440x900 with subtle dark obsidian matte letterbox + compact 44px bottom HUD bar); on mobile (390x844), gracefully adapts into a full-bleed swipeable card deck with zero text clipping or horizontal overflow.
- Radius: Architectural sharpness (2px-6px on slides, charts, and photography frames; pill switches strictly for scenario toggles and HUD controls).

## Motion
- Crisp horizontal slide dissolve/glide (280ms cubic-bezier(0.22, 1, 0.36, 1)) between all 12 slides.
- Real-time animated SVG bar transitions on Slide 08 IRR Sensitivity Calculator as investors drag cap rate, occupancy, and rent-growth sliders.
- All motion respects prefers-reduced-motion.

## Imagery
Six cohesive medium-format architectural photographs from one twilight/golden-hour shoot (Exterior Twilight Cover, Landscaped Atrium Courtyard, Double-Height Penthouse Interior, Stone Retail Arcade, Rooftop Garden Pavilion, Travertine Arrival Lobby), each featured prominently on its own dedicated slide with zero repetition.

## Tone
Institutional, architectural, measured, high-conviction private-placement precision (all metrics clearly labeled illustrative).

---
— Prompt by VibeFather · https://vibefather.ai/t/real-estate-investment-offering-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
