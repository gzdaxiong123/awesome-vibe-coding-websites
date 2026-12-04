# AI Voice Notes Meeting Summary App <sup>PRO</sup>

> Mobile-first AI voice recorder & meeting summary PWA with waveform canvas, speaker transcript, actions and Markdown export.

<a href="https://vibefather.ai/templates/ai-voice-notes-meeting-summary-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ai-voice-notes-meeting-summary-app/d726b8aa-6dd9-4b81-9582-94894473d7d6/webp.5d6a2c8f8d.webp" width="100%" alt="AI Voice Notes Meeting Summary App — Mobile-First AI Voice Notes PWA App built by GPT-6.2 Sol"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ai-voice-notes-meeting-summary-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

AI Voice Notes Meeting Summary App is a responsive, mobile-first Progressive Web App template built for founders, consultants, product teams and solo builders who turn spoken thoughts and meetings into structured briefs. Designed in deep plum-ink and frosted studio charcoal with signal coral recording indicators and emerald mint action-item accents, it adapts natively across every screen without ever trapping the interface inside a fake phone frame: mobile users get a sleek 4-tab bottom navigation bar (Notes, Record, Actions, Search), while desktop users get an expansive adaptive split-pane workspace. Pressing Record opens a tactile studio voice recorder with a live animated HTML5 canvas multi-bar acoustic waveform, running timer, Pause/Resume, Highlight Bookmark flags and one-tap 'Finish & Synthesize' creating a brand-new structured note in real time. Each note combines an interactive audio playback scrubber, AI Executive Summary bullets, a checkable Action Items list persisted in localStorage, a full speaker-diarized transcript with custom illustrated speaker avatars, tag filtering, instant keyword search and one-tap Markdown file export.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/ai-voice-notes-meeting-summary-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ai-voice-notes-meeting-summary-app?case=d726b8aa-6dd9-4b81-9582-94894473d7d6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ai-voice-notes-meeting-summary-app/d726b8aa-6dd9-4b81-9582-94894473d7d6/shot_desktop.56cbe7a25f.webp" width="100%" alt="AI Voice Notes Meeting Summary App — Product &amp; founder voice notes, built by GPT-6.2 Sol in Codex"></a><br>
<b>Product &amp; founder voice notes</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/ai-voice-notes-meeting-summary-app?case=d726b8aa-6dd9-4b81-9582-94894473d7d6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App name | Cadence |
| `[USER_NAME]` | Workspace owner name | Samira Haddad |
| `[WORKSPACE_LABEL]` | Workspace label | Product Strategy · Core |
| `[FEATURED_NOTE]` | Top pre-selected voice note | Q3 Pricing Tier & Enterprise Packaging Sync |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/ai-voice-notes-meeting-summary-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A consultancy running client calls: set [BRAND] to your practice, [WORKSPACE_LABEL] to the client account, and seed notes with your own discovery and review meetings.
- A product team lead: keep the Actions tab as the team to-do list and replace the seeded notes with sprint planning and roadmap sync transcripts.
- A journalist or researcher: use the bookmark flags during interviews and rewrite the executive summary bullets as key quotes and themes.
- An indie builder prototyping a voice memo app: rename [FEATURED_NOTE], swap the speaker avatars and adjust the coral and mint accents to your palette.

## FAQ

### What can the AI Voice Notes Meeting Summary App template do out of the box?
The AI Voice Notes Meeting Summary App template ships as a working mobile-first PWA with a simulated voice recorder, an animated canvas waveform, a running timer, pause and resume, and highlight bookmarks. Finishing a recording creates a structured note with an AI executive summary, a speaker-diarized transcript with illustrated avatars, checkable action items saved in localStorage, tag filters, keyword search and one-tap Markdown export.

### Does the AI Voice Notes Meeting Summary App record real audio from my microphone?
No. The AI Voice Notes Meeting Summary App template simulates live capture with requestAnimationFrame on an HTML5 canvas, so the recorder, waveform and timer run without requesting microphone permissions. The seeded notes, transcripts and summaries are fictional sample content. To capture real audio you would connect your own recording and transcription service, since the template has no backend and no external APIs.

### How do I change the app name, workspace owner and featured note in this template?
The AI Voice Notes Meeting Summary App template is driven by four variables: BRAND for the app name, USER_NAME for the workspace owner, WORKSPACE_LABEL for the short workspace subtitle and FEATURED_NOTE for the meeting summary opened first. Set them in the prompt before you generate, or edit the single content file afterward, and rewrite every headline and label that mentions the defaults so the copy stays consistent.

### Can I use the AI Voice Notes Meeting Summary App template for a client project?
Commercial and client use of the AI Voice Notes Meeting Summary App template requires Pro. Pro templates show the brief, stack and variables publicly and the full prompt to Pro members, and the source code of the demos comes with Pro. Free prompts and every DESIGN.md are licensed for personal, non-commercial use only. You can add it to a project with the npx vibefather add command.

### How do I add a wine club signup or other custom form to a voice notes app?
There is no signup form in the AI Voice Notes Meeting Summary App template, so you would add one yourself in the note library or workspace area. Keep it outside the recorder stage so the record, pause and finish controls stay reachable on mobile, and store submissions in localStorage like the checked action items until you connect a real endpoint.

### How do I build an AI voice notes meeting summary app with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add ai-voice-notes-meeting-summary-app, replace [BRAND], [USER_NAME], [WORKSPACE_LABEL] and [FEATURED_NOTE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the AI Voice Notes Meeting Summary App demo?
The Product & founder voice notes case was built by GPT-6.2 Sol in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the AI Voice Notes Meeting Summary App template use?
AI Voice Notes Meeting Summary App is a single-page site built with React and Tailwind CSS, with micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the AI Voice Notes Meeting Summary App template free to use?
AI Voice Notes Meeting Summary App is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the AI Voice Notes Meeting Summary App template work on mobile?
Yes. Every AI Voice Notes Meeting Summary App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [AI Voice Notes Meeting Summary App on VibeFather](https://vibefather.ai/templates/ai-voice-notes-meeting-summary-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
