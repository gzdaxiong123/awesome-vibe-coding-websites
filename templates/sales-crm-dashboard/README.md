# Sales CRM Dashboard <sup>PRO</sup>

> Working CRM app screens: drag-and-drop pipeline kanban, contacts table, deal drawer and revenue charts — all in localStorage.

<a href="https://vibefather.ai/templates/sales-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/sales-crm-dashboard/6822ae0a-ea33-49a7-a48c-f6674e113742/webp.a2234d4649.webp" width="100%" alt="Sales CRM Dashboard — Sales CRM App with Kanban built by DeepSeek V4.1 Flash and GLM-5.3"></a>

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
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/sales-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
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

- An indie founder tracking early sales: set BRAND to your product, TEAM to your studio, FOCUS to what you sell, and replace the seeded deals with your real pipeline.
- A small agency selling retainers: rename the five stages to Lead, Scoping, Proposal, Negotiation and Signed, and rewrite deal titles around monthly retainers in your CURRENCY.
- A hardware startup: keep the default industrial sensor framing, set TEAM to your company and edit the roughly forty seed companies to match your target accounts.
- A sales ops lead demoing to a team: change the owners list to your reps, adjust the insights chart labels to your quarters, and use Reset demo data before each walkthrough.

## FAQ

### What can I actually do in the Sales CRM Dashboard demo?
The Sales CRM Dashboard is a working single-page app, not a mockup. You can drag deal cards between five pipeline stages or move them with the keyboard, open a deal drawer to edit values and add notes, search and filter the contacts table, and switch to an insights view with a revenue-by-month bar chart, stage distribution and top deals. Every change persists to localStorage and survives a reload until you press Reset demo data.

### How do I change the pipeline stages, owners and sample deals in the Sales CRM Dashboard template?
The Sales CRM Dashboard reads stages, owners, seed companies, deals, activities and chart labels from one content file. Edit that file to rename stages, replace the roughly forty invented companies and deals, and change owners. The kanban columns, filters, drawer timeline and charts all follow the content file, so you do not touch components to rebrand the data.

### What do the TEAM, BRAND, FOCUS and CURRENCY variables control in the Sales CRM Dashboard?
BRAND is the app name shown in the title, top bar and footer, and it also sets the localStorage key so each brand keeps separate data. TEAM is the company using the CRM and drives the top-bar label and welcome line. FOCUS is what the team sells and shapes the seed company names and deal titles. CURRENCY is the three-letter code used by every money value, total and chart tick.

### Can I use the Sales CRM Dashboard template for a client project?
The Sales CRM Dashboard is a Pro template. Pro membership covers commercial and client use and gives you the full prompt plus the source code of the demos. Free prompts and every DESIGN.md on VibeFather are licensed for personal, non-commercial use only. The public page shows the brief, stack and variables; the complete prompt is visible to Pro members.

### How do I add a wine club signup or other custom form to the Sales CRM Dashboard?
The Sales CRM Dashboard keeps everything in the browser and submits nothing anywhere, so a signup form needs your own endpoint. Add the form to the content file and wire its submit to your mailing list or CRM API. The existing deal drawer and note box show the pattern for editable fields and saved changes, and the localStorage store is where you would persist new fields.

### How do I build a sales CRM dashboard with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add sales-crm-dashboard, replace [BRAND], [TEAM], [FOCUS] and [CURRENCY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Sales CRM Dashboard demo?
The Agency pipeline CRM case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the B2B sales team CRM case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Sales CRM Dashboard template use?
Sales CRM Dashboard is a single-page site built with Motion, React and Tailwind CSS, with drag & physics and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Sales CRM Dashboard template free to use?
Sales CRM Dashboard is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Sales CRM Dashboard template work on mobile?
Yes. Every Sales CRM Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Sales CRM Dashboard on VibeFather](https://vibefather.ai/templates/sales-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
