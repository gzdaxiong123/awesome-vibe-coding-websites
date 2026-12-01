# Weather Forecast App

> Atmospheric weather app with live animated Canvas sky scenes, 10-day bars, AQI, wind compass, radar timeline, and 6 cities.

<a href="https://vibefather.ai/templates/weather-forecast-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/weather-forecast-app/dde3ed94-1f57-47db-ba84-1b321162e232/webp.f24fb1d446.webp" width="100%" alt="Weather Forecast App — Animated Atmospheric Weather Dashboard App built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/weather-forecast-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A vivid atmospheric weather forecast web app powered by a real-time HTML5 Canvas sky backdrop that shifts palette and particle physics across 7 weather conditions (Sunny, Cloudy, Rain, Snow, Fog, Thunderstorm, Clear Night with Stars). Features current conditions, a 24-hour hourly strip, a 10-day forecast with temperature range bars, Air Quality Index gauge, UV index, SVG Wind Compass, Sunrise/Sunset and Moon Phase dial, stylized interactive Radar Map with playback slider, saved cities in localStorage, °C/°F unit toggles, and six seeded cities cleanly isolated behind one weatherAdapter.ts file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [Web App](../../types/web-app.md) |
| Style | [Minimal](../../styles/minimal.md), Glassmorphism |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 2 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/weather-forecast-app?case=dde3ed94-1f57-47db-ba84-1b321162e232&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/weather-forecast-app/dde3ed94-1f57-47db-ba84-1b321162e232/shot_desktop.15e702e7c7.webp" width="100%" alt="Weather Forecast App — Cirrus Forecast, built by GPT-6.2 Sol in Codex"></a><br>
<b>Cirrus Forecast</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/weather-forecast-app?case=dde3ed94-1f57-47db-ba84-1b321162e232&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/weather-forecast-app?case=37f386ec-a4a0-4e2d-bed9-c44e8c8f6fc7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/weather-forecast-app/37f386ec-a4a0-4e2d-bed9-c44e8c8f6fc7/shot_desktop.c2cd3bca47.webp" width="100%" alt="Weather Forecast App — Skyloom Weather, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Skyloom Weather</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/weather-forecast-app?case=37f386ec-a4a0-4e2d-bed9-c44e8c8f6fc7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App Name | Skyloom Weather |
| `[TAGLINE]` | Short Subtitle | Live atmospheric skies and precision local forecasts. |
| `[DEFAULT_CITY]` | Default Starting City | San Francisco |
| `[ADAPTER_LABEL]` | Adapter Badge Label | weatherAdapter.ts · Seeded Data |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add weather-forecast-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A regional tourism board: set BRAND to your destination, seed DEFAULT_CITY with local towns, and replace the radar map with your coastline and mountain areas.
- A sailing or outdoor club: keep the wind compass and UV gauge, set DEFAULT_CITY to your harbor, and trim the 10-day list to the days members sail.
- A university weather lab: use the weatherAdapter.ts file to plug in your own station feed and keep the seven Canvas scenes as a teaching visual.
- A travel app starter: set BRAND and TAGLINE for your product, seed the six cities with your destinations, and link saved cities to your booking flow.

## FAQ

### Is the Weather Forecast App template free?
The Weather Forecast App template is free to use for personal, non-commercial projects. Its prompt and DESIGN.md are published under CC BY-NC 4.0, so you can build and learn with it at no cost. Commercial or client work, and access to the full prompt plus demo source code, requires a Pro membership on VibeFather.

### How do I connect the Weather Forecast App to a real weather API?
The Weather Forecast App template keeps all six seeded cities, 24-hour series, 10-day forecasts and radar tracks in one weatherAdapter.ts file behind a clean WeatherAdapter interface. To use live data, replace the seeded calls in that file with requests to your chosen weather API and keep the same shape. The rest of the interface, including the Canvas sky scenes and gauges, reads from the adapter and needs no changes.

### Can I change the default city and the six seeded cities in the Weather Forecast App?
Yes. Set DEFAULT_CITY to the city you want loaded on first visit, and edit the seeded city list inside weatherAdapter.ts to match your region. Each city carries its own hourly and 10-day data plus radar tracks, so update those alongside the name. Saved cities and the °C/°F preference persist in localStorage, so returning visitors keep their selection.

### What weather conditions and visual effects does the Weather Forecast App template include?
The Weather Forecast App template draws seven animated Canvas sky scenes: Sunny, Cloudy, Rain, Snow, Fog, Thunderstorm and Clear Night with Stars. Each shifts palette and particle motion, with drifting clouds, slanted rain, snowflakes, mist bands, lightning and twinkling stars. A preview bar lets visitors switch all seven scenes, and the layout respects prefers-reduced-motion by showing a static scene.

### What should I change first in the Weather Forecast App template to make it mine?
Start with the four variables: set BRAND and TAGLINE in the top bar and Saved Cities header, choose DEFAULT_CITY, and update ADAPTER_LABEL in the footer to describe your data source. Then rewrite the copy in the content file for your audience and adjust the seeded cities and radar region. The Canvas sky engine and telemetry gauges keep working as they are.

### How do I build a weather forecast app with AI?
Copy the prompt from this page or run npx vibefather add weather-forecast-app, replace [BRAND], [TAGLINE], [DEFAULT_CITY] and [ADAPTER_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Weather Forecast App demo?
The Cirrus Forecast case was built by GPT-6.2 Sol in Codex; the Skyloom Weather case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Weather Forecast App template use?
Weather Forecast App is a 2-page site built with React, Tailwind CSS, Vite and Canvas, with micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Weather Forecast App template for a client or a business?
The Weather Forecast App prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Weather Forecast App template work on mobile?
Yes. Every Weather Forecast App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Weather Forecast App on VibeFather](https://vibefather.ai/templates/weather-forecast-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
