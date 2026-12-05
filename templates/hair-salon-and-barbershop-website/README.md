# Hair Salon and Barbershop Website

> Two-page salon site with stylist portraits, services with prices, a four-step booking flow stored in the browser.

<a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/hair-salon-and-barbershop-website/eeb70b05-6934-4ce6-bb0a-920780400605/webp.d7500952f0.webp" width="100%" alt="Hair Salon and Barbershop Website — Salon Site with Booking Flow built by MiniMax M4 and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/hair-salon-and-barbershop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A two-page website for an independent salon and barbershop: a home page with services, prices and durations, stylist profiles, a work gallery and reviews, and a dedicated booking page with a four-step appointment flow. The default content follows an invented six-chair shop in Chicago with four stylists, but the structure suits any salon, barbershop or grooming studio: change the brand, city, street and founding year and every section still holds. The home page opens on a full-bleed photograph of the room — deep green walls, brass-framed mirrors, leather chairs — then a price list grouped into cuts, color, beard and treatments with durations, four stylist cards each with their chair, specialties and working days, a gallery of finished work shot from behind and tool still lifes (no faces anywhere), three customer reviews and a marquee of short pull quotes. The booking page walks through service, stylist, day and time slot, and name, with client-side validation, then shows a confirmation card with a reference number, saved in the browser — no backend, no accounts, nothing submitted. The palette is forest green, warm cream and brass; Bodoni Moda sets the headlines in high-contrast fashion serif and Karla the body, both self-hosted. Closed weekdays disable their dates in the picker, and each stylist's working days filter the calendar. To adapt it, swap the variables and rewrite the copy in one content file; services, stylists, hours and slots all read from it.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Luxury](../../styles/luxury.md), [Editorial](../../styles/editorial.md) |
| Effects | Scroll Animation, Marquee, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?case=eeb70b05-6934-4ce6-bb0a-920780400605&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/hair-salon-and-barbershop-website/eeb70b05-6934-4ce6-bb0a-920780400605/shot_desktop.ec0f8ff45c.webp" width="100%" alt="Hair Salon and Barbershop Website — Neighborhood salon in Chicago, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Neighborhood salon in Chicago</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?case=eeb70b05-6934-4ce6-bb0a-920780400605&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?case=6c66894e-9023-4420-96be-6aed1cd05490&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/hair-salon-and-barbershop-website/6c66894e-9023-4420-96be-6aed1cd05490/shot_desktop.dd5ec2c064.webp" width="100%" alt="Hair Salon and Barbershop Website — Barbershop in Seattle, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Barbershop in Seattle</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?case=6c66894e-9023-4420-96be-6aed1cd05490&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Salon name | The Juniper Chair |
| `[CITY]` | City | Chicago, Illinois |
| `[STREET]` | Street | Rowan Street |
| `[FOUNDED]` | Year opened | 2019 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add hair-salon-and-barbershop-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A one-chair barber working alone: set BRAND and STREET, cut the stylist list to yourself, and keep only the cuts and beard groups in the price list.
- A color-focused salon: keep the four stylists, expand the color group with your own services and durations, and point the gallery at your finished work.
- A grooming studio for walk-ins: set FOUNDED to your year, rewrite the policies section around walk-in rules, and keep the open-now pill on the hours block.
- A mobile stylist with no shopfront: set CITY to your service area, replace the getting-here line with a travel note, and trim the stylist cards to one.

## FAQ

### How does the booking flow on the Hair Salon and Barbershop Website template work?
The booking page walks a client through four steps: service, stylist, day and time slot, then name and phone. Each step validates before it moves on, and closed weekdays plus each stylist's working days filter the calendar. The finished booking shows a confirmation card with a reference number and is saved in the browser, so it survives a reload. Nothing is sent to a server and no accounts are created.

### Is there a free hair salon website template I can build with an AI coding agent?
The Hair Salon and Barbershop Website template on VibeFather is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and the brief, stack and variables are public. Commercial or client work needs Pro, which also brings the full prompt and the demo source code. You can add it to a project with the VibeFather command and hand the prompt to Claude Code, Codex, Cursor or another agent.

### Can I change the salon name, city and street on this template for my own shop?
Yes. The Hair Salon and Barbershop Website template is driven by four variables: BRAND, CITY, STREET and FOUNDED. Changing BRAND updates the wordmark, page titles, footer, email address, saved booking key and the initials in booking reference numbers. CITY and STREET appear in the hero eyebrow, the getting-here line and the footer, and FOUNDED drives the Est. line and the story copy. All strings live in one content file.

### What sections come with the Hair Salon and Barbershop Website template?
The home page has a full-bleed hero photograph of the room, a price list grouped into cuts, color, beard and treatments with durations, four stylist cards with chairs, specialties and working days, a gallery of finished work, three customer reviews, a pull-quote marquee and an opening hours block with a live open-now indicator. The booking page adds the four-step flow, a confirmation card and a policies section. Both pages share a header and footer.

### How do I add a new stylist or service to the Hair Salon and Barbershop Website template?
Open the content file and add an entry to the services or stylists list. Each service carries its group, price and duration, and each stylist carries a chair, specialties and working days. The price list, stylist cards and booking calendar all read from those lists, so a new stylist's days automatically filter the available slots. Keep the copy short and concrete, in the same tone as the default shop.

### How do I build a hair salon and barbershop website with AI?
Copy the prompt from this page or run npx vibefather add hair-salon-and-barbershop-website, replace [BRAND], [CITY], [STREET] and [FOUNDED] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Hair Salon and Barbershop Website demo?
The Neighborhood salon in Chicago case was built by MiniMax M4 in MiniMax Code; the Barbershop in Seattle case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Hair Salon and Barbershop Website template use?
Hair Salon and Barbershop Website is a 2-page site built with React, Tailwind CSS and Motion, with scroll animation, marquee and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Hair Salon and Barbershop Website template for a client or a business?
The Hair Salon and Barbershop Website prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Hair Salon and Barbershop Website template work on mobile?
Yes. Every Hair Salon and Barbershop Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Hair Salon and Barbershop Website on VibeFather](https://vibefather.ai/templates/hair-salon-and-barbershop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
