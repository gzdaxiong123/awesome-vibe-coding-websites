# Mobile Digital Wallet Banking App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true full-bleed responsive mobile-first digital wallet and personal neobank PWA called [BRAND] for [ACCOUNT_HOLDER] (starting sample balance '[PRIMARY_BALANCE]', flagship virtual card '[CARD_TIER]'). Mobile uses a clean 4-tab bottom bar (Wallet, Cards, Transfer, Insights); desktop uses an adaptive left sidebar + balanced financial dashboard (zero fake phone bezel!). Features a sleek dark-obsidian default theme (#0A0D12) plus a working Light Mode toggle, interactive 3D-tilting virtual debit & virtual-disposable cards (with Reveal Mock Digits, Freeze Card toggle and live Monthly Spending Limit slider), Quick Send-Money flow to fictional contacts with custom SVG portrait avatars & animated receipt confirmation, multi-currency pockets (USD/EUR/GBP/JPY), interactive categorized SVG spending chart and searchable transaction feed persisted in localStorage (clearly labeled 'Sample Demo Account').

- Audience: Fintech founders, digital banking product teams, indie makers and mobile web developers prototyping consumer finance PWAs.
- Goal: Provide a high-trust, tactile digital wallet & card-controls PWA starter with genuinely working client-side financial interactions.
- Tone: Calm precision fintech, executive clarity, tactile physical-card polish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/plus-jakarta-sans (600, 700, 800), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store initial wallet balances across 4 currency pockets (USD, EUR, GBP, JPY), 2 virtual cards (Primary Debit + Disposable Online Card), 5 fictional transfer contacts and 10 realistic categorized sample transactions in src/content.ts; persist transfers, card freeze state, spending limits and theme mode in localStorage with a subtle 'Reset Demo' control.

## Variables
- [BRAND] — Neobank app name (default: "Vespera"). Invented digital wallet brand
- [ACCOUNT_HOLDER] — Account holder name (default: "Claire Okafor"). Fictional wallet owner
- [PRIMARY_BALANCE] — Starting USD sample balance (default: "$24,680.40"). Headline formatted balance
- [CARD_TIER] — Primary virtual card label (default: "Vespera Obsidian · Virtual"). Name engraved on virtual card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-digital-wallet-banking-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-digital-wallet-banking-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-digital-wallet-banking-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
