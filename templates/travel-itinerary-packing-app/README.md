# Travel Itinerary & Packing App <sup>PRO</sup>

> Sunlit 5-day coastal trip companion PWA with timeline stops, FX budget converter, and packing list.

<a href="https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/travel-itinerary-packing-app/58a7f4ca-414d-46d1-9e2b-89983bce7605/webp.130c7e55f1.webp" width="100%" alt="Travel Itinerary &amp; Packing App — Coastal Trip Itinerary &amp; Packing List PWA built by GLM-5.4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Travel Itinerary & Packing App is a sunlit, editorial trip companion PWA pre-seeded with a fictional 5-day coastal getaway itinerary along Cala Sol. Built with true three-breakpoint responsiveness and zero fake phone frames, mobile screens under 768px navigate cleanly through a fixed bottom four-tab bar (Itinerary, Budget, Packing, Places), while desktop screens expand into a full-height sidebar and a split schedule timeline paired with a stylized coastal route map, expandable booking details, and live packing readiness summary. Six cohesive golden-hour coastal photographs bring the destination to life across Day 1 through Day 5 stops covering flights, boutique cliffside check-in, seaside dining, coastal hikes, and sunset sails. Travelers can add new stops, edit or reorder existing schedule blocks, inspect confirmation details, track trip spending across a live multi-currency mock converter (USD, EUR, JPY, GBP), check off categorized packing items with a live progress bar, and curate saved places with tags and notes—all persisted in localStorage. Anchored in sunlit sand (#FDFBF7) and ocean ink (#0F2537) with Mediterranean teal (#0D9488) and sunset coral (#F97316), it self-hosts Fraunces, Plus Jakarta Sans, and JetBrains Mono. Customize the app brand, destination, traveler names, and trip budget inside src/content.ts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | Page Transitions, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/travel-itinerary-packing-app?case=58a7f4ca-414d-46d1-9e2b-89983bce7605&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/travel-itinerary-packing-app/58a7f4ca-414d-46d1-9e2b-89983bce7605/shot_desktop.8e15764629.webp" width="100%" alt="Travel Itinerary &amp; Packing App — Island hopping summer ferry trip, built by GLM-5.4 in ZCode"></a><br>
<b>Island hopping summer ferry trip</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/travel-itinerary-packing-app?case=58a7f4ca-414d-46d1-9e2b-89983bce7605&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Travel app name | CovePass |
| `[DESTINATION]` | Coastal destination | Cala Sol Coast |
| `[TRAVELERS]` | Travelers label | Elena & Marco |
| `[TRIP_BUDGET]` | Trip budget cap | $2,800 |
| `[TRIP_DURATION]` | Trip duration tag | 5 Days · 4 Nights |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A honeymoon planner: set DESTINATION to the couple's coast, TRAVELERS to their names, and rewrite the Day 1 to Day 5 stops for flights, check-in, dinners and a sunset sail.
- A solo digital nomad: set TRAVELERS to one name, lower TRIP_BUDGET, and swap the packing categories for laptop gear, adapters and workday items.
- A group trip organizer: widen TRAVELERS to the whole party, add shared expense lines to the budget tab, and tag saved places as must-see or backup.
- A boutique travel agency: set BRAND to the agency name, replace the mock converter copy with your booking notes, and link confirmation details to your own references.

## FAQ

### How do I change the destination and travelers in the Travel Itinerary & Packing App?
The Travel Itinerary & Packing App keeps its copy in one content file, so you set BRAND, DESTINATION, TRAVELERS, TRIP_BUDGET and TRIP_DURATION there and the trip header, map labels and budget target update together. You also rewrite the seeded Day 1 to Day 5 stops, expenses, packing items and saved places for your own trip, then ask your AI agent to adjust the six coastal photographs to match.

### Can the Travel Itinerary & Packing App track spending in more than one currency?
The Travel Itinerary & Packing App includes a live multi-currency mock converter covering USD, EUR, JPY and GBP, and trip spending is tracked against the TRIP_BUDGET cap you set. The rates are mock values, not a live feed, because the template has no backend or external APIs. If you need real exchange rates, ask your AI coding agent to connect a rates service and keep the same budget panel layout.

### Does the packing list in the Travel Itinerary & Packing App save my check-offs?
Yes. The Travel Itinerary & Packing App stores every packing check-off, new itinerary stop, expense and saved place in localStorage, so your progress survives a page reload on the same device. The packing tab groups items by category and shows a live readiness bar. Because storage is local to the browser, a different device or a cleared cache starts from the seeded trip again unless you add a backend.

### Can I use the Travel Itinerary & Packing App for a client travel project?
Commercial and client use of the Travel Itinerary & Packing App needs Pro. Pro templates show the brief, stack and variables publicly and the full prompt to Pro members, and the source code of the demos comes with Pro. Free prompts and every DESIGN.md are licensed for personal, non-commercial use only under CC BY-NC 4.0, so a paid client trip app needs the Pro route.

### How do I add a new stop or reorder days in the Travel Itinerary & Packing App?
The Travel Itinerary & Packing App lets travelers add new stops and edit or reorder existing schedule blocks directly in the itinerary timeline, then open expandable booking details for confirmation references. Each stop sits under its Day 1 to Day 5 heading, so reordering means moving blocks between days. All changes persist in localStorage. To change the seeded trip itself, edit the trip data your AI agent generated and rebuild.

### How do I build a travel itinerary & packing app with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add travel-itinerary-packing-app, replace [BRAND], [DESTINATION], [TRAVELERS] and [TRIP_BUDGET] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Travel Itinerary & Packing App demo?
The Island hopping summer ferry trip case was built by GLM-5.4 in ZCode. Each build used the published prompt with nothing added.

### What tech stack and pages does the Travel Itinerary & Packing App template use?
Travel Itinerary & Packing App is a single-page site built with React and Tailwind CSS, with page transitions and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Travel Itinerary & Packing App template free to use?
Travel Itinerary & Packing App is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Travel Itinerary & Packing App template work on mobile?
Yes. Every Travel Itinerary & Packing App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Travel Itinerary & Packing App on VibeFather](https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
