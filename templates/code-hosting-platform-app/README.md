# Code Hosting Platform App <sup>PRO</sup>

> A complete developer code-hosting workspace with file browser, split diffs, issues, releases, and insights.

<a href="https://vibefather.ai/templates/code-hosting-platform-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/code-hosting-platform-app/20464864-d9d7-464f-b5d3-6974df1dc7ed/webp.8e70d72298.webp" width="100%" alt="Code Hosting Platform App — Developer Code Hosting Web App with Diffs built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/code-hosting-platform-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Code Hosting Platform App is a self-contained developer workspace modeled around the everyday repository workflow: browsing source trees, switching branches, reviewing split or unified pull request diffs, triaging issues, tracking releases, and inspecting code activity charts. Designed for developer tools teams, internal platform demos, documentation sandboxes, and engineering showcases, it ships as a pure static single-page app with zero backend dependencies. Everything interactive persists locally in the browser through a dedicated storage adapter, including stars, watches, forks, new issues, issue replies, reaction counters, and inline pull request review comments. The visual system anchors on Midnight Ink (#0D1321) paired with semantic Mint (#3DDC97) for additions and open states, Coral (#FF6B6B) for deletions and closed items, and Amber (#FFB547) for highlights, alongside a high-contrast light mode toggle. Space Grotesk and Inter handle navigation and prose while JetBrains Mono drives the syntax-highlighted code viewer, clickable line numbers, and commit hashes. A global command palette triggered by '/' or Cmd+K searches across repositories, files, and issues in real time. On mobile screens, the repository file tree tucks cleanly into an on-demand drawer and pull request diffs switch automatically to unified view. Swap the platform name, organization handle, primary repository, and maintainer profile variables to adapt the workspace to any engineering team or open-source project.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [SaaS](../../types/saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Terminal](../../styles/terminal.md), [Dark](../../styles/dark.md) |
| Effects | Page Transitions, Micro-interactions |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 7 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/code-hosting-platform-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/code-hosting-platform-app?case=20464864-d9d7-464f-b5d3-6974df1dc7ed&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/code-hosting-platform-app/20464864-d9d7-464f-b5d3-6974df1dc7ed/shot_desktop.937dc833f8.webp" width="100%" alt="Code Hosting Platform App — Audio DSP toolkit org, built by GPT-6.2 Sol in Codex"></a><br>
<b>Audio DSP toolkit org</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/code-hosting-platform-app?case=20464864-d9d7-464f-b5d3-6974df1dc7ed&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/code-hosting-platform-app?case=bfdd517b-88c6-4f77-a4e8-8948d675c670&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/code-hosting-platform-app/bfdd517b-88c6-4f77-a4e8-8948d675c670/shot_desktop.6fc77de9e5.webp" width="100%" alt="Code Hosting Platform App — Systems KV storage org, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Systems KV storage org</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/code-hosting-platform-app?case=bfdd517b-88c6-4f77-a4e8-8948d675c670&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Platform Name | KestrelForge |
| `[ORG_HANDLE]` | Organization Handle | linden-sys |
| `[PRIMARY_REPO]` | Primary Repository | quiver-kv |
| `[MAINTAINER_NAME]` | Maintainer Full Name | Nadia Okafor |
| `[MAINTAINER_HANDLE]` | Maintainer Handle | nokafor |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/code-hosting-platform-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An internal platform team: set BRAND to your developer portal name and PRIMARY_REPO to the service catalog repo your engineers browse most.
- An open-source maintainer: point ORG_HANDLE and PRIMARY_REPO at your real project and set the maintainer variables to your own name and handle.
- A developer-tools startup: use the Insights and Releases views to demo code activity and version history during a funding or sales conversation.
- A documentation sandbox: seed the file tree with SDK examples in TypeScript, Go and Python so readers can browse runnable code before installing anything.

## FAQ

### How do I adapt the Code Hosting Platform App to my own engineering team or open-source project?
The Code Hosting Platform App template exposes five variables: BRAND, ORG_HANDLE, PRIMARY_REPO, MAINTAINER_NAME and MAINTAINER_HANDLE. Set BRAND to your platform name, ORG_HANDLE to your organization slug, PRIMARY_REPO to the repository shown on first load, and the maintainer variables to the lead engineer shown on commits and the profile view. The seeded repositories, files, issues, pull requests, commits and releases all key off those values, so the workspace reads as your project after the swap.

### What can visitors actually do in the Code Hosting Platform App without a backend?
The Code Hosting Platform App persists stars, watches, forks, new issues, issue replies, reaction counters, inline pull request review comments and theme choice in the browser through a dedicated storage adapter. Visitors can browse the file tree, switch branches, open split or unified diffs, triage issues, read releases and inspect code activity charts. Nothing leaves the browser and no server or external API is involved, so the workspace feels inhabited on first load.

### Can I connect the Code Hosting Platform App to a real repository or API later?
Yes. The Code Hosting Platform App template keeps all browser persistence inside a single storage adapter module, so swapping local storage for a real API only edits that one file. Seeded repositories, source files, issues, pull requests, diffs, commits, releases and profile metrics live in one seed data file keyed from the template variables, which gives you a clean place to replace sample data with live responses from your own service.

### Which languages does the code viewer in the Code Hosting Platform App highlight?
The Code Hosting Platform App ships a lightweight, zero-dependency syntax tokenizer that covers Rust, TypeScript, Go, Python, SQL and Markdown without CDN scripts. JetBrains Mono drives the syntax-highlighted code viewer, clickable line numbers and commit hashes, while Space Grotesk and Inter handle navigation and prose. If your project uses another language, you extend the tokenizer rather than pulling in an external highlighting library.

### How does the search palette and light mode work in the Code Hosting Platform App?
The Code Hosting Platform App includes a global command palette triggered by '/' or Cmd+K that searches across repositories, files and issues in real time. A high-contrast light mode toggle sits alongside the Midnight Ink dark theme, with Mint for additions and open states, Coral for deletions and closed items, and Amber for highlights. Both the theme choice and the palette are part of the same static single-page app, so no backend is needed to use them.

### How do I build a code hosting platform app with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add code-hosting-platform-app, replace [BRAND], [ORG_HANDLE], [PRIMARY_REPO] and [MAINTAINER_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Code Hosting Platform App demo?
The Audio DSP toolkit org case was built by GPT-6.2 Sol in Codex; the Systems KV storage org case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Code Hosting Platform App template use?
Code Hosting Platform App is a 7-page site built with React and Tailwind CSS, with page transitions and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Code Hosting Platform App template free to use?
Code Hosting Platform App is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Code Hosting Platform App template work on mobile?
Yes. Every Code Hosting Platform App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Code Hosting Platform App on VibeFather](https://vibefather.ai/templates/code-hosting-platform-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
