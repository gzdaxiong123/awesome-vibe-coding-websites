# Discussion Forum Website

> Community forum for an amateur astronomy club, with 40 seeded threads, polls, profiles, notifications and moderation.

<a href="https://vibefather.ai/templates/discussion-forum-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/discussion-forum-website/eab43f74-04f8-4f22-adcd-5ffe6e15fe88/webp.c1d11761ba.webp" width="100%" alt="Discussion Forum Website — Community Forum for an Astronomy Club built by GLM-5.4 and Kimi K3.1 Pro"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/discussion-forum-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A community forum for a fictional amateur astronomy club, built as a conversation forum rather than a question-and-answer site. Six categories carry their own colours and descriptions, and the thread list sorts by latest, top and unanswered. Thread pages have nested replies with quotes, icon-based reactions and working polls whose bars update when you vote. Member profiles show trust badges and recent activity, a notifications page collects replies and mentions, and the composer has a Markdown preview tab. Moderation is part of the interface: threads can be pinned and locked, and a report queue lists flagged posts with reasons and actions. The site is seeded with forty realistic threads about eyepieces, observing reports, astrophotography and star parties, so every screen is dense from the first load. Midnight, star yellow and nebula pink sit on soft white cards, with a code-drawn star chart behind the header. The visitor's own replies, votes, notifications and moderation decisions are kept in the browser. Change the club name, city and welcome thread in the content file, or reseed the threads for any hobby club; layout, palette and motion stay as they are.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Playful](../../styles/playful.md) |
| Effects | Micro-interactions |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 6 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/discussion-forum-website?case=eab43f74-04f8-4f22-adcd-5ffe6e15fe88&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/discussion-forum-website/eab43f74-04f8-4f22-adcd-5ffe6e15fe88/shot_desktop.904ad477bb.webp" width="100%" alt="Discussion Forum Website — Astronomy club forum, built by GLM-5.4 in ZCode"></a><br>
<b>Astronomy club forum</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/discussion-forum-website?case=eab43f74-04f8-4f22-adcd-5ffe6e15fe88&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/discussion-forum-website?case=6956272e-357c-4e15-ab1b-71bab96e2117&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/discussion-forum-website/6956272e-357c-4e15-ab1b-71bab96e2117/shot_desktop.a8add6f8e0.webp" width="100%" alt="Discussion Forum Website — Bayhaven astronomy club forum, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Bayhaven astronomy club forum</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/discussion-forum-website?case=6956272e-357c-4e15-ab1b-71bab96e2117&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Community name | Northfield Astronomical Society |
| `[CITY]` | Town or city | Northfield |
| `[FEATURED_THREAD]` | Title of the pinned welcome thread | Start here: how this forum works |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add discussion-forum-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A local board game group: set BRAND to your club, rewrite the six categories for rules, painting and meet-ups, and reseed the threads with your own game nights.
- A photography society: keep the categories but rename them for gear, shoots and editing, and set FEATURED_THREAD to a welcome post explaining how members post images.
- A neighbourhood association: set CITY to your area, swap the astronomy threads for street updates and events, and use the report queue for flagged posts.
- A university society committee: set BRAND to the society name, reseed threads with freshers' questions, and point the events sidebar at your term calendar.

## FAQ

### Is there a free discussion forum website template I can build with AI?
Yes. The Discussion Forum Website template on VibeFather is free, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You get six pages, 40 seeded threads, polls, profiles, notifications and moderation tools, built with Vite, React, TypeScript and Tailwind CSS. Commercial or client work needs Pro.

### How do I change the club name, city and welcome thread in the forum template?
Three variables control the identity of the Discussion Forum Website: BRAND sets the community name, CITY sets the town in the header headline, and FEATURED_THREAD sets the title of the pinned welcome thread. They default to Northfield Astronomical Society, Northfield and a start-here thread. Change them before you generate, and rewrite the copy that mentions them.

### Can I use the Discussion Forum Website template for a hobby club that isn't about astronomy?
Yes. The Discussion Forum Website template is seeded with 40 astronomy threads, but the categories, threads, members, badges and report reasons all live in one content file, so you can reseed them for any hobby club. Keep the layout, palette and motion as they are, and write threads in the club's own tone so the forum reads as lived-in.

### Does the Discussion Forum Website template save replies and votes between visits?
The Discussion Forum Website template keeps the visitor's own replies, poll votes, notifications and moderation decisions in the browser using localStorage, under a key built from your community name. There is no backend and no external API, so nothing is shared between visitors or devices. Each person sees the seeded threads plus their own changes.

### What moderation and forum features come with the Discussion Forum Website template?
The Discussion Forum Website template includes six colour-coded categories, a thread list sorted by latest, top and unanswered, nested replies with quotes and icon reactions, working polls, member profiles with trust badges, a notifications page, and a Markdown composer with a preview tab. Moderation is built in: pin and lock threads, and work a report queue with reasons and actions.

### How do I build a discussion forum website with AI?
Copy the prompt from this page or run npx vibefather add discussion-forum-website, replace [BRAND], [CITY] and [FEATURED_THREAD] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Discussion Forum Website demo?
The Astronomy club forum case was built by GLM-5.4 in ZCode; the Bayhaven astronomy club forum case was built by Kimi K3.1 Pro in Kimi Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Discussion Forum Website template use?
Discussion Forum Website is a 6-page site built with React, Motion and Tailwind CSS, with micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Discussion Forum Website template for a client or a business?
The Discussion Forum Website prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Discussion Forum Website template work on mobile?
Yes. Every Discussion Forum Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Discussion Forum Website on VibeFather](https://vibefather.ai/templates/discussion-forum-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
