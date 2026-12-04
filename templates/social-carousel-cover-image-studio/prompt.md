# Social Carousel Cover Image Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A browser-based social media cover and multi-slide carousel generator studio called [BRAND] tailored for [NICHE], pre-seeded with a realistic 5-slide deck ('[DEFAULT_SERIES]' by [AUTHOR_HANDLE]). Left studio inspector edits slides, copy, badges, author handle, 6 original themes, accent colors and aspect ratios (3:4, 4:5, 16:9); right live canvas renders the slide accurately and exports crisp 2x high-DPI PNG images directly via pure HTML5 Canvas 2D with zero backend or tainted external images.

- Audience: Creators, technical bloggers, social media marketers and indie founders producing consistent cover cards and carousel posts.
- Goal: Turn rough notes into cohesive, publication-grade social cover images and carousels downloadable as crisp 2x PNG files in under a minute.
- Tone: Focused, creative-tool precision, visually expressive and effortless.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/newsreader (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (600, 700), @fontsource/inter (400, 500, 600), @fontsource/newsreader (600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx so document.fonts.ready guarantees exact bundled typography on Canvas 2D export.
  - Build src/canvasExport.ts using pure HTML5 Canvas 2D (no external images, zero CORS taint) that faithfully draws all 6 visual themes, gradients, grid lines, accent badges, multi-line wrapped headlines/body text, slide index dots and author footer at 2x resolution (e.g. 2160x2880 for 3:4, 2160x2700 for 4:5, 2560x1440 for 16:9) and triggers real .png Blob download.
  - Store the 6 theme definitions, default 5-slide carousel ('[DEFAULT_SERIES]') and presets in src/content.ts; persist edits to localStorage with a clean 'Reset Deck' button.

## Variables
- [BRAND] — Studio tool name (default: "DeckPress"). Invented visual studio name
- [AUTHOR_HANDLE] — Default author handle (default: "@nora.studio"). Creator handle stamped on slide footers
- [DEFAULT_SERIES] — Sample carousel series tag (default: "UI Craft Notes · Vol. 08"). Eyebrow tag printed on default sample slides
- [NICHE] — Content focus (default: "interface design, typography and product craft"). Topic of the pre-seeded sample carousel
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/social-carousel-cover-image-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/social-carousel-cover-image-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/social-carousel-cover-image-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
