# Thesis Defense Academic Slide Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide interactive graduate thesis defense and research seminar deck by [CANDIDATE] at [INSTITUTION] ([DEPARTMENT]) presenting '[THESIS_TITLE]' with headline empirical result '[KEY_FINDING]'. Covers scholarly cover with thermal-grid visual figure, research gap & hypotheses, literature comparison matrix, methodology pipeline diagram, interactive experiment results chart (toggling Control vs Treatment cohorts with 95% confidence intervals), ablation analysis, limitations & validity threats, future work, bibliography citations and collapsible backup Q&A appendix slides. Supports Arrow/Space/swipe navigation, G overview grid, N speaker notes + live defense timer, F fullscreen and landscape print PDF.

- Audience: PhD candidates, master's students, postdoctoral researchers and faculty preparing thesis defenses, lab seminars and conference talks.
- Goal: Deliver a calm, authoritative, zero-clutter academic web slide deck that renders crisp empirical charts live and prints cleanly to archival PDF.
- Tone: Scholarly, authoritative, evidence-first, warm archival clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/newsreader (500, 600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all 12 slides, speaker notes, empirical experiment cohort datasets (means, SDs, 95% CIs, p-values), ablation rows, citations and backup Q&A appendix answers in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 12 slides cleanly as landscape 16:9 archival pages with zero interactive chrome.

## Variables
- [CANDIDATE] — Presenter name (default: "Elena Lindqvist"). Fictional graduate researcher name
- [INSTITUTION] — Fictional university (default: "Alderbrook School of Urban Systems"). Invented university or research institute
- [THESIS_TITLE] — Thesis title (default: "Adaptive Tree-Canopy & Albedo Co-Optimization for Urban Heat Mitigation"). Full scholarly dissertation title
- [DEPARTMENT] — Academic department (default: "Doctoral Program in Computational Urbanism"). Department or faculty name
- [KEY_FINDING] — Headline quantitative finding (default: "−3.4°C Peak Surface Cooling · p < 0.001"). Primary empirical takeaway with statistical metric
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/thesis-defense-academic-slide-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Archival Paper `#FAF9F5` — Primary slide stage surface
- Studio Linen Matte `#F1EFE8` — Outer presentation desk matte, subtle table headers and diagram cards
- Oxford Navy `#162447` — Primary academic headings, structural rules, control series and primary actions
- Scholarly Burgundy `#9B2226` — Hypothesis callouts, treatment highlight series, figure numbering and key findings
- Field Teal `#1D6F63` — Hybrid treatment bar series and statistical significance indicators
- Ink Slate `#2A3342` — High-contrast body copy and table text
- Archival Rule `#DCD8CC` — Crisp 1px gridlines, chart axes and folio dividers

### Typography
- Slide titles, theorem statements and pull-quotes: Newsreader (OFL), weights 500/600/700
- Body paragraphs, tables and committee labels: Inter (OFL), weights 400/500/600
- Citations [1], p-values, equations, slide folio and defense timer: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: True 16:9 centered presentation stage framed cleanly inside the 1440x900 desktop viewport with a slim top scholarly folio bar and compact bottom presenter HUD (slide counter, progress rule, G Grid, N Notes/Timer, Q&A Appendix, F Fullscreen, Print PDF). On 390x844 mobile, stacks cleanly with comfortable touch controls and zero clipped text.
- Radius: Refined editorial sharpness: 8px on the 16:9 stage card and data figure panels, 4px on dataset toggle chips and citation tags.
- Motion: Crisp horizontal cross-dissolve between slides (200ms ease-out; instant under prefers-reduced-motion).
- Motion: Smooth SVG bar & confidence-interval interpolation when toggling Control, Canopy-Only, Albedo-Only and Hybrid cohorts on Slide 6.
- Imagery: All figures rendered as publication-grade inline SVGs: Slide 1 computational urban heat-island grid visualization (color-coded parcel thermal contours & sensor overlay), Slide 5 4-stage computational methodology flowchart, Slide 6 interactive empirical bar/whisker CI chart, and Slide 7 ablation sensitivity waterfall.

## Pages & Sections
### [THESIS_TITLE] — [CANDIDATE] (`index.html`)
1. **Slide 01 — Scholarly Title Plate & Computational Thermal-Grid Specimen** — Two-column 16:9 academic opening frame. Left column (60%): burgundy monospace eyebrow 'DOCTORAL THESIS DEFENSE · [DEPARTMENT]', authoritative Newsreader serif title '[THESIS_TITLE]', crisp Oxford navy horizontal rule, presenter & committee block ('Candidate: [CANDIDATE]', '[INSTITUTION]', 'Committee: Prof. H. Lindholm (Chair), Prof. M. Okafor, Prof. S. Takahashi'), and a burgundy-bordered headline metric callout pill '[KEY_FINDING]'. Right column (40%): bespoke publication-grade inline SVG figure ('Fig. 1.0 — Simulated Parcel Thermal Delta Grid, n = 4,820 blocks') showing an architectural street-block heatmap with isothermal contour rings, canopy nodes and a calibrated −4.0°C to +1.0°C scale legend so the first screen has strong scholarly visual weight.
   Layout: Asymmetric 7:5 scholarly cover frame filling the 16:9 stage with generous archival paper margins.
   Motion: Subtle SVG contour reveal on load (visible immediately at opacity 1).
2. **Slides 02–05 — Research Gap, Hypotheses, Literature Matrix & Methodology Pipeline** — Slide 02 (Motivation & Research Gap): urban heat disparity metrics paired with 3 sharp gap statements and formal H1/H2 hypotheses framed in burgundy left-border callout boxes. Slide 03 (Literature Comparison Matrix): structured scholarly table comparing 5 prior urban modeling frameworks across Spatial Resolution, Albedo Coupling, Canopy Transpiration, Runtime Cost and Open Validation, highlighting '[CANDIDATE] (This Work)' in Oxford navy tint. Slide 04 (Study Sites & Sensor Corpus): 3 climatic district profiles with crisp vector elevation & sensor density cards (4,820 parcels, 18 months thermal telemetry). Slide 05 (Methodology Pipeline): clean 4-stage SVG architectural workflow (Satellite Thermal Ingestion -> Coupled Microclimate Solver -> Multi-Objective Pareto Optimizer -> Out-of-Sample Street Validation) with mathematical objective notation.
   Layout: Consistent 16:9 slide template with running top folio ('[CANDIDATE] · [INSTITUTION]') and numbered figure captions.
   Motion: Clean slide transition on ArrowRight/ArrowLeft, Space, swipe or bottom HUD arrows.
3. **Slides 06–08 — Interactive Empirical Results Chart, Ablation Study & Spatial Equity** — Slide 06 (Interactive Experimental Results): interactive cohort toggle buttons ('All Cohorts', 'Control Baseline', 'Canopy Only', 'High-Albedo Only', 'Co-Optimized Hybrid') plus metric view switcher ('Peak Surface ΔT °C' vs 'Pedestrian Comfort Index'). Renders a crisp SVG grouped chart with visible 95% confidence interval error whiskers, exact mean labels, p-value annotations (p < 0.001) and live statistical summary readout updating as users toggle cohorts. Slide 07 (Ablation & Sensitivity Analysis): horizontal SVG contribution breakdown isolating canopy geometry (48%), roof albedo (31%), street-canyon ventilation (14%) and soil moisture coupling (7%). Slide 08 (Distributional Equity & Policy Cost): Pareto frontier SVG scatter plotting Cooling per $1M Budget across intervention tiers.
   Layout: Full-width publication chart stage with crisp interactive filter pills and statistical footnotes.
   Motion: Smooth SVG bar/whisker height transitions on cohort switch.
4. **Slides 09–12 — Limitations, Future Directions, Bibliography & Interactive Q&A Appendix** — Slide 09 (Threats to Validity & Limitations): candid 3-column academic matrix (Internal Validity, External Generalizability, Sensor Calibration Bounds) with mitigation protocols. Slide 10 (Future Research Agenda): 3 numbered post-doctoral extensions with concrete validation milestones. Slide 11 (Selected Bibliography): 8 cleanly formatted numbered academic citations ([1]–[8]) in JetBrains Mono + Inter with DOI tags and clickable copy-citation button. Slide 12 (Defense Summary & Backup Q&A Appendix): concise 3-point takeaway synthesis plus 4 clickable expandable 'Committee Backup Q&A Cards' (e.g., 'A1: Sensitivity to extreme humidity waves', 'A2: Solver convergence proof & runtime scaling', 'A3: Municipal tree-maintenance lifecycle cost', 'A4: Sensor drift audit') that open rich mini-figures and concise verbal answers on click.
   Layout: Clean structured academic closing slides + interactive backup Q&A drawer accessible both on Slide 12 and via the bottom HUD.
   Motion: Accordion expand for backup Q&A cards.
5. **Presenter Ergonomics HUD — G Overview Grid, N Speaker Notes + Defense Timer & Print Mode** — Slim unobtrusive bottom control strip below the 16:9 stage showing Prev/Next arrows, live slide index ('01 / 12') + segmented progress bar, 'G · Overview' modal displaying all 12 slide miniature previews for instant jump, 'N · Notes & Timer' collapsible bottom/side drawer showing tailored speaker talking points for the active slide alongside a working Start/Pause/Reset 20:00 defense countdown timer, 'F · Fullscreen' button, and 'Print / PDF' trigger calling window.print().
   Layout: Compact 48px scholarly HUD bar with high-contrast Oxford navy controls; zero overflow on 390px mobile.
   Motion: Slide-up notes drawer and fade-in overview modal.

## Assets
- icon: Lucide React icons (lucide-react, ISC license) for navigation chevrons, grid overview, speaker notes, timer, fullscreen and print.
- font: Self-hosted via @fontsource/newsreader, @fontsource/inter and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not render any 'Template by VibeFather' or third-party watermark text inside slide headers, footers, or the presenter HUD.
- Do not use real university names, seals, or real faculty names; use only the fictional variables and invented committee members.
- Do not leave Slide 01 as bare text on paper; ensure the right-hand SVG thermal-grid specimen figure renders crisply above the fold.
- Do not allow any slide content to clip or overflow vertically inside the 16:9 stage at 1440x900, and ensure clean vertical stacking with zero horizontal overflow at 390x844.
- Do not load CDN fonts or emit source maps; configure Vite with base: './' and sourcemap: false.

---
— Prompt by VibeFather · https://vibefather.ai/t/thesis-defense-academic-slide-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
