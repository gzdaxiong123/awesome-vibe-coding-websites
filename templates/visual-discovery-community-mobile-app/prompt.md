# Visual Discovery Community Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true three-breakpoint responsive visual discovery community PWA for [BRAND], a community of [MEMBER_COUNT] sharing [COMMUNITY_TOPIC] from [CITY] and beyond. Zero fake phone bezel: mobile (< 768px) uses a 2-column masonry feed and fixed bottom tab bar (Explore, Following, Post, Saved), while desktop (>= 1024px) expands into a left navigation rail and 4-column masonry feed. Features topic tabs, live search, cohesive editorial photography, an interactive note detail sheet with multi-slide viewer and threaded comments, custom Saved boards and a working Create Post composer persisted to localStorage.

- Audience: Design enthusiasts, home stylists, independent makers and creators discovering and saving visual lifestyle ideas on phone and desktop.
- Goal: Deliver an effortless, tactile visual browsing, saving and posting community experience that feels native on phones and expansive on desktop monitors.
- Tone: Warm, editorial, curated, tactile and community-driven.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (600, 700, 800) and @fontsource/inter (400, 500, 600) in src/main.tsx.
  - Download all 6 generated editorial WebP photographs into public/images/ and reference them with relative paths ('./images/...') so static hosting works cleanly.
  - Centralize all seeded notes (at least 10 rich visual notes reusing the 6 cohesive photos with distinct framing/carousels), creators, topic tags, default comments and collection boards in src/content.ts; persist likes, bookmarks, follows, comments, custom boards and newly created posts in localStorage.
  - Implement safe bottom padding (pb-24 on mobile) so the fixed bottom tab bar never covers the last row of masonry cards.

## Variables
- [BRAND] — Community app name (default: "Looma"). Short invented visual community brand
- [COMMUNITY_TOPIC] — Community theme (default: "interiors, ceramics, desk setups and daily craft"). What members photograph and share
- [CITY] — Featured cities (default: "Copenhagen & Seattle"). Fictional editorial community hubs
- [MEMBER_COUNT] — Community size (default: "82,400 curators"). Short member count label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/visual-discovery-community-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/visual-discovery-community-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/visual-discovery-community-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
