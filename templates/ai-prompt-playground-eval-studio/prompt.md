# AI Prompt Playground Eval Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A multi-model prompt engineering and side-by-side evaluation workbench called [BRAND], pre-loaded with the '[WORKSPACE_PROJECT]' suite comparing three fictional AI models ([MODEL_A], [MODEL_B] and [MODEL_C]). Includes a structured System/User prompt editor with auto-parsed {{variable}} chips, prompt version snapshots with inline diff view, side-by-side streaming simulation with token/latency/cost telemetry and rubric scoring toggles, a multi-case Dataset Eval table, and working JSON/Markdown report download — all persisted in localStorage with one isolated src/mockAdapter.ts file.

- Audience: AI engineers, prompt developers and product teams benchmarking system prompts, edge-case datasets and model trade-offs.
- Goal: Provide a production-ready front-end AI prompt playground and evaluation studio starter that developers can run offline immediately or wire to real APIs.
- Tone: Technical, precise, low-noise IDE craft, data-dense yet effortlessly scannable.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Isolate all simulated streaming token generation, latency/cost calculation and deterministic model response profiles in src/mockAdapter.ts so real LLM endpoints can replace one file cleanly.
  - Store seeded project prompts, 3 prompt versions (v1, v2, v3), 6 realistic dataset test cases, 4 rubric criteria and pre-computed baseline eval results in src/content.ts; persist all user edits, new versions, rubric toggles and runs in localStorage with a 'Reset Suite' button.

## Variables
- [BRAND] — Workbench name (default: "PromptBench"). Invented AI developer tool name
- [WORKSPACE_PROJECT] — Default eval suite name (default: "Support Ticket Triage & Refund Guard"). Name of pre-loaded evaluation project
- [MODEL_A] — Fictional flagship model (default: "Aether-4-Max"). First fictional model codename
- [MODEL_B] — Fictional balanced model (default: "Boreal-3.5-Pro"). Second fictional model codename
- [MODEL_C] — Fictional fast model (default: "Pulse-Mini-Fast"). Third fictional model codename
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-prompt-playground-eval-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-prompt-playground-eval-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-prompt-playground-eval-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
