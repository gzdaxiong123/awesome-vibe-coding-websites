---
name: "Magnetic Design Studio Case Index"
colors:
  gallery_stone: "#F3F0EA"
  warm_alabaster: "#FAF8F4"
  espresso_ink: "#151412"
  muted_umber: "#5C574F"
  editorial_vermilion: "#D9381E"
  archive_cobalt: "#1D3557"
  hairline_stone: "#DDD6CA"
typography:
  display_headings_case_titles: { family: "Instrument Serif", weights: [400] }
  body_interface_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  project_indices_years_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Shared 1280px max-width container aligned identically across header, hero, index table, manifesto, and estimator; generous 80-112px desktop section rhythm and crisp 1px horizontal rules."
radius: "Sharp gallery frames (2px-4px on photography and architectural cards), full 999px pills exclusively for magnetic category filters and status badges."
---

# Magnetic Design Studio Case Index — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Gallery Stone** `#F3F0EA` — Primary canvas background
- **Warm Alabaster** `#FAF8F4` — Elevated surface & drawer cards
- **Espresso Ink** `#151412` — Primary headings, borders & active pills
- **Muted Umber** `#5C574F` — Secondary copy & index metadata (WCAG AA >= 4.5:1)
- **Editorial Vermilion** `#D9381E` — Signature signal dot, magnetic accent & live availability
- **Archive Cobalt** `#1D3557` — Secondary editorial accent for technical indices & estimator highlights
- **Hairline Stone** `#DDD6CA` — Crisp 1px Swiss grid rules

## Typography
- **Display headings & case titles** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Body & interface UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Project indices, years & specs** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Shared 1280px max-width container aligned identically across header, hero, index table, manifesto, and estimator; generous 80-112px desktop section rhythm and crisp 1px horizontal rules.
- Radius: Sharp gallery frames (2px-4px on photography and architectural cards), full 999px pills exclusively for magnetic category filters and status badges.

## Motion
- Magnetic button & filter pill attraction following pointer offset within 12px with spring return easing cubic-bezier(0.22, 1, 0.36, 1).
- Cursor-following floating photography preview card on desktop Case Index hover with damped spring lerp and crisp cross-fade between each row's unique photograph.
- Smooth slide-over editorial Case Study Drawer with backdrop dim and keyboard Escape/Left/Right navigation between cases.
- All motion respects prefers-reduced-motion: instant crisp transitions and static inline thumbnails when reduced motion is enabled.

## Imagery
Six medium-format north-window editorial photographs from one cohesive art-direction shoot (hero still-life + 5 unique case-study frames for architecture, acoustic hardware, tactile packaging, gallery furniture, and handwoven textiles), mapped strictly 1:1 with zero adjacent repetition.

## Tone
Restrained, architectural, confident, museum-catalog precision without agency buzzwords.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-design-studio-case-index · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
