# Fashion Online Store <sup>PRO</sup>

> Four-page fashion storefront with filterable collections, variant product pages, a cart drawer and a mock checkout.

<a href="https://vibefather.ai/templates/fashion-online-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/fashion-online-store/106e7582-2eb4-4e08-8635-cce354cb7848/webp.a691e22d48.webp" width="100%" alt="Fashion Online Store — Fashion Store with Cart Drawer built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/fashion-online-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A four-page storefront for a small fashion label: a campaign home with new arrivals and a materials strip, a shop page with category, size and color filters plus sorting, product pages with galleries, color and size variants, quantity and a size guide, an about page telling the label's story, a slide-over cart drawer with a free-shipping progress bar, and a mock checkout that runs shipping form → review → order placed entirely in the browser. The default content follows an invented linen-and-merino label in Lisbon, but the structure suits any apparel brand: change the label, city, materials and shipping threshold and every product line, filter and policy still reads true. The cart persists in localStorage across pages and reloads; the checkout never charges and says so. The look is quiet luxury: warm white and bone, near-black ink, one muted ochre accent, Playfair Display headlines over Figtree, oversized photography with whisper-quiet motion. Garment photography shows forms, hangers, folds and details — no faces anywhere. To adapt it, swap the variables and rewrite the copy in one content file; products, filters, policies and the announcement bar all read from it.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md) |
| Style | [Minimal](../../styles/minimal.md), [Luxury](../../styles/luxury.md), [Editorial](../../styles/editorial.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 4 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/fashion-online-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/fashion-online-store?case=106e7582-2eb4-4e08-8635-cce354cb7848&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/fashion-online-store/106e7582-2eb4-4e08-8635-cce354cb7848/shot_desktop.d46d1129ac.webp" width="100%" alt="Fashion Online Store — Cotton label in Portland, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Cotton label in Portland</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/fashion-online-store?case=106e7582-2eb4-4e08-8635-cce354cb7848&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/fashion-online-store?case=4a4dd574-4bb6-4841-83cb-2236363d986f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/fashion-online-store/4a4dd574-4bb6-4841-83cb-2236363d986f/shot_desktop.0c7958f7e9.webp" width="100%" alt="Fashion Online Store — Linen label in Lisbon, built by GLM-5.3 in ZCode"></a><br>
<b>Linen label in Lisbon</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/fashion-online-store?case=4a4dd574-4bb6-4841-83cb-2236363d986f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Label name | Fold and Grain |
| `[CITY]` | Studio city | Lisbon, Portugal |
| `[MATERIAL]` | Materials | Linen and merino |
| `[SHIP_FREE]` | Free shipping over | 200 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/fashion-online-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A slow-fashion knitwear label: set MATERIAL to wool and cashmere, list your knits with color and size variants, and rewrite the care facts for hand washing.
- A menswear studio in Copenhagen: set BRAND and CITY, trim the collection to shirts and trousers, and shorten the about story to a workshop note.
- A jewelry maker selling online: keep the filterable shop grid, swap garment sizes for ring and chain lengths, and adjust the size guide table.
- A creator's capsule merch drop: use the campaign home and new arrivals band for one small run, and point the newsletter form at your list.

## FAQ

### How do I change the brand name, city, materials and free-shipping threshold in the Fashion Online Store?
The Fashion Online Store template drives its wordmark, page titles, announcement bar, footer email and cart storage keys from four variables: BRAND, CITY, MATERIAL and SHIP_FREE. Set them once and rewrite the copy in the single content file, and the announcement bar, cart drawer progress bar, product fabric lines, about story and checkout review all follow. Keep exactly two materials and a shipping threshold between 100 and 300.

### How does the cart and mock checkout work in the Fashion Online Store template?
The Fashion Online Store template keeps cart lines in the browser, keyed by product, color and size, so the drawer and its free-shipping progress bar survive page changes and reloads. Checkout runs shipping form, then review, then order placed entirely in the browser. Nothing is submitted or charged, and the flow says so. To take real orders you would connect the form and cart to a payment or order service yourself.

### Can I use the Fashion Online Store template for a client's clothing brand?
Client and commercial work on the Fashion Online Store template needs Pro, which also gives you the full prompt and the source code of the demos. The published brief, stack and variables are visible to anyone. Free use of prompts and DESIGN.md files covers personal, non-commercial projects only. With Pro, set the four variables to the client's label, city, materials and shipping threshold, then rewrite the content file.

### How do I add a wine club signup to a winery website built with AI?
That question is about a winery site, not this template. The Fashion Online Store template does include a newsletter signup block that you can point at a mailing list, plus a contact block on the about page. A winery build would need its own prompt and content. Start from the template closest to the business you are building for and change the copy and variables.

### What should I change first in the Fashion Online Store template?
Start with the four variables: BRAND, CITY, MATERIAL and SHIP_FREE. Then replace the invented Lisbon linen-and-merino products with your own garments, colors, sizes and prices, and check that the shop filters, sort options and size guide still make sense for what you sell. Finally rewrite the about story and care facts, and confirm the announcement bar matches your shipping rule.

### How do I build a fashion online store with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add fashion-online-store, replace [BRAND], [CITY], [MATERIAL] and [SHIP_FREE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Fashion Online Store demo?
The Cotton label in Portland case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Linen label in Lisbon case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Fashion Online Store template use?
Fashion Online Store is a 4-page site built with React, Motion and Tailwind CSS, with scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Fashion Online Store template free to use?
Fashion Online Store is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Fashion Online Store template work on mobile?
Yes. Every Fashion Online Store build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [Fashion Online Store on VibeFather](https://vibefather.ai/templates/fashion-online-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
