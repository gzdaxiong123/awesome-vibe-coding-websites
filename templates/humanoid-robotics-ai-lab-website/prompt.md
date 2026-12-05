# Humanoid Robotics AI Lab Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Flagship research and hardware website for [BRAND], a fictional embodied-AI and humanoid robotics laboratory introducing [ROBOT_MODEL]. Opens into an editorial studio hero anchored by dramatic medium-format photography of the matte-ceramic bipedal platform paired with crisp aerospace telemetry specs and instant links to the Hardware Explorer and Research Hub. Flows through an Interactive Actuator & Hardware Blueprint Explorer (multi-layer SVG full-body schematic with 5 clickable mechanical hotspots — Stereo Vision Array, Harmonic Shoulder Drive, 16-DOF Tactile Hand, Onboard Compute Core, Compliant Ankle Actuator — updating live torque, mass, and latency specs), a Live Simulated Whole-Body Kinematics & Balance Telemetry Console (toggle between Bipedal Locomotion, Bimanual Assembly, and Uneven Stair Compliance to watch real-time SVG joint-torque curves and center-of-mass phase gauges shift cleanly), a Precision Manufacturing & Field Pilot Photographic Gallery, a Filterable Research Publications Hub (filter by Whole-Body Control, Dexterous Grasping, Sim-to-Real, Alignment & Safety, open abstract drawer, one-click Copy BibTeX), an Embodied Safety & Alignment Charter, Leadership Team & Open Research Roles, and an Enterprise Pilot Inquiry modal persisted in localStorage.

- Audience: Embodied-AI labs, humanoid robotics startups, deep-tech hardware founders, industrial automation teams, and AI research groups.
- Goal: Communicate frontier mechanical precision, rigorous published science, and industrial readiness without sci-fi clichés or glossy purple neon.
- Tone: Aerospace laboratory clarity, calm Swiss-industrial restraint, verifiable engineering transparency.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (400, 500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, hardware actuator specs, 3 kinematics telemetry datasets, 6 research publications with full BibTeX entries, safety principles, team profiles, open roles, and pilot options in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Robotics lab name (default: "Kinetra Labs"). Fictional embodied-AI robotics lab name
- [ROBOT_MODEL] — Humanoid platform model (default: "K-04 Stride"). Fictional humanoid robot platform code
- [HERO_HEADLINE] — Hero headline (default: "General-purpose dexterity engineered for physical reality."). 6-10 word architectural headline
- [HQ_CITY] — Laboratory city (default: "Zurich & Pittsburgh"). Fictional lab headquarters cities
- [CONTACT_EMAIL] — Enterprise pilot email (default: "pilots@kinetralabs.example"). Fictional enterprise inquiry email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/humanoid-robotics-ai-lab-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/humanoid-robotics-ai-lab-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/humanoid-robotics-ai-lab-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
