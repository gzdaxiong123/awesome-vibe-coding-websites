# Stock Trading Dashboard <sup>PRO</sup>

> Explore a fictional market, read its tape, and follow a paper order from ticket to fill.

<a href="https://vibefather.ai/templates/stock-trading-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/stock-trading-dashboard/c63a370b-d7c4-489c-b2a8-9cb6c824e65f/webp.1ef0d01445.webp" width="100%" alt="Stock Trading Dashboard — Interactive Paper Trading Terminal built by GPT-6.2 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/stock-trading-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

The first thing you see in this paper trading workspace is a market already in motion. A watchlist tracks six imaginary companies, each with its own little price trace. Picking a row brings its candles, book and trade ticket into focus together. The dark canvas gives the colored candle bodies room to breathe. Signed changes and aligned figures make it possible to read the direction of a move without relying on color.

Use the timeframes to explore different parts of the price history, then inspect an individual candle for its open, high, low and close. You can layer a moving average and volatility bands over the price, or open a separate momentum plot underneath. Beneath the chart, an account blotter shows how open positions move with the tape. The portfolio view includes cash so you can see how much of the account is actually invested.

The order ticket connects to the same synthetic market as the chart. Market orders fill at the quoted side. A pending order has a visible trigger, remaining buying power and a cancel action. Refreshing the page brings back the account, open instructions and saved chart preferences. An educator can use it for a trading exercise, and a developer can use it to prototype a data-heavy product without opening a brokerage account. The issuer universe, initial account and desk name come from a small content configuration. A single adapter contains the simulated feed and execution rules, so the interface can stay intact when the underlying model changes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [Web App](../../types/web-app.md) |
| Style | [Terminal](../../styles/terminal.md), [Dark](../../styles/dark.md) |
| Effects | Generative / Canvas, Micro-interactions |
| Stack | Vite + React + TypeScript + Vanilla CSS |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Astra](../../models/gpt-6-2-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/stock-trading-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/stock-trading-dashboard?case=c63a370b-d7c4-489c-b2a8-9cb6c824e65f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/stock-trading-dashboard/c63a370b-d7c4-489c-b2a8-9cb6c824e65f/shot_desktop.fab7e3a5c4.webp" width="100%" alt="Stock Trading Dashboard — Industrial equities desk, built by GPT-6.2 Astra in Codex"></a><br>
<b>Industrial equities desk</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Astra in Codex · <a href="https://vibefather.ai/templates/stock-trading-dashboard?case=c63a370b-d7c4-489c-b2a8-9cb6c824e65f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/stock-trading-dashboard?case=fd7e58ff-c565-4a21-b0c6-6223436af45b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/stock-trading-dashboard/fd7e58ff-c565-4a21-b0c6-6223436af45b/shot_desktop.a07efa2ea5.webp" width="100%" alt="Stock Trading Dashboard — Maritime equities desk, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Maritime equities desk</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/stock-trading-dashboard?case=fd7e58ff-c565-4a21-b0c6-6223436af45b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Desk name | Rivetline Desk |
| `[PRIMARY_ISSUER]` | Featured company | Veylan Foundry |
| `[PRIMARY_SYMBOL]` | Featured synthetic ticker | VYL.X7 |
| `[OPENING_CASH]` | Starting cash in USD | 24500 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/stock-trading-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A finance instructor: set BRAND to your course desk, OPENING_CASH to a small practice balance, and use the order ticket for a lesson on market versus pending orders.
- A developer prototyping a data-heavy product: keep the market adapter but swap its simulated feed for your own data source, leaving the chart, book and blotter intact.
- A trading club: set PRIMARY_ISSUER and PRIMARY_SYMBOL to a fictional company your members follow, and rename the watchlist rows to match your own imaginary universe.
- A fintech design team: set BRAND to your product name and use the portfolio view and blotter to present account layouts before connecting real data.

## FAQ

### How do I change the companies on the watchlist and set my starting cash?
The Stock Trading Dashboard template keeps its issuer universe and account setup in a small content configuration. Set BRAND to your desk name, OPENING_CASH to the starting balance in USD, and PRIMARY_ISSUER and PRIMARY_SYMBOL to the featured company and ticker. The watchlist tracks six imaginary companies, so changing the universe means editing that configuration rather than the chart or order ticket.

### Can I use the Stock Trading Dashboard for a classroom trading exercise?
The Stock Trading Dashboard template is built for exactly that. Students can inspect a price move, try market and pending orders, cancel an instruction and watch open positions change as the simulated feed advances. The workspace keeps the notice "Simulated, not financial advice" visible, and no brokerage account or external API is needed, so an educator can run an exercise from a local build.

### Does the paper trading account and my open orders survive a page refresh?
Yes. The Stock Trading Dashboard template saves a versioned account and feed snapshot in the browser, including pending orders, fills, the selected symbol and chart settings. Refreshing the page brings back the account, open instructions and saved chart preferences. It seeds only on first use and recovers from malformed storage, so a broken save does not leave the workspace empty.

### How does the order ticket fill orders in this simulated market?
The order ticket connects to the same synthetic market as the chart. Market orders fill at the quoted side, and a pending order shows its trigger, remaining buying power and a cancel action. Execution rules live in one replaceable adapter alongside the simulated feed, so the interface stays intact if you change how the market behaves underneath.

### What do I need to change first to make the desk look like my own firm?
Start with the four variables: BRAND for the desk name, OPENING_CASH for the account balance, and PRIMARY_ISSUER and PRIMARY_SYMBOL for the featured company and ticker. Then rewrite the headlines, labels and feedback copy to match those values, keeping the same length and tone. The dark canvas, candle colors, moving average and volatility bands stay as described.

### How do I build a stock trading dashboard with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add stock-trading-dashboard, replace [BRAND], [PRIMARY_ISSUER], [PRIMARY_SYMBOL] and [OPENING_CASH] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Stock Trading Dashboard demo?
The Industrial equities desk case was built by GPT-6.2 Astra in Codex; the Maritime equities desk case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Stock Trading Dashboard template use?
Stock Trading Dashboard is a single-page site built with React, with generative / canvas and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Stock Trading Dashboard template free to use?
Stock Trading Dashboard is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Stock Trading Dashboard template work on mobile?
Yes. Every Stock Trading Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Stock Trading Dashboard on VibeFather](https://vibefather.ai/templates/stock-trading-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
