# Student Grad School Academic CV

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Dual-mode academic CV and concise 1-page industry internship resume for [FULL_NAME], a fictional [DEGREE_TRACK] applicant focused on [RESEARCH_FOCUS]. Centralizes every academic field — education, GPA & honors, peer-reviewed publications with BibTeX strings, research lab positions, systems/ML projects, teaching assistantships, fellowships, and technical skills — inside a single `src/content.ts` file for 2-minute editing. Features a prominent live segmented toggle right in the header: **Full Academic CV** (surfaces all publications with Venue badges, Abstract accordions, and one-click Copy-BibTeX buttons, Lab Research Experience, Teaching & Mentorship, Fellowships & Grants, Selected Graduate Coursework, and Academic References) vs **1-Page Industry Resume** (distills automatically into a crisp recruiter-ready 1-page engineering layout prioritizing Production Engineering Internships, Top 3 Impact Projects, Condensed Selected Papers, and Core Systems Stack). A prominent 'Print / Save PDF' button activates a clean `@media print` A4/Letter stylesheet that prints whichever mode is currently active with exact pagination and zero UI chrome.

- Audience: MS/PhD Computer Science applicants, undergraduate researchers, AI/ML research interns, and university faculty candidates.
- Goal: Maintain one single source of truth that impresses both PhD admissions committees and Silicon Valley engineering recruiters without maintaining two separate LaTeX/Word files.
- Tone: Scholarly, crisp, deeply technical — classic academic monograph meets modern software craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/newsreader (400, 500, 600), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all candidate profile data, 4 fictional peer-reviewed papers with BibTeX, 3 research labs, 4 filterable engineering projects, teaching, fellowships, coursework, and technical stack inside src/content.ts.
  - Include a clean @media print stylesheet that prints the active mode (Full Academic CV or 1-Page Industry Resume) neatly on A4/US Letter with chrome hidden.

## Variables
- [FULL_NAME] — Applicant full name (default: "Maya Subramanian"). Fictional CS graduate applicant name
- [DEGREE_TRACK] — Program & university (default: "B.S. / M.S. Computer Science · Alder State University"). Fictional university degree track
- [RESEARCH_FOCUS] — Research interests (default: "Efficient LLM Inference, Compilers & Distributed Systems"). Primary graduate research interests
- [GPA_SUMMARY] — GPA & honors (default: "3.96 / 4.00 · Summa Cum Laude · Dean's Fellow"). GPA and academic distinction string
- [EMAIL] — Academic email (default: "maya.subramanian@aldercs.example"). Fictional university email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/student-grad-school-academic-cv in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Archival White `#FCFBF8` — Primary warm scholarly page canvas
- Oxford Ink `#161B22` — Primary display typography & high-contrast print text
- Scholarly Cobalt `#1D4E89` — Primary Print/PDF button, active mode toggle & paper links
- Academic Burgundy `#7D2E3B` — First-author / Best Paper / Fellowship highlight badges
- Parchment Tint `#F2F0E9` — BibTeX code drawer, coursework pills & project metric chips
- Fine Rule `#E2DFD7` — Crisp 1px monograph dividers

### Typography
- Scholarly serif candidate name, paper titles & section headers: Newsreader (OFL), weights 400/500/600
- Structured bullets, project descriptions & crisp UI controls: Inter (OFL), weights 400/500/600/700
- GPA, BibTeX entries, course codes (CS-642) & benchmark latency: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Crisp 980px centered scholarly document sheet on desktop with clear visual hierarchy and zero horizontal overflow on 390px mobile.
- Radius: Clean 6px editorial cards and crisp pill mode switcher.
- Motion: Instant smooth layout switch between Full Academic CV and Concise 1-Page Industry Resume, plus tactile Copy-BibTeX confirmation; honors prefers-reduced-motion.
- Imagery: Pure typographic academic elegance with crisp monospace BibTeX drawers and subtle inline SVG academic citation/project architecture indicators — zero stock photos.

## Pages & Sections
### [FULL_NAME] — Academic CV & Resume (`index.html`)
1. **Dual-Mode Sticky Header & Print PDF Bar (Hidden in Print)** — Left: [FULL_NAME] serif badge + current mode pill. Center: high-visibility segmented toggle switching live between **Full Academic CV** and **1-Page Industry Resume** (immediately transforming visible sections and density). Right: 'Print / Save PDF' Scholarly Cobalt button calling window.print() with tooltip noting 'Prints active mode cleanly to A4/Letter'.
   Layout: Sticky 62px bar aligned to 980px container; stacks cleanly on mobile and hides completely in @media print.
   Motion: Crisp segmented pill slide.
2. **Academic Masthead, Education & GPA Honors Banner** — Refined monograph header: [FULL_NAME] in Newsreader, [DEGREE_TRACK], [RESEARCH_FOCUS], [GPA_SUMMARY], tap-to-copy [EMAIL], and clean profile link chips (Scholar, GitHub, ORCID — safe anchor/copy actions). Followed by structured Education block listing B.S./M.S. degrees, thesis title, advisor name, and Honors badges.
   Layout: 980px crisp hairline-framed header.
   Motion: Copy-email confirmation feedback.
3. **Peer-Reviewed Publications with Copy-BibTeX & Abstract Drawers** — Displays 4 original fictional systems/ML papers (full list in Academic CV mode; top 2 selected highlights in Industry Resume mode) with filter pills (All, First Author, Systems, ML Efficiency). Each paper highlights [FULL_NAME] in bold among co-authors, venue badge (e.g. 'SysML Symposium · Oral', 'MLComp Workshop · Spotlight'), expandable 'Abstract' & 'View BibTeX' drawer, and one-click 'Copy BibTeX' button with live 'Copied!' state.
   Layout: 980px numbered publication index (`[P1]`–`[P4]`) with clean mono venue tags.
   Motion: Smooth BibTeX drawer expansion.
4. **Research Lab Experience & Filterable Engineering Projects** — Structured Research Lab & Systems Internship timeline (Systems Optimization Lab, Cloud Runtime Research Intern, Distributed Compilers Group) with quantified speedups & open-source artifacts. Followed by 4 interactive Engineering Project Cards (filterable by Rust/C++, PyTorch/CUDA, Compilers) with expandable technical architecture summaries, benchmark speedup chips, and clean modal preview.
   Layout: 1-column timeline above 2-column project card grid (collapses to clean single-column bullets in 1-Page Industry Resume & print mode).
   Motion: Crisp category filter transition.
5. **Teaching, Fellowships, Selected Coursework & Technical Stack** — Full Academic CV mode surfaces Graduate Teaching Assistantships (3 courses with student evaluation ratings), Fellowships & Research Grants (3 awards), Selected Graduate Coursework grid (with course codes & grades), and Technical Stack (Languages, ML/Systems Frameworks, Profiling Tools). 1-Page Industry Resume mode condenses cleanly to Technical Stack + Top Honors so the entire exported PDF fits comfortably on one crisp page. Minimal footer with [FULL_NAME] & [EMAIL].
   Layout: Clean 2-column closing blocks linearizing seamlessly in print.
   Motion: None.

## Assets
- icon: lucide-react (ISC) for graduation-cap, book-open, copy, check, printer, code-2, award, and file-text icons.
- font: Self-hosted via @fontsource/newsreader, @fontsource/inter, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not copy real university names, real academic papers, real professors, or real students.
- Do not break pagination or leave interactive buttons visible in @media print.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere in the CV or PDF.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.
- Do not load external CDN fonts or external image URLs; no source maps in dist/.
- Do not display copyright years or specific calendar years on footers or badges (use term labels like 'Fall Term · Graduate' or paper indices `[P1]`–`[P4]`).

---
— Prompt by VibeFather · https://vibefather.ai/t/student-grad-school-academic-cv · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
