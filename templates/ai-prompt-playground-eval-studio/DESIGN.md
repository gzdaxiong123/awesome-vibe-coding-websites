---
name: "AI Prompt Playground Eval Studio"
colors:
  obsidian_ide: "#0B0E14"
  panel_carbon: "#131822"
  elevated_surface: "#1B2230"
  electric_violet: "#8B5CF6"
  mint_pass: "#34D399"
  rose_fail: "#F43F5E"
  amber_warn: "#F59E0B"
  hairline_border: "#242D3D"
typography:
  brand_and_view_headings: { family: "Space Grotesk", weights: [600, 700] }
  labels_rubric_descriptions_and_controls: { family: "Inter", weights: [400, 500, 600] }
  prompts_variables_model_outputs_diffs_and_telemetry: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Crisp IDE multi-pane workbench: 52px top command bar with mode tabs ('Playground', 'Dataset Evals', 'Version Diff'), full-width split layout on 1440x900 (420px prompt & variable rail on left, 3-column model output arena on right) that stacks smoothly on mobile 390px with zero horizontal overflow."
radius: "Sharp developer IDE geometry: 10px on panes and model output cards, 6px on buttons, variable chips and rubric pills."
---

# AI Prompt Playground Eval Studio — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Obsidian IDE** `#0B0E14` — Primary full-bleed dark IDE canvas
- **Panel Carbon** `#131822` — Editor panes, comparison columns and dataset table cards
- **Elevated Surface** `#1B2230` — Active tabs, variable chips and code diff blocks
- **Electric Violet** `#8B5CF6` — Primary Run Eval action, active variable highlights and primary focus rings
- **Mint Pass** `#34D399` — Passing rubric checks, low-latency badges and diff additions
- **Rose Fail** `#F43F5E` — Failing rubric checks and diff removals
- **Amber Warn** `#F59E0B` — Cost warnings and JSON schema edge-case flags
- **Hairline Border** `#242D3D` — Crisp 1px IDE pane dividers

## Typography
- **Brand and view headings** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Labels, rubric descriptions and controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Prompts, {{variables}}, model outputs, diffs and telemetry** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Crisp IDE multi-pane workbench: 52px top command bar with mode tabs ('Playground', 'Dataset Evals', 'Version Diff'), full-width split layout on 1440x900 (420px prompt & variable rail on left, 3-column model output arena on right) that stacks smoothly on mobile 390px with zero horizontal overflow.
- Radius: Sharp developer IDE geometry: 10px on panes and model output cards, 6px on buttons, variable chips and rubric pills.

## Motion
- Realistic token-by-token streaming text output when clicking 'Run All Models' (with instant-complete fallback under prefers-reduced-motion).
- Smooth tab indicator and score bar transitions.

## Imagery
Pure high-craft developer IDE interface: code-drawn SVG score sparkbars, crisp syntax-tinted {{variable}} chips, line-by-line diff blocks and tabular latency/cost badges.

## Tone
Technical, precise, low-noise IDE craft, data-dense yet effortlessly scannable.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-prompt-playground-eval-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
