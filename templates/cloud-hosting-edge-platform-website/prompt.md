# Cloud Hosting Edge Platform Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Developer cloud hosting and global edge-compute platform flagship for [BRAND], a fictional infrastructure brand powering [EDGE_POPS] edge regions. Opens into a crisp precision-dark hero pairing an interactive Deploy CLI Simulator (switch runtime — TypeScript / Rust / Python — and click 'Replay Deploy' to watch deterministic build-to-global-edge propagation steps) with an interactive SVG Global Edge-Region Latency Map (18 clickable PoP nodes displaying real-time simulated p50/p99 latency from your selected origin region). Flows through Four Interactive Core Platform Pillars (Edge Compute, Global Postgres, Object Storage, Event Queues — each with copyable CLI/SDK config snippets), an Interactive Monthly Pricing Calculator (sliders for vCPU cores, RAM GB, Object Storage TB, and Monthly Bandwidth TB updating live itemized pricing + Free / Pro / Scale preset toggles), a 90-Day Interactive Uptime Strip with hover incident tooltips + Comparative Cold-Start Benchmark SVG Bar Chart, a Tabbed Quickstart Docs panel (CLI, Next/Vite Adapter, Postgres Branching) with one-click copy, and a Developer Workspace Launch modal persisted in localStorage.

- Audience: Cloud infrastructure startups, serverless edge runtimes, managed database vendors, and developer DevOps platforms.
- Goal: Earn immediate engineering credibility through tactile interactive infrastructure demos, transparent live pricing math, and zero marketing fluff.
- Tone: Razor-sharp systems engineering clarity, crisp monospace rhythm, terminal honesty.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Keep all brand variables, 18 edge PoP coordinates & latency matrices, 4 infrastructure pillar code snippets, pricing unit rates, 90-day uptime bars, benchmark data, and docs quickstart snippets in src/content.ts.

## Variables
- [BRAND] — Cloud platform name (default: "Vektor Edge"). Fictional developer cloud infrastructure brand
- [CLI_CMD] — CLI binary command (default: "vk deploy --global"). Fictional deploy CLI command string
- [EDGE_POPS] — Edge PoP count (default: "42 Edge Regions"). Global PoP region count headline badge
- [HERO_HEADLINE] — Hero headline (default: "Deploy full-stack compute within 18ms of every user."). 6-10 word developer infrastructure headline
- [STATUS_EMAIL] — Engineering contact email (default: "infra@vektoredge.example"). Fictional engineering email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cloud-hosting-edge-platform-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cloud-hosting-edge-platform-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cloud-hosting-edge-platform-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
