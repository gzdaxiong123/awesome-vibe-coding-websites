---
name: "Interactive Mascot World Landing Page"
colors:
  grass: "#7BD389"
  sea: "#3DA5D9"
  sand: "#FFE5A8"
  coral: "#FF6F59"
  ink_navy: "#1B2559"
  cream: "#FFF6E3"
  iris_violet: "#6C4BD8"
  marigold: "#FFC233"
  night_set: "#2B2F77"
typography:
  display_hero_headline_panel_titles_plan_names_prices_building_sign_labels_on_the_canvas_always_with_soft_100_and_wonk_1_so_the_curves_stay_round_and_a_little_eccentric_headline_weight_800_panel_titles_700_prices_700_with_tabular_numbers: { family: "Fraunces Variable", weights: [600, 700, 800] }
  text_and_interface_pitch_body_copy_buttons_menu_labels_inputs_body_17_px_1_55_at_weight_500_buttons_and_labels_700_eyebrows_800_uppercase_at_12_px_with_0_08em_tracking_the_hero_pitch_is_20_px_at_weight_700: { family: "Nunito Variable", weights: [500, 700, 800] }
spacing: "8 px grid. index.html is a single fixed screen (100dvh, no page scroll): the canvas fills it and the DOM floats above. Floating header: 56 px tall cream pill, 16 px from the top and sides, max width 1180 px, centered. Panels: 32 px padding on desktop, 20 px on phones, 24 px between blocks, 12 px between list rows. classic.html: 1080 px content column, 24 px gutters, 96 px between sections on desktop and 64 px on phones. Minimum touch target 44 x 44 px."
radius: "Rounded everywhere. Panels 28 px, cards and plan tiles 20 px, inputs 14 px, buttons and chips fully round (999 px). Buttons have a 2 px Ink outline and a hard 0 4 px 0 Ink shadow that collapses to 0 1 px on press, like a pressed toy button. In the canvas, building corners are rounded by 8 world units and every outline uses round joins and caps."
---

# Interactive Mascot World Landing Page — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Grass** `#7BD389` — The island's grass, hard-coded exactly. Fills most of the land in the hero. Deeper shade #4FB36B for tree crowns, grass tufts and the shaded rim of the plateau.
- **Sea** `#3DA5D9` — The whole page background and the water around the island, hard-coded exactly. Deeper shade #2C8BC4 for wave strokes and the ferry's wake shadow; foam and shimmer strokes are #FFFFFF at 70% alpha.
- **Sand** `#FFE5A8` — Beach ring, the west spit, the paths and the plaza, hard-coded exactly. Pebble dots and plank shading use #F2CE86.
- **Coral** `#FF6F59` — Every roof, the lighthouse bands, the stall awning stripes, the beach umbrella, the mascot's cheeks, the target marker and the primary button background (with Ink text on it), hard-coded exactly.
- **Ink navy** `#1B2559` — All text, all outlines in the world (2.5 world units, round joins, 90% alpha), icons, scrim behind panels at 40% alpha. Hero text uses Ink by day.
- **Cream** `#FFF6E3` — Panel and header surfaces, building walls, the mascot's face patch, smoke puffs, hero text at night. Slightly darker cream #F6E8C9 for dividers and input borders.
- **Iris violet** `#6C4BD8` — The mascot's body and nothing else in the world, so it is always the easiest thing to find. Lighter violet #8E73F0 for its highlight and tuft tips. In the DOM it is used for links and focused plan cards.
- **Marigold** `#FFC233` — The mascot's scarf and feet, doors, the workshop cog, window light, doorstep glow on hover, the 3 px focus ring on every focusable element, and the 'Most picked' tag.
- **Night set** `#2B2F77` — At full night the sea becomes indigo #2B2F77, grass #3E8C78, sand #BFAE8C, roofs #C4506B, cream walls #B9B6D6, and windows glow #FFD76A. These are only reached by cross-fading from the exact day colors; at full day nothing tints the four storybook colors.

## Typography
- **Display: hero headline, panel titles, plan names, prices, building sign labels on the canvas. Always with SOFT 100 and WONK 1 so the curves stay round and a little eccentric. Headline weight 800, panel titles 700, prices 700 with tabular numbers.** — Fraunces Variable (OFL), weights 600/700/800. Self-host the font files.
- **Text and interface: pitch, body copy, buttons, menu, labels, inputs. Body 17 px / 1.55 at weight 500, buttons and labels 700, eyebrows 800 uppercase at 12 px with 0.08em tracking. The hero pitch is 20 px at weight 700.** — Nunito Variable (OFL), weights 500/700/800. Self-host the font files.

## Spacing & shape
- Spacing: 8 px grid. index.html is a single fixed screen (100dvh, no page scroll): the canvas fills it and the DOM floats above. Floating header: 56 px tall cream pill, 16 px from the top and sides, max width 1180 px, centered. Panels: 32 px padding on desktop, 20 px on phones, 24 px between blocks, 12 px between list rows. classic.html: 1080 px content column, 24 px gutters, 96 px between sections on desktop and 64 px on phones. Minimum touch target 44 x 44 px.
- Radius: Rounded everywhere. Panels 28 px, cards and plan tiles 20 px, inputs 14 px, buttons and chips fully round (999 px). Buttons have a 2 px Ink outline and a hard 0 4 px 0 Ink shadow that collapses to 0 1 px on press, like a pressed toy button. In the canvas, building corners are rounded by 8 world units and every outline uses round joins and caps.

## Motion
- Three easings are used everywhere and named in code: OUT = cubic-bezier(0.22, 1, 0.36, 1) for things arriving, BACK = cubic-bezier(0.34, 1.56, 0.64, 1) for small pops, SINE = ease-in-out sine for anything that loops. Nothing moves linearly except the ferry at cruising speed and the gulls along their loops.
- Every motion tells the visitor something: steps show where the mascot is going, squash shows weight, the marker shows the destination, a glowing doorstep shows what is clickable, and ambient loops show the world is alive. Do not add spinning, floating or pulsing to anything not listed in this prompt.
- Mascot walk: 160 world units per second. One stride lasts 0.40 s and has two footfalls 0.20 s apart. Starting: a 90 ms anticipation squash (scale 1.10 wide, 0.90 tall), then speed eases in over 0.18 s. Each step: the body rises 5 units along |sin| and stretches to 0.96 wide by 1.05 tall at the top, then squashes to 1.07 wide by 0.93 tall on the footfall; scale always pivots at the feet and keeps volume. The body leans 4 degrees into the direction of travel, the lifted foot rises 7 units and reaches 9 units forward, arms swing 26 degrees each way opposite the feet. Stopping: speed eases out over the last 36 units, then a settle of 1.10/0.90 to 0.97/1.04 to 1/1 over 320 ms.
- Follow-through: the scarf tails and the three head tufts hang from damped springs (stiffness 90, damping 9). They trail behind while walking, flap at about 4 Hz, and swing past center and back when the mascot stops. Turning left or right slides the face patch across the body over 120 ms with OUT instead of flipping instantly.
- Footstep dust: on every footfall, two small puffs appear at the foot. Each is a circle that grows from radius 3 to 7 units, drifts 12 units backward and 6 up, and fades from 80% to 0 over 420 ms with OUT. Puffs are Sand colored on grass and #F2CE86 on sand. Never more than 24 alive.
- Blink: eyes close in 70 ms, stay shut 50 ms, open in 100 ms. A blink happens every 2.6 to 5.4 s at random; one in five is a double blink with 140 ms between. Blinking never stops, including while walking and behind an open panel.
- Idle: breathing loops every 2.8 s with SINE (1.03 tall, 0.985 wide at the top of the breath). After 4 s without input, one fidget plays every 4 to 7 s, chosen at random and never the same twice in a row: look around (eyes slide 0.04u left, hold 500 ms, right, hold, back; 1.6 s), small hop (crouch 90 ms, jump 14 units, land with the settle; 450 ms), wave (the arm nearer the viewer lifts to 110 degrees and waves three times; 1.2 s). After 30 s idle it dozes: eyes become two short downward arcs, breathing slows to 4 s, and a small Ink 'z' floats up 24 units and fades every 1.8 s. Any input wakes it with a 200 ms BACK pop.
- On load, after the first frame: at 0.8 s the mascot plays the wave once, at 1.2 s the hint chip rises 12 px and fades in over 300 ms with OUT. The hero copy and header never fade in; they are present in the first frame.
- Target marker: a Coral ring (radius 14 units, 3 unit stroke) with a small dot in the center appears where the mascot is heading. It pops from 0.4 to 1 scale in 220 ms with BACK, then breathes between 1 and 1.08 every 900 ms with SINE, and fades out in 180 ms on arrival.
- Buildings: hovering a building or focusing its menu item lifts it 4 units with OUT in 160 ms, lights a Marigold ellipse ring on its doorstep and bounces its sign 6 units with BACK in 300 ms. Entering a door: the mascot hops once (250 ms), then shrinks to 0.6 and rises 14 units into the doorway while fading out over 260 ms. Leaving: it pops out on the doorstep from 0.6 to 1 with BACK in 300 ms.
- Panels: the scrim fades in over 200 ms. On desktop the panel rises 16 px and scales from 0.96 to 1 over 280 ms with OUT; on phones it is a bottom sheet that slides up from below over 320 ms with OUT. Rows inside rise 12 px and fade in over 240 ms, staggered 40 ms, at most 8 rows staggered. Closing takes 180 ms with ease-in.
- Ambient life runs on independent timers (details in the Ambient life section): shore foam every 3.6 s, sea shimmer on 5 to 8 s loops, ferry about every 2 minutes, gulls on 26, 34 and 41 s loops, laundry swaying every 1.8 s with gusts every 9 to 14 s, chimney puffs every 0.9 s, tree crowns swaying every 3 to 4 s, and a day-night cycle of 160 s.
- Reduced motion (prefers-reduced-motion: reduce): ambient life is drawn once in a pleasant fixed pose and not animated (ferry moored at the jetty, three smoke puffs, gulls in place, laundry hanging), the day-night cycle stays at day unless the visitor presses the sun and moon button (then it switches with a 200 ms fade), there is no dust, squash, lean or camera easing, and the mascot moves along its path in short steps of 40 units every 120 ms with its feet alternating. Panels and the hint chip only fade (120 ms). Blinking stays.

## Imagery
No image files anywhere. The world is a flat storybook illustration made of rounded shapes with soft Ink outlines, drawn with Canvas 2D: ground seen from above at a slight tilt, buildings and trees drawn front-on standing on it, objects sorted by their base y so the mascot can pass in front of and behind things. Fills are flat, with at most one lighter highlight shape and one darker shade shape per object; no gradients except light glows at night, no textures, no pixel art, no drop shadows other than a soft Ink ellipse at 16% alpha under each standing object. The DOM borrows the same language: cream surfaces, thick Ink outlines, hard toy-like button shadows, a scalloped Coral awning across the top of each panel. Icons are Lucide line icons at 2 px stroke in Ink.

## Tone
Warm, brief and a little dry. Sounds like a small team that ships: concrete numbers, short sentences, light island wordplay in headings only, never baby talk and never hype.

---
Inspired by Click-to-walk mascot world drawn entirely in code, rebuilt as a product landing page by @Chetaslua — https://promtime.net/c/en/post/claude-fable-5-2-draws-its-sprites-in-raw-javascript
— Prompt by VibeFather · https://vibefather.ai/t/interactive-mascot-world-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
