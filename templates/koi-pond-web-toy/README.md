# Koi Pond Web Toy

> A code-drawn koi pond with four seasons, night mode, touch ripples and a 25-minute focus timer.

<a href="https://vibefather.ai/templates/koi-pond-web-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/koi-pond-web-toy/8efc33b2-f202-41e2-95ec-7e2b006fab13/webp.f61ec1b8a7.webp" width="100%" alt="Koi Pond Web Toy — Interactive Koi Pond Canvas Toy with Seasons built by Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/koi-pond-web-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Koi Pond Web Toy is a single full-screen scene: a garden pond seen from directly above, drawn entirely in code with a small WebGL water shader and Canvas 2D on top. There are no image, video or audio files in the build. Koi swim with a spine-chain body wave, translucent fins and a glide-and-kick rhythm, light caustics crawl across the pond floor, and lily pads, stepping stones and the vermilion rail of a wooden bridge frame the water. The palette is fixed and easy to remember: ink-teal water, vermilion fish, cream type and gold light.

It suits developers and creators who want a shareable canvas demo, a calm page to keep open on a second monitor, or a starting point for their own generative scene. Four seasons cross-fade into each other (spring petals, summer lotus and dragonflies, autumn ginkgo, winter ice and snow), and night mode adds fireflies and wobbling lantern reflections on top of any of them. Three gestures do three distinct things: tap for ripples, press and hold to scatter food and watch the school gather, drag to draw a current the fish follow. A rain toggle seeds the surface with drops, a generative pentatonic soundtrack is synthesized in the browser once you turn it on, and focus mode hides the interface and runs a 25-minute timer that ends on a soft chime.

To adapt it, change the name, tagline, opening season, number of koi and session length through the variables. All copy lives in one content file and every scene parameter sits in a handful of small TypeScript modules, so swapping the fish roster or the seasonal dressing is a contained edit. Quality scales down on phones by capping pixel ratio and thinning fish and particles, and reduced-motion settings calm the whole pond. The default pond is called Emberfin, an invented name.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md) |
| Style | [Dark](../../styles/dark.md), [Minimal](../../styles/minimal.md) |
| Effects | Drag & Physics, Generative / Canvas, Micro-interactions |
| Stack | Vite 5 + TypeScript, no UI framework + Vanilla CSS + lucide-static |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/koi-pond-web-toy?case=8efc33b2-f202-41e2-95ec-7e2b006fab13&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/koi-pond-web-toy/8efc33b2-f202-41e2-95ec-7e2b006fab13/shot_desktop.a3b20c2211.webp" width="100%" alt="Koi Pond Web Toy — Summer night study pond, built by Claude Opus 5.5 in Claude Code"></a><br>
<b>Summer night study pond</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Claude Code · <a href="https://vibefather.ai/templates/koi-pond-web-toy?case=8efc33b2-f202-41e2-95ec-7e2b006fab13&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Name of the pond | Emberfin |
| `[TAGLINE]` | One line under the title | A small pond for long thoughts. |
| `[START_SEASON]` | Season the pond opens in | autumn |
| `[START_NIGHT]` | Open in night mode | off |
| `[KOI_COUNT]` | Number of koi on a desktop screen | 9 |
| `[FOCUS_MINUTES]` | Length of a focus session in minutes | 25 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add koi-pond-web-toy` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A meditation or breathwork teacher: set BRAND to your studio name, write a short TAGLINE, and set FOCUS_MINUTES to match your session length so the timer fits your practice.
- A developer building a portfolio piece: keep the default Emberfin pond, set START_SEASON and START_NIGHT to the mood you want on first load, and share the scene as your canvas demo.
- A small studio making a client gift page: rename BRAND to the client, lower KOI_COUNT for a quieter scene, and set START_SEASON to a season that matches their launch.
- A creator keeping a desk tab open: set TAGLINE to a line you want to read while working, choose START_SEASON autumn or winter, and set FOCUS_MINUTES to your own work block.

## FAQ

### What can I actually do in the Koi Pond Web Toy besides watch the fish?
The Koi Pond Web Toy responds to three gestures: tap the water for ripples, press and hold to scatter food so the school gathers, and drag to draw a current the koi follow. A rain toggle adds drops to the surface, a generative pentatonic soundtrack plays once you turn it on, and focus mode hides the interface and runs a timer that ends on a soft chime.

### Is the Koi Pond Web Toy free to use, and what does the free version include?
The Koi Pond Web Toy is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build your own pond for yourself at no cost. Commercial or client work needs Pro, which also brings the source code of the demos. The demo was built with Claude Opus 5.5 in Claude Code.

### How do I change the seasons, night mode and number of fish in the pond?
Set START_SEASON to spring, summer, autumn or winter, START_NIGHT to on or off, and KOI_COUNT to a whole number from 4 to 16. BRAND, TAGLINE and FOCUS_MINUTES work the same way. The pond also reads season, night and rain as query parameters on load, so you can link straight to a state without editing anything.

### Are there image or audio files in the Koi Pond Web Toy build?
No. The Koi Pond Web Toy draws the entire pond in code, using a small WebGL water shader with a Canvas 2D fallback for the surface and Canvas 2D for the koi, lily pads, stepping stones, bridge and particles. The soundtrack is synthesized in the browser rather than loaded as a file, so the build carries no image, video or audio assets.

### How does the Koi Pond Web Toy keep the pond calm for people who prefer less motion?
The Koi Pond Web Toy scales quality down on phones and slower devices by capping pixel ratio and thinning fish and particles, and reduced-motion settings calm the whole pond. A single seeded random generator places fish, pads and particle paths, so every load opens on the same composition rather than a different scene each time.

### How do I build a koi pond web toy with AI?
Copy the prompt from this page or run npx vibefather add koi-pond-web-toy, replace [BRAND], [TAGLINE], [START_SEASON] and [START_NIGHT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Koi Pond Web Toy demo?
The Summer night study pond case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Koi Pond Web Toy template use?
Koi Pond Web Toy is a single-page site built with Plain HTML, with drag & physics, generative / canvas and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Koi Pond Web Toy template for a client or a business?
The Koi Pond Web Toy prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Koi Pond Web Toy template work on mobile?
Yes. Every Koi Pond Web Toy build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [Code-drawn koi pond web toy with switchable seasons, night mode and a focus timer](https://www.24vids.com/video/never-seen-a-model-this-powerfulclaude-fable-5-just-helped-me-build-this-whole-p-tw-2072648308846370897) by @ann_nnng
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Koi Pond Web Toy on VibeFather](https://vibefather.ai/templates/koi-pond-web-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
