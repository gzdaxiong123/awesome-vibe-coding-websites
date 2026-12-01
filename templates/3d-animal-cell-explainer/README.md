# 3D Animal Cell Explainer

> Interactive risograph 3D animal cell cutaway in Three.js with organelle fly-ins, live animations, and protein pathway.

<a href="https://vibefather.ai/templates/3d-animal-cell-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-animal-cell-explainer/c5bdc96b-152b-4890-853c-db383fd155e9/webp.0800ae0ae4.webp" width="100%" alt="3D Animal Cell Explainer — Interactive 3D Animal Cell Biology Guide built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-animal-cell-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A tactile, classroom-inspired biology explainer featuring a complete cutaway 3D animal cell built procedurally in Three.js with zero external model files. Rendered in a warm risograph print aesthetic with pastel fills and confident ink outlines, readers can orbit freely, click or scroll through 10 organelles (nucleus, rough and smooth ER, Golgi apparatus, mitochondria, lysosomes, ribosomes, centrioles, cytoskeleton, and channel-studded membrane), trace the 'Follow a Protein' pathway from DNA to secretion, toggle 3D labels, and test comprehension with an interactive quiz.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Interactive Explainer](../../types/explainer.md), Interactive Guide |
| Style | [Editorial](../../styles/editorial.md), Risograph, Pastel |
| Effects | 3d Model, Scroll Camera, Interactive Diagram |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-animal-cell-explainer?case=c5bdc96b-152b-4890-853c-db383fd155e9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-animal-cell-explainer/c5bdc96b-152b-4890-853c-db383fd155e9/shot_desktop.decac333b9.webp" width="100%" alt="3D Animal Cell Explainer — Biofield Studio · The Living Cell Cutaway, built by GPT-6.2 Sol in Codex"></a><br>
<b>Biofield Studio · The Living Cell Cutaway</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/3d-animal-cell-explainer?case=c5bdc96b-152b-4890-853c-db383fd155e9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-animal-cell-explainer?case=9d298af3-2b58-4b68-b434-5f5074094893&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-animal-cell-explainer/9d298af3-2b58-4b68-b434-5f5074094893/shot_desktop.974a33040b.webp" width="100%" alt="3D Animal Cell Explainer — Cellfolio Press · Inside the Animal Cell, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Cellfolio Press · Inside the Animal Cell</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/3d-animal-cell-explainer?case=9d298af3-2b58-4b68-b434-5f5074094893&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Publisher Name | Cellfolio Press |
| `[TITLE]` | Explainer Headline | Inside the Animal Cell |
| `[SUBTITLE]` | Hero Deck | A cutaway risograph specimen you can orbit, zoom, and animate in real time. |
| `[COURSE_TAG]` | Atlas Code | BIO-101 · Cutaway Specimen Atlas |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add 3d-animal-cell-explainer` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A high school biology teacher: set BRAND to your school or department, TITLE to your unit name, and trim the quiz to the organelles you cover this term.
- A science museum kiosk: raise the subtitle to a one-line invitation, keep the Follow a Protein pathway as the guided stop, and leave the labels toggle on.
- A university cell biology course: use COURSE_TAG for your module code, rewrite the ten organelle captions at degree level, and expand the protein pathway notes.
- A science publisher or imprint: set BRAND to the imprint, TITLE to the feature headline, and treat the organelle field guide as a serialized explainer chapter.

## FAQ

### Is there a free 3D animal cell website template I can build with AI?
The 3D Animal Cell Explainer is a free VibeFather template: one page, built with Vite, React, TypeScript, Tailwind CSS and Three.js, with the full cutaway cell generated in code and no external model files. The prompt is free for personal, non-commercial use under CC BY-NC 4.0; commercial and client use needs Pro. Two live demos are on the page, built by Gemini 4 Neon in Antigravity and GPT-6.2 Sol in Codex.

### How do I change the organelle captions, quiz questions and protein journey steps?
All copy for the 3D Animal Cell Explainer sits in one content file, keyed by section: organelle captions, scale metrics, the five Follow a Protein steps and the quiz questions. Edit the text there and the layout, colors and motion stay as described. If you change BRAND, TITLE, SUBTITLE or COURSE_TAG, rewrite every headline and label to match your values rather than leaving the default classroom wording.

### How do the organelle fly-ins and the Follow a Protein pathway work?
The 3D Animal Cell Explainer lets readers drag to orbit the cutaway cell, then click any of the 10 organelles in the index or scroll into its field note card to fly the camera smoothly to that part. Follow a Protein is a separate guided mode that animates a glowing coral-gold cargo bead along a 3D route from nuclear DNA through rough ER, a transport vesicle, the Golgi stack and a secretory vesicle out through the plasma membrane.

### What should I change first to use this for my own biology course?
Set BRAND, TITLE, SUBTITLE and COURSE_TAG first, then rewrite the ten organelle captions and the five protein pathway steps in your own teaching voice. Keep the simplified educational model note unless your version is accurate at true proportions, and review the quiz questions against your syllabus. The risograph colors, ink outlines and camera motion stay as described, so the site still reads as one consistent specimen print.

### Does the 3D cell load on phones and respect reduced motion settings?
The 3D Animal Cell Explainer stacks to a 360px interactive cell stage at the top on a 390px mobile screen, followed by a horizontal organelle pill strip and single-column field cards. Under prefers-reduced-motion, ambient organelle motion freezes and camera focus snaps without sweeping inertia. The cell is drawn procedurally in Three.js with no external model files or bitmaps, so there is nothing extra to download before it appears.

### How do I build a 3D animal cell explainer with AI?
Copy the prompt from this page or run npx vibefather add 3d-animal-cell-explainer, replace [BRAND], [TITLE], [SUBTITLE] and [COURSE_TAG] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Animal Cell Explainer demo?
The Biofield Studio · The Living Cell Cutaway case was built by GPT-6.2 Sol in Codex; the Cellfolio Press · Inside the Animal Cell case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Animal Cell Explainer template use?
3D Animal Cell Explainer is a single-page site built with React, Three.js and Vite, with 3d model, scroll camera and interactive diagram. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the 3D Animal Cell Explainer template for a client or a business?
The 3D Animal Cell Explainer prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the 3D Animal Cell Explainer template work on mobile?
Yes. Every 3D Animal Cell Explainer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [Interactive 3D Animal Cell Risograph Model](https://autoshowcaser.com/) by @kevin_t_ngo
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D Animal Cell Explainer on VibeFather](https://vibefather.ai/templates/3d-animal-cell-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
