# Visual AI Agent Workflow Builder

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive node-graph AI agent workflow builder called [BRAND] running in [WORKSPACE_ENV], pre-loaded with the '[DEFAULT_WORKFLOW]' multi-agent graph powered by fictional model [PRIMARY_MODEL]. Features a pan/zoom dot-grid canvas with draggable color-coded nodes (Trigger, LLM Prompt, Tool Call, Condition Branch, Human Approval, Output) and dynamically updating curved SVG bezier connectors, left add-node palette & 3 switchable workflow templates, right-hand live Node Inspector editing prompts/params, an animated step-by-step Execution Runner highlighting active nodes/edges while logging step JSON payloads + latency/tokens, and working Import/Export workflow JSON persisted in localStorage.

- Audience: AI engineers, automation builders, developer-tool founders and product teams prototyping agentic orchestration UIs.
- Goal: Deliver a tactile, genuinely interactive browser-based node-graph builder and simulated workflow runner ready to inspect, extend and wire to any agent runtime.
- Tone: Technical, surgical, responsive precision-studio craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/space-grotesk (600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Build the pan/zoom + pointer-drag node canvas and cubic bezier SVG edge layer directly in clean React + TypeScript with zero heavy external graph dependencies.
  - Store 3 rich pre-built workflow templates (each with 6 connected nodes, realistic prompt configs and deterministic step execution JSON payloads) in src/content.ts and persist active edits in localStorage.

## Variables
- [BRAND] — Studio name (default: "NodeMesh"). Invented AI workflow studio name
- [DEFAULT_WORKFLOW] — Default loaded workflow (default: "Support Escalation & Refund Agent"). Title of default 6-node graph
- [PRIMARY_MODEL] — Fictional LLM name (default: "Aether-4-Pro"). Fictional model shown inside LLM nodes
- [WORKSPACE_ENV] — Environment badge (default: "Staging · us-west-2"). Subtle header environment label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/visual-ai-agent-workflow-builder in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/visual-ai-agent-workflow-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/visual-ai-agent-workflow-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
