# SaaS App Dashboard Starter <sup>PRO</sup>

> A working analytics app with onboarding, account tables, team settings, keys, and local billing flows.

<a href="https://vibefather.ai/templates/saas-app-dashboard-starter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/saas-app-dashboard-starter/9f2fb2d1-0ca2-4fd6-9cd0-b57461042152/webp.ab3d205cce.webp" width="100%" alt="SaaS App Dashboard Starter — Cobalt Analytics Dashboard and App Shell built by MiniMax M4, GLM-5.4, Gemini 4 Neon, Kimi K3.1 Pro and GPT-6 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/saas-app-dashboard-starter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

This dashboard starter covers the screens a subscription product needs after someone signs in. It opens inside a fictional analytics workspace, with a populated overview, comparison charts, account health, and useful next actions. Founders and developers can explore the complete flow before connecting their own services.

The layout balances a quiet white and slate foundation with confident cobalt and signal orange. A large chart gives the first screen its visual focus, while precise typography, compact controls, and consistent borders keep dense information readable. The dark theme carries the same hierarchy into deep slate surfaces. Charts, product marks, and interface artwork are drawn in code, so the design has no dependency on remote images.

The account directory includes combined search and filters, selectable columns, pagination, bulk operations, and a detailed account drawer. A workspace switcher changes the underlying sample data. Keyboard search connects navigation and account results, while a notifications drawer leads to relevant actions. Settings cover profile editing, member roles, pending invitations, local demo API keys, plan selection, usage, and invoice downloads.

Sign-in, sign-up, and password reset screens have explicit validation. A four-step onboarding flow collects a workspace name, teammates, and integration choices before opening the app. Every simulated external operation passes through one adapter file. Browser storage preserves changes, with an in-memory fallback when storage is unavailable. No real email, payment, or authentication service is called.

Change the brand, workspace, audience, measurement focus, and owner to make another analytics product. Copy and sample records stay together, and both themes remain consistent across screens. On phones, navigation becomes a drawer and detailed tables use a contained scroll area. Empty results always offer a useful recovery action.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [SaaS](../../types/saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md) |
| Effects | Page Transitions, Micro-interactions |
| Stack | Vite + React + TypeScript + Vanilla CSS + lucide-react |
| Pages | 11 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6 Astra](../../models/gpt-6-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/saas-app-dashboard-starter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=9f2fb2d1-0ca2-4fd6-9cd0-b57461042152&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/saas-app-dashboard-starter/9f2fb2d1-0ca2-4fd6-9cd0-b57461042152/shot_desktop.6731bfa3d1.webp" width="100%" alt="SaaS App Dashboard Starter — Commerce operations analytics, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Commerce operations analytics</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=9f2fb2d1-0ca2-4fd6-9cd0-b57461042152&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=8e870933-556c-4d27-b8c2-5f0cd4d1f191&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/saas-app-dashboard-starter/8e870933-556c-4d27-b8c2-5f0cd4d1f191/shot_desktop.4db03dc103.webp" width="100%" alt="SaaS App Dashboard Starter — Subscription product analytics, built by GLM-5.4 in ZCode"></a><br>
<b>Subscription product analytics</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=8e870933-556c-4d27-b8c2-5f0cd4d1f191&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=a64a33a3-7965-4275-a61a-ca072cb99b5c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/saas-app-dashboard-starter/a64a33a3-7965-4275-a61a-ca072cb99b5c/shot_desktop.0c1e1249dd.webp" width="100%" alt="SaaS App Dashboard Starter — Commerce operations analytics, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Commerce operations analytics</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=a64a33a3-7965-4275-a61a-ca072cb99b5c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=fecc80f5-7483-4d1d-8c81-f8ee451d2870&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/saas-app-dashboard-starter/fecc80f5-7483-4d1d-8c81-f8ee451d2870/shot_desktop.d68bc6dc4e.webp" width="100%" alt="SaaS App Dashboard Starter — Subscription product analytics, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Subscription product analytics</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=fecc80f5-7483-4d1d-8c81-f8ee451d2870&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=aa4ad3fa-4a25-4da0-b2db-41b21e198663&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/saas-app-dashboard-starter/aa4ad3fa-4a25-4da0-b2db-41b21e198663/shot_desktop.749b8fb899.webp" width="100%" alt="SaaS App Dashboard Starter — Subscription product analytics, built by GPT-6 Astra in Codex"></a><br>
<b>Subscription product analytics</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6 Astra in Codex · <a href="https://vibefather.ai/templates/saas-app-dashboard-starter?case=aa4ad3fa-4a25-4da0-b2db-41b21e198663&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Product name | Quillmere Analytics |
| `[WORKSPACE]` | Primary workspace | Brindle Research |
| `[AUDIENCE]` | Product audience | Product teams at subscription software companies |
| `[FOCUS]` | Analytics focus | Account engagement and expansion |
| `[OWNER]` | Demo owner | Mira Calder |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/saas-app-dashboard-starter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A developer tools startup: set [BRAND] to your product, [FOCUS] to API usage and error rates, and rewrite the integration list for your own SDK connections.
- A subscription analytics team: keep [AUDIENCE] as product teams, set [FOCUS] to expansion revenue, and adjust the account health and expansion value fields to your metrics.
- A founder building a client portal: set [WORKSPACE] to the client name, [OWNER] to the account lead, and trim the settings sections to profile and invoices.
- An internal operations tool: point [AUDIENCE] at your ops staff, set [FOCUS] to fulfillment tracking, and replace the seeded account records with your supplier or order list.

## FAQ

### What screens does the SaaS App Dashboard Starter include after someone signs in?
The SaaS App Dashboard Starter covers the logged-in product: a populated overview with comparison charts and account health, an account directory with search, filters, columns, pagination and a detail drawer, a workspace switcher, notifications, and settings for profile, member roles, pending invitations, demo API keys, plan selection, usage and invoice downloads. Sign-in, sign-up, password reset and a four-step onboarding flow are included too.

### How do I connect the SaaS App Dashboard Starter to a real backend or payment provider?
All simulated service calls and persistence live in one local adapter file, including loadState, saveState, signIn, signUp, inviteMember, connectIntegration, createApiKey, changePlan and makeInvoiceDownload. Replace those functions with your own API calls to connect real authentication, billing or email. The interface screens never fetch directly, so the adapter is the only boundary you need to change.

### Can I use the SaaS App Dashboard Starter as the base for a client project?
Commercial and client use of the SaaS App Dashboard Starter needs a Pro membership, which also gives you the full prompt and the demo source code. The published brief, stack and variables are visible publicly. Free prompts and DESIGN.md files across VibeFather are licensed for personal, non-commercial use only.

### How do I change the brand, audience and metrics in the SaaS App Dashboard Starter?
Set [BRAND], [WORKSPACE], [AUDIENCE], [FOCUS] and [OWNER] in the content file, then rewrite every matching headline, label and sample record so the copy stays coherent. Metric names, chart descriptions, account detail labels and insight copy follow [FOCUS], while onboarding guidance and account examples follow [AUDIENCE]. The second seeded workspace, Fable Quarry Lab, should be rewritten the same way.

### Does the SaaS App Dashboard Starter save my changes, and what happens if browser storage is blocked?
The SaaS App Dashboard Starter persists changes in browser storage after successful mutations, so theme, workspace selection and edits survive a reload. If storage is denied, full or malformed, the app recovers to valid seed state, falls back to an in-memory store and shows a compact Session only indicator. No real passwords or credentials are ever stored.

### How do I build a SaaS app dashboard starter with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add saas-app-dashboard-starter, replace [BRAND], [WORKSPACE], [AUDIENCE] and [FOCUS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the SaaS App Dashboard Starter demo?
The Commerce operations analytics case was built by MiniMax M4 in MiniMax Code; the Subscription product analytics case was built by GLM-5.4 in ZCode; the Commerce operations analytics case was built by Gemini 4 Neon in Antigravity; the Subscription product analytics case was built by Kimi K3.1 Pro in Kimi Code; the Subscription product analytics case was built by GPT-6 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the SaaS App Dashboard Starter template use?
SaaS App Dashboard Starter is a 11-page site built with React, with page transitions and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the SaaS App Dashboard Starter template free to use?
SaaS App Dashboard Starter is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the SaaS App Dashboard Starter template work on mobile?
Yes. Every SaaS App Dashboard Starter build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [SaaS App Dashboard Starter on VibeFather](https://vibefather.ai/templates/saas-app-dashboard-starter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
