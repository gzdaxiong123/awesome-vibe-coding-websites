# Sales CRM Dashboard <sup>PRO</sup>

> Working CRM app screens: drag-and-drop pipeline kanban, contacts table, deal drawer and revenue charts — all in localStorage.

<a href="https://vibefather.ai/templates/sales-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/sales-crm-dashboard/c955b481-23a2-4566-a993-fa0521dda10f/webp.4d37c5cbd5.webp" width="100%" alt="Sales CRM Dashboard — Sales CRM App with Kanban built by MiniMax M4, Kimi K3.1 Pro, DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/sales-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A single-page CRM app: an app shell with a left nav and a top bar; a pipeline kanban with five stages and drag-and-drop deal cards (company, value, owner, age) plus a keyboard move alternative; a contacts table with sortable columns, text search and owner/status filters; a deal detail drawer with an activity timeline and inline-editable fields; and an insights view with a revenue-by-month bar chart, stage distribution and top deals — every chart hand-rolled in SVG. About forty invented companies and deals are seeded deterministically on first load and persist to localStorage, with a Reset demo data button; every change — a stage move, a note, an edited value — survives reload. The look is dense productive SaaS: a near-white canvas, cool gray chrome, one deep indigo accent, 13px UI type with tabular numerals, subtle panel elevation. The build uses no drag library (pointer events) and no chart library — everything hand-rolled. To adapt it, swap the variables and rewrite the copy in one content file; stages, seed data, owners and chart labels all read from it.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md) |
| Effects | Drag & Physics, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/sales-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/sales-crm-dashboard?case=c955b481-23a2-4566-a993-fa0521dda10f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/sales-crm-dashboard/c955b481-23a2-4566-a993-fa0521dda10f/shot_desktop.3067124a65.webp" width="100%" alt="Sales CRM Dashboard — B2B sales team CRM, built by MiniMax M4 in MiniMax Code"></a><br>
<b>B2B sales team CRM</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/sales-crm-dashboard?case=c955b481-23a2-4566-a993-fa0521dda10f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/sales-crm-dashboard?case=ca889609-39a4-4503-a83b-5d62ecd00196&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/sales-crm-dashboard/ca889609-39a4-4503-a83b-5d62ecd00196/shot_desktop.f6aae00fe1.webp" width="100%" alt="Sales CRM Dashboard — B2B sales team CRM, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>B2B sales team CRM</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/sales-crm-dashboard?case=ca889609-39a4-4503-a83b-5d62ecd00196&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/sales-crm-dashboard?case=6822ae0a-ea33-49a7-a48c-f6674e113742&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/sales-crm-dashboard/6822ae0a-ea33-49a7-a48c-f6674e113742/shot_desktop.4a3236feb2.webp" width="100%" alt="Sales CRM Dashboard — Agency pipeline CRM, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Agency pipeline CRM</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/sales-crm-dashboard?case=6822ae0a-ea33-49a7-a48c-f6674e113742&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/sales-crm-dashboard?case=1e2e9d16-d5f8-40d9-b40a-990a16dc2746&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/sales-crm-dashboard/1e2e9d16-d5f8-40d9-b40a-990a16dc2746/shot_desktop.746188a5d3.webp" width="100%" alt="Sales CRM Dashboard — B2B sales team CRM, built by GLM-5.3 in ZCode"></a><br>
<b>B2B sales team CRM</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/sales-crm-dashboard?case=1e2e9d16-d5f8-40d9-b40a-990a16dc2746&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App name | Pipestack |
| `[TEAM]` | Team name | Northmill Supply |
| `[FOCUS]` | What they sell | industrial sensor hardware |
| `[CURRENCY]` | Currency | USD |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/sales-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie founder selling a niche product: set BRAND to your tool, FOCUS to what you sell, and rename the five pipeline stages to match your sales motion.
- A small agency tracking client work: set TEAM to the agency, swap seed companies for real prospects and change CURRENCY to match your invoicing.
- A startup founder preparing an investor walkthrough: keep the seeded deals, relabel chart months and owners, and use the insights view as the demo centerpiece.
- A sales operator comparing CRM tools: run the template with your own stage names and deal values to feel how a pipeline should behave before committing.

## FAQ

### What can I actually do inside the Sales CRM Dashboard template?
The Sales CRM Dashboard template is a working single-page app, not a mockup. You drag deal cards across a five-stage pipeline kanban, search and filter a contacts table, open a deal drawer to edit values and add notes to an activity timeline, and read an insights view with a revenue-by-month bar chart, stage distribution and top deals. Every change persists to localStorage and survives a reload, with a Reset demo data button to start over.

### How do I change the company name, team, product and currency in the CRM?
Set four variables: BRAND is the app name shown in the title and top bar, TEAM is the company using the CRM, FOCUS is what they sell and drives deal titles, and CURRENCY is the three-letter code used for every value, total and chart tick. All copy, stages, owners, seed data and chart labels live in one content file, so you rewrite the text there without touching components.

### Can I use the Sales CRM Dashboard for a client project?
Commercial and client use of the Sales CRM Dashboard template requires Pro. Pro templates show the brief, stack and variables publicly, and the full prompt plus the source code of the demos come with Pro membership. The free prompts and every DESIGN.md on VibeFather are licensed for personal, non-commercial use only.

### Where does the sample data come from and how do I replace it with my own deals?
About forty invented companies and deals are seeded deterministically on first load and saved to localStorage under a key built from the brand name. To replace them, edit the seed companies, deals and activities in the content file, or clear the stored data with the Reset demo data button. Stages, owners and chart labels read from the same content file, so changing them updates the whole app.

### How do I add a wine club signup or other custom form to a CRM built from this template?
The Sales CRM Dashboard template runs entirely in the browser with no backend and submits nothing anywhere, so a signup form would need its own endpoint. The practical route is to add the form to the deal drawer or a new view, then wire it to a service you control. The existing note box and editable fields show how inline input is handled, and all copy sits in the content file.

### How do I build a sales CRM dashboard with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add sales-crm-dashboard, replace [BRAND], [TEAM], [FOCUS] and [CURRENCY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Sales CRM Dashboard demo?
The B2B sales team CRM case was built by MiniMax M4 in MiniMax Code; the B2B sales team CRM case was built by Kimi K3.1 Pro in Kimi Code; the Agency pipeline CRM case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the B2B sales team CRM case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Sales CRM Dashboard template use?
Sales CRM Dashboard is a single-page site built with React, Tailwind CSS and Motion, with drag & physics and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Sales CRM Dashboard template free to use?
Sales CRM Dashboard is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Sales CRM Dashboard template work on mobile?
Yes. Every Sales CRM Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Sales CRM Dashboard on VibeFather](https://vibefather.ai/templates/sales-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
