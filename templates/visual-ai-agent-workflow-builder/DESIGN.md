---
name: "Visual AI Agent Workflow Builder"
colors:
  graphite_canvas: "#0D1017"
  panel_obsidian: "#131822"
  node_surface: "#1A202E"
  emerald_signal: "#22C55E"
  cyan_data_link: "#38BDF8"
  amber_branch: "#F59E0B"
  soft_rose_alert: "#F43F5E"
  grid_hairline: "#242C3D"
typography:
  studio_brand_workflow_title_and_modal_headers: { family: "Space Grotesk", weights: [600, 700] }
  node_titles_inspector_fields_and_template_selector: { family: "Inter", weights: [400, 500, 600] }
  node_ids_prompt_variables_latency_ms_token_counts_and_json_trace_payloads: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport 1440x900 desktop studio shell: 52px top command bar, 236px left Node Palette & Templates rail, expansive centered dot-grid Canvas with bottom 176px live Execution Trace bar, and 336px right Node Inspector. On 390x844 mobile, switches cleanly to a segmented 3-tab mobile studio ('Canvas', 'Inspector', 'Trace Log') so every panel is spacious and overflow-free."
radius: "Crisp technical geometry: 12px on workflow nodes, 8px on inspector cards and buttons, 999px on port anchor handles and status pills."
---

# Visual AI Agent Workflow Builder — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Graphite Canvas** `#0D1017` — Primary full-bleed dot-grid workflow canvas
- **Panel Obsidian** `#131822` — Top toolbar, node palette, right inspector and trace log drawer
- **Node Surface** `#1A202E` — Draggable node cards and JSON payload blocks
- **Emerald Signal** `#22C55E` — Run Workflow CTA, completed execution states and Output nodes
- **Cyan Data Link** `#38BDF8` — Curved SVG connectors, active signal flow dots, LLM Prompt and Trigger accents
- **Amber Branch** `#F59E0B` — Condition Branch and Human Approval node headers and decision edges
- **Soft Rose Alert** `#F43F5E` — False/escalation branch labels and delete actions
- **Grid Hairline** `#242C3D` — Crisp 1px borders and dot-grid points

## Typography
- **Studio brand, workflow title and modal headers** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Node titles, inspector fields and template selector** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Node IDs, prompt variables, latency ms, token counts and JSON trace payloads** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-viewport 1440x900 desktop studio shell: 52px top command bar, 236px left Node Palette & Templates rail, expansive centered dot-grid Canvas with bottom 176px live Execution Trace bar, and 336px right Node Inspector. On 390x844 mobile, switches cleanly to a segmented 3-tab mobile studio ('Canvas', 'Inspector', 'Trace Log') so every panel is spacious and overflow-free.
- Radius: Crisp technical geometry: 12px on workflow nodes, 8px on inspector cards and buttons, 999px on port anchor handles and status pills.

## Motion
- Smooth pointer-driven node dragging with instant cubic bezier SVG edge re-routing.
- Animated glowing cyan signal pulse traveling along active SVG paths during step-by-step workflow execution (instant state highlight under prefers-reduced-motion).

## Imagery
Pure interactive technical node-graph UI: custom dot-grid SVG canvas, crisp bezier paths with directional arrowheads, glowing port sockets, color-coded node headers with mini status badges, and syntax-tinted JSON execution trace cards.

## Tone
Technical, surgical, responsive precision-studio craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/visual-ai-agent-workflow-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
