# Salon Fitness Membership Booking App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true full-bleed responsive mobile-first boutique wellness studio and personal-training booking PWA called [BRAND] ('[STUDIO_LOCATION]') for member [MEMBER_NAME] on '[PASS_PLAN]'. Mobile uses a clean 4-tab bottom bar (Book, Schedule, Pass, Account); desktop uses an adaptive left sidebar + balanced multi-column studio booking workspace (zero fake phone bezel!). Anchored by 6 cohesive architectural studio interior photographs downloaded locally into public/assets/ (each used uniquely across the studio spaces & featured classes!). Includes a 7-day interactive class & 1-on-1 schedule with modality/instructor filters, instant Seat Booking & Cancel flow (respecting 12-hour cancellation notice) that deducts/refunds live session credits, Waitlist toggle for full classes, Digital Membership Pass card with remaining credits + deterministic scannable SVG check-in QR code, and past visit history persisted in localStorage.

- Audience: Boutique fitness founders, Pilates studios, wellness spas, salons and local-service app builders shipping mobile booking PWAs.
- Goal: Create a calm, tactile architectural booking PWA starter with real schedule filtering, credit-pack booking, waitlists and QR check-in.
- Tone: Architectural sanctuary warmth, effortless hospitality, crisp editorial restraint.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/instrument-serif (400), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 6 cohesive boutique studio webp photographs from Assets into public/assets/ and load strictly via relative ./assets/<file> paths.
  - Build a deterministic SVG check-in QR matrix helper (src/qrCode.ts) so the Membership Pass displays a razor-sharp scannable-style QR code offline; store 7 days of varied classes & 1-on-1 sessions, 4 fictional instructors, 8 remaining credits and 4 past visits in src/content.ts persisted in localStorage.

## Variables
- [BRAND] — Boutique studio name (default: "Terra House"). Invented boutique wellness/Pilates club name
- [STUDIO_LOCATION] — Studio neighborhood & street (default: "Soho Loft · Mercer & Grand"). Compact studio location line
- [MEMBER_NAME] — Member full name (default: "Elena Rostova"). Fictional club member
- [PASS_PLAN] — Membership pass tier (default: "10-Class Movement Pack"). Active studio pack title
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/salon-fitness-membership-booking-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Alabaster `#FAF7F2` — Primary serene full-bleed studio background
- Porcelain Surface `#FFFFFF` — Class schedule rows, studio space cards and booking confirmation sheet
- Soft Charcoal `#1A1917` — Primary headings, digital pass dark card and active icons
- Warm Terracotta `#C85A32` — Primary Book Seat CTA, active day highlight and low-spots badge
- Calm Sage `#4A6B5D` — Booked/Confirmed badges, remaining credits accent and recovery modality tag
- Linen Tint `#F0EAE0` — Filter pill fills, day selector bar and subtle card accents
- Warm Hairline `#E4DDD2` — Crisp 1px structural borders

### Typography
- Studio brand masthead, class sanctuary titles and membership pass heading: Instrument Serif (OFL), weights 400
- Schedule list, instructor bios, booking policies and navigation: Inter (OFL), weights 400/500/600
- Class times (08:30 AM), spot counts ('2 spots left'), credits ('8 left') and pass ID: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: True full-bleed responsive PWA (zero fake phone frame!). Desktop 1440x900: 232px serene left sidebar (Brand, 4 views, Active Credits badge, [MEMBER_NAME] card) + balanced 8:4 Book Workspace (Left: Studio Spaces visual gallery + Interactive 7-Day Class & 1-on-1 Schedule; Right: sticky Digital Membership Pass preview + Next Booked Session summary so desktop opens with rich hospitality photography AND live pass utility!). Mobile 390x844: compact opaque 56px top bar, horizontal studio highlights + day strip + class list, and native 64px 4-tab bottom bar (Book, Schedule, Pass, Account) aligned on one baseline.
- Radius: Warm hospitality architecture curves: 18px on studio photography cards and digital pass, 12px on schedule rows and booking drawer, 999px on modality pills and Book CTAs.
- Motion: Smooth slide-up Booking Confirmation Sheet on mobile (centered modal on desktop) displaying seat count, 12-hour free cancellation policy and 1-tap Confirm Booking.
- Motion: Crisp credit-balance update and Waitlist toggle confirmation (instant under prefers-reduced-motion).
- Imagery: 6 cohesive architectural boutique studio photographs (reformer-studio, mat-movement-loft, infrared-recovery, strength-sanctuary, botanical-lounge, stretch-equipment)—each deployed uniquely across the featured studio spaces & modality banners with ZERO repeated adjacent photos, plus warm bespoke custom SVG editorial portrait avatars for all 4 instructors and [MEMBER_NAME] (zero flat initials!).

## Pages & Sections
### [BRAND] — Boutique Movement & Wellness Booking (`index.html`)
1. **Adaptive Shell — Desktop Left Rail & Mobile 4-Tab Bottom Navigation** — Desktop 232px solid alabaster/white rail with [BRAND] terracotta arch SVG mark, '[STUDIO_LOCATION]', 4 views ('Book Studio', 'My Schedule', 'Member Pass', 'Account'), live sage pill ('8 Credits Remaining') and [MEMBER_NAME] card with custom SVG editorial portrait. Mobile (<768px): compact opaque 56px header with [BRAND] + credit pill, plus native fixed 4-tab bottom bar ('Book', 'Schedule', 'Pass', 'Account') aligned cleanly on one baseline.
   Layout: Full-bleed responsive PWA chrome; zero fake phone bezel.
   Motion: Smooth tab switches.
2. **Book View — Architectural Studio Spaces & Interactive 7-Day Class Schedule** — Top balanced 3-card 'Explore Our Spaces' architectural strip showcasing crisp studio photography ('./assets/reformer-studio.webp' Reformer Hall, './assets/infrared-recovery.webp' Cedar Recovery Suite, './assets/mat-movement-loft.webp' Sunlit Mat Loft — clicking any space filters the schedule below!). Directly underneath: 7-day horizontal date picker strip ('Mon–Sun'), modality filter pills ('All', 'Reformer', 'Mat Mobility', 'Strength', 'Recovery', '1-on-1 Private') and instructor filter dropdown. Each schedule row displays mono start time + duration ('08:30 · 50 min'), class title, instructor name with custom SVG portrait avatar, studio room, remaining spots badge ('3 spots left' or 'Full · Waitlist'), and tactile Terracotta 'Book · 1 Credit' button (or 'Join Waitlist' / 'Booked ✓'). Clicking 'Book' opens the clean Confirmation Sheet detailing the 12-hour cancellation policy and deducting 1 credit live upon confirmation.
   Layout: 8-col main Book workspace beside a 4-col sticky 'Active Pass & Next Reservation' right panel on desktop; crisp vertical feed on mobile.
   Motion: Slide-up booking confirmation sheet and instant badge flip to Sage 'Booked ✓'.
3. **My Schedule View & Studio Highlights** — Displays all upcoming booked sessions and active waitlist spots with 1-click 'Cancel Booking' (automatically refunding +1 credit with toast feedback!), add-to-calendar summary pill, and a compact 'Studio Amenities' 3-photo strip showcasing the remaining 3 unique interior photographs ('./assets/strength-sanctuary.webp', './assets/botanical-lounge.webp', './assets/stretch-equipment.webp') so all 6 studio photographs shine uniquely across the app.
   Layout: Balanced upcoming reservations list + visual amenities band.
   Motion: Smooth booking removal & credit refund feedback.
4. **Digital Membership Pass View (Scannable SVG Check-In QR & Credit Pack)** — Commanding charcoal architectural Membership Pass card ('[BRAND] · [PASS_PLAN]', '[MEMBER_NAME]', member ID '#TH-8492', live Remaining Credits ring/counter e.g. '8 of 10 Credits', validity badge) paired with a crisp large deterministic 21x21 SVG Check-In QR Code for front-desk scanning, plus quick 'Top Up +5 Credits (Mock)' button to test replenishing packs live.
   Layout: Centered high-craft pass card + credit ledger below.
   Motion: Subtle sheen and live credit counter update.
5. **Member Account & Past Visit History View** — Displays [MEMBER_NAME]'s editorial SVG portrait profile, preferred studio ('[STUDIO_LOCATION]'), saved grip-sock/towel preferences toggle, 4 seeded Past Visits with favorite-instructor chips and 'Book Again' shortcut, plus 'Reset Demo' button.
   Layout: Clean structured profile & visit history list.
   Motion: Instant preference toggles saved to localStorage.

## Assets
- image: Download https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/reformer-studio.webp to public/assets/reformer-studio.webp (alt: Sunlit boutique Pilates reformer studio with pale oak machines on travertine floor). Used on Reformer Hall card.
- image: Download https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/mat-movement-loft.webp to public/assets/mat-movement-loft.webp (alt: Tranquil yoga and mobility loft with sage and terracotta cork mats and arched windows). Used on Mat Loft card.
- image: Download https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/infrared-recovery.webp to public/assets/infrared-recovery.webp (alt: Minimalist cedar wood infrared sauna and cold-plunge recovery suite). Used on Recovery Suite card.
- image: Download https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/strength-sanctuary.webp to public/assets/strength-sanctuary.webp (alt: Boutique strength studio with matte charcoal kettlebells and walnut dumbbells). Used in Amenities/Strength card.
- image: Download https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/botanical-lounge.webp to public/assets/botanical-lounge.webp (alt: Calm wellness club reception with fluted travertine counter and terracotta vessels). Used in Amenities/Lounge.
- image: Download https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/stretch-equipment.webp to public/assets/stretch-equipment.webp (alt: Boutique studio props with sage linen mat, cork blocks and brass bowl). Used in Amenities/Props.
- icon: Lucide React icons (lucide-react, ISC license) for calendar, clock, qr-code, credit pass, user, checkmarks and sparkles.
- font: Self-hosted via @fontsource/instrument-serif, @fontsource/inter and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not wrap the app inside a fake phone bezel or mock iOS status bar; build a real responsive full-bleed PWA.
- Do not render any 'Template by VibeFather' or third-party watermark text inside navigation, sidebars, or footers.
- Do not use plain letter initials circles for instructors or member profile; draw warm custom SVG editorial portrait busts instead.
- Do not repeat the same interior photo across multiple visible cards on one screen; use the 6 downloaded photos cleanly across distinct spaces.
- Do not hotlink images, use CDN fonts, or emit source maps; configure Vite with base: './' and sourcemap: false.

---
— Prompt by VibeFather · https://vibefather.ai/t/salon-fitness-membership-booking-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
