---
name: "Motion Graphics Explainer Landing Page"
colors:
  tomato: "#FF5A36"
  cobalt: "#2341FF"
  cream: "#FFF4E0"
  ink: "#14110F"
typography:
  display_page_headings_numerals_and_all_kinetic_type_in_the_film_weight_800_only_width_75_font_stretch_for_kinetic_type_big_numerals_and_the_poster_headline_width_100_for_the_wordmark_and_section_headings_letter_spacing_0_02em_line_height_0_92_h2_clamp_40px_6vw_88px_h3_clamp_32px_4vw_56px: { family: "Bricolage Grotesque Variable", weights: [800] }
  text_body_copy_18px_1_55_16px_on_phones_captions_and_buttons_at_weight_600_form_fields_at_500: { family: "Instrument Sans Variable", weights: [400, 500, 600] }
  mono_timecode_chapter_numbers_and_labels_kickers_small_print_13px_uppercase_with_0_06em_letter_spacing_tabular_figures_14px_for_the_timecode: { family: "DM Mono", weights: [400, 500] }
spacing: "8px base unit. Content container max-width 1200px on a 12-column grid with 24px gutters; side padding 48px on desktop, 16px on phones. Sections are separated by 144px on desktop and 80px on phones. Full-bleed color bands (numbers, sign-up, footer) run edge to edge with the container inside them. The film stage is always 16:9 with a 1600 x 900 unit coordinate system ('u' below)."
radius: "Geometric and consistent: buttons and inputs are full pills (999px); the player frame and feature panels 28px; page cards 20px; cards inside the film 16u; checkboxes 8u. Outlines are solid ink, 3px on the page and 6u on the stage. No shadows of any kind, including offset 'hard' shadows."
---

# Motion Graphics Explainer Landing Page — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Tomato** `#FF5A36` — Large fields and shapes: the Dot (the voice), the ground of film chapter 4, the featured pricing card, the sign-up block, primary buttons and the played part of the timeline. Text on tomato is always ink. Never used as text on cream.
- **Cobalt** `#2341FF` — Large fields and shapes: the ground of film chapter 2, the hero half-circle, the check-square, the numbers band, deadline cards, the second headline line, links and focus rings on cream. Text on cobalt is always cream. Never used as text on ink or on tomato.
- **Cream** `#FFF4E0` — Page ground, film ground in chapters 1, 3 and 5, cards, calendar columns, and all text on cobalt and on ink.
- **Ink** `#14110F` — All type on cream and on tomato, every outline (3px on the page, 6 units on the stage), waveform bars, errand cards, the player control bar and the footer.

## Typography
- **Display: page headings, numerals and all kinetic type in the film. Weight 800 only. Width 75% (font-stretch) for kinetic type, big numerals and the poster headline; width 100% for the wordmark and section headings. Letter-spacing -0.02em, line-height 0.92. H2 clamp(40px, 6vw, 88px), H3 clamp(32px, 4vw, 56px).** — Bricolage Grotesque Variable (OFL), weights 800. Self-host the font files.
- **Text: body copy 18px / 1.55 (16px on phones), captions and buttons at weight 600, form fields at 500.** — Instrument Sans Variable (OFL), weights 400/500/600. Self-host the font files.
- **Mono: timecode, chapter numbers and labels, kickers, small print. 13px uppercase with 0.06em letter-spacing, tabular figures; 14px for the timecode.** — DM Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: 8px base unit. Content container max-width 1200px on a 12-column grid with 24px gutters; side padding 48px on desktop, 16px on phones. Sections are separated by 144px on desktop and 80px on phones. Full-bleed color bands (numbers, sign-up, footer) run edge to edge with the container inside them. The film stage is always 16:9 with a 1600 x 900 unit coordinate system ('u' below).
- Radius: Geometric and consistent: buttons and inputs are full pills (999px); the player frame and feature panels 28px; page cards 20px; cards inside the film 16u; checkboxes 8u. Outlines are solid ink, 3px on the page and 6u on the stage. No shadows of any kind, including offset 'hard' shadows.

## Motion
- Tempo: the whole film sits on a 120 BPM grid (beat 0.5 s, bar 2 s, 30 bars). Every move starts on a multiple of 0.25 s, chapter changes and accent hits fall on bar lines, and every beat is followed by a hold of at least 0.5 s before the next idea starts.
- Easing vocabulary, used by role and nowhere else: entrances power4.out; exits power3.in; anything travelling or resizing from one place to another power4.inOut; pops back.out(1.7); landings back.out(3); mechanical sweeps and counters linear or power1. No elastic, no bounce, no random easing.
- Durations by role: micro feedback 0.2 to 0.3 s; type entrances 0.5 s; travel 0.7 to 0.8 s; field wipes 1.0 s. Staggers are 0.05 to 0.125 s.
- Nothing moves without a reason: each tween in the storyboard states what it means (a press, a collapse, a sort). No idle floating, breathing, parallax, wiggle or decorative rotation. The only ambient move in the film is the slow swirl of the ramble in chapter 1, because the swirl is the idea.
- Scenes change by transformation, never by a cut or a crossfade: the main shape of one scene grows into the ground of the next (circle wipes) or morphs into its main element (MorphSVG). Color changes are cuts or fills of 0.15 s or less, so no blended in-between colors linger on screen.
- Kinetic type enters by rising out of a clip-path rectangle one word or line at a time and leaves by sliding back into it. Type is never faded in at full size, never blurred, never letter-scrambled.
- Page motion outside the film is small: section headings rise from a clip once when they enter (0.6 s power4.out, 0.06 s stagger per line); buttons swap fill and text color in 150 ms and move down 2px when pressed; the FAQ panel height tweens 0.35 s power3.inOut. No scroll-scrubbed animation, no smooth-scroll library, no scroll-jacking.
- Phones: the film and the loops must hold 60 fps at 390 x 844 on a mid-range phone. Animate only transform, opacity, fill and stroke-dashoffset; no filters, blurs, blend modes or CSS masks; canvas device pixel ratio capped at 2; at most 150 SVG elements per scene; the film pauses itself when less than 30% of the player is visible and only feature loops that are on screen run.
- Reduced motion: with prefers-reduced-motion: reduce nothing animates on its own. The film becomes a five-frame storyboard (see the section of that name), feature panels show a still key frame, headings appear in place, the FAQ opens without a tween and the sound engine is never created. React to the media query changing while the page is open.

## Imagery
Everything is drawn in code: inline SVG for shapes and type, one canvas for the voice waveform. No photographs, illustrations, video, GIFs or bitmap files. Shape vocabulary: circle, half-circle, quarter-circle, pill, rounded square, rounded bar and check mark. Compose every film frame and every section like a screen-printed poster: two or three large flat shapes, type as large as the shapes, generous cream ground, shapes allowed to overlap and to bleed off the edges. Only the four solid colors: no fifth color, no tints, no transparency used to mix colors, no gradients, no textures, no 3D. Recurring cast: the Dot (a tomato circle, the voice), the Bars (ink rounded bars, the sound), the check-square (a cobalt rounded square with a cream check, a finished task) and the Cards (rounded rectangles with a short label). The [BRAND] mark is the Dot with an ink check mark inside it.

## Tone
Quick, confident and a little funny. Short sentences, plain verbs, no exclamation marks, no corporate filler. The film reads like a motion designer's storyboard: one idea per beat, said once.

---
Inspired by Post about a motion-graphics explainer film drawn entirely in code by an AI model from a short prompt by @MatthewBerman — https://agihunt.info/en/p/1a1c1b7a7367252d9ae2c698d71
— Prompt by VibeFather · https://vibefather.ai/t/motion-graphics-explainer-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
