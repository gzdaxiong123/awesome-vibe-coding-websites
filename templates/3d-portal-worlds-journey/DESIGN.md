---
name: "3D Portal Worlds Journey"
colors:
  panel: "#0B0F14"
  panel_text: "#F4EFE6"
  panel_muted: "#A9B0B8"
  panel_hairline: "rgba(255,255,255,0.16)"
  ink_light: "#F6F1E6"
  ink_dark: "#12301F"
  w1_fog: "#F6F2E3"
  w1_sky_mint: "#BFE6DC"
  w1_leaf: "#1F8A4C"
  w1_deep_leaf: "#0F4D2E"
  w1_lemon: "#FFC914"
  w1_orange: "#FF8A1F"
  w1_terracotta: "#C8643C"
  w1_sunlight: "#FFE2A0"
  w1_ink: "#12301F"
  w1_accent: "#E8590C"
  w2_night_indigo: "#0B1340"
  w2_electric_indigo: "#3B4BD8"
  w2_fog: "#1A2470"
  w2_wet_deck: "#101736"
  w2_window_amber: "#FFB347"
  w2_deep_amber: "#FF7A1A"
  w2_foliage: "#1E6B5A"
  w2_rain: "#AFC4FF"
  w2_ink: "#F3EEDF"
  w3_turquoise: "#0FA3C7"
  w3_aqua_haze: "#BFF3EC"
  w3_reef_rock: "#2B6E86"
  w3_coral_pink: "#FF5E8A"
  w3_coral_orange: "#FF8F5C"
  w3_magenta: "#D83A8F"
  w3_sea_teal: "#12C7B2"
  w3_jelly: "#FFD1E8"
  w3_sunlight: "#FFF4E0"
  w3_ink: "#06303F"
  w4_zenith_violet: "#2B1672"
  w4_rose: "#B0387F"
  w4_tangerine: "#FF7A2F"
  w4_sun_glow: "#FFD08A"
  w4_planet_lit: "#E9C9F2"
  w4_planet_shadow: "#5B3FA8"
  w4_fog: "#C24C7A"
  w4_silhouette: "#1C0E3F"
  w4_ink: "#FFF4E6"
  w5_vault: "#2A0508"
  w5_oxblood: "#5C0F14"
  w5_fog: "#3A070B"
  w5_shelf_wood: "#3B0A0D"
  w5_spine_red: "#A3271F"
  w5_gilt: "#C8922E"
  w5_paper: "#FFF1CF"
  w5_candle_gold: "#FFC24B"
  w5_floor: "#1A0305"
  w6_overcast: "#DDE6F0"
  w6_fog: "#8F98A6"
  w6_concrete_light: "#B9BEC6"
  w6_concrete_mid: "#7C838E"
  w6_concrete_dark: "#2E333B"
  w6_cyan: "#00E5FF"
  w6_magenta: "#FF2BD6"
  w6_channel: "#1B1F26"
  w7_night: "#05070F"
  w7_horizon: "#0E1B2E"
  w7_fog: "#070B18"
  w7_aurora_green: "#3DFFA2"
  w7_aurora_teal: "#19D3C5"
  w7_ice_violet: "#B39DFF"
  w7_deep_violet: "#6B4BD8"
  w7_snow: "#DCE8F5"
  w7_whale_glass: "#CFE6FF"
  w8_deep_teal: "#052B33"
  w8_fog: "#0B4A52"
  w8_ground: "#06343B"
  w8_moss: "#0E6B66"
  w8_brass: "#D9A441"
  w8_brass_light: "#FFD98A"
  w8_brass_dark: "#7A5417"
  w8_copper: "#C4683A"
  w8_verdigris: "#3FC1A5"
  w8_bulb: "#FFE6A8"
typography:
  display_wordmark_intro_line_world_names_drawer_headings_fraunces_variable_with_font_variation_settings_opsz_144_soft_100_wonk_0_world_names_at_weight_300_upright_intro_line_at_weight_300_italic_wordmark_at_weight_500: { family: "Fraunces Variable", weights: [300, 500] }
  text_captions_buttons_drawer_body_16px_24px_body_14px_20px_controls_weight_400_500_for_buttons_and_names_in_the_index: { family: "Manrope Variable", weights: [400, 500] }
  mono_world_numbers_countdown_eyebrows_prices_12px_letter_spacing_0_08em_uppercase_for_eyebrows: { family: "DM Mono", weights: [400] }
spacing: "8px base unit. Desktop overlay margin 40px on all sides; phone margin 20px (12px for the bottom bar). Card slot max-width 620px. Controls are 44px circles with 12px gaps. Drawer width 440px with 32px padding; drawer sections are separated by 40px and a 1px hairline. The page never scrolls: html and body are 100dvh with overflow hidden; only the drawer and the bottom sheet scroll inside themselves."
radius: "Controls and the phone bottom bar are fully round (999px). Panels: 20px on the drawer's inner corners and the top corners of the bottom sheet. The gate is a capsule: a rectangle 2.6 units wide and 4.4 units tall whose top and bottom are half circles of radius 1.3. No other rounded shapes in the interface."
---

# 3D Portal Worlds Journey — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Panel** `#0B0F14` — Background of the Studio drawer, the phone bottom bar and the world sheet, at 78% opacity over a 20px backdrop blur. Never used as a page background.
- **Panel Text** `#F4EFE6` — All text inside panels.
- **Panel Muted** `#A9B0B8` — Secondary text inside panels: prices, captions, addresses.
- **Panel Hairline** `rgba(255,255,255,0.16)` — 1px borders and dividers inside panels.
- **Ink Light** `#F6F1E6` — Overlay text color on dark worlds (worlds 2, 4, 5, 6, 7, 8). Each world sets --ink to its own near-white listed below; this is the fallback.
- **Ink Dark** `#12301F` — Overlay text color on the two bright worlds (1 and 3 use their own dark inks listed below).
- **W1 Fog** `#F6F2E3` — Citrus Glasshouse: fog, canvas clear color, page background before the first frame, scrim color (--shade).
- **W1 Sky Mint** `#BFE6DC` — Citrus Glasshouse: top of the sky gradient, glass tint.
- **W1 Leaf** `#1F8A4C` — Citrus Glasshouse: lit side of the tree canopies.
- **W1 Deep Leaf** `#0F4D2E` — Citrus Glasshouse: shaded side of canopies, iron ribs in silhouette.
- **W1 Lemon** `#FFC914` — Citrus Glasshouse: 60% of the fruit, light-shaft tint.
- **W1 Orange** `#FF8A1F` — Citrus Glasshouse: 40% of the fruit.
- **W1 Terracotta** `#C8643C` — Citrus Glasshouse: pots and the tiled aisle border.
- **W1 Sunlight** `#FFE2A0` — Citrus Glasshouse: color of the directional light.
- **W1 Ink** `#12301F` — Citrus Glasshouse: --ink for overlay text.
- **W1 Accent** `#E8590C` — Citrus Glasshouse: --accent for the progress tick, gate rim and focus ring.
- **W2 Night Indigo** `#0B1340` — Blue Hour Rooftop: top of the sky.
- **W2 Electric Indigo** `#3B4BD8` — Blue Hour Rooftop: horizon band of the sky, rim light on wet surfaces.
- **W2 Fog** `#1A2470` — Blue Hour Rooftop: fog.
- **W2 Wet Deck** `#101736` — Blue Hour Rooftop: deck, planters, city towers.
- **W2 Window Amber** `#FFB347` — Blue Hour Rooftop: lit windows, string lights; --accent.
- **W2 Deep Amber** `#FF7A1A` — Blue Hour Rooftop: the nearest lamps and their reflections.
- **W2 Foliage** `#1E6B5A` — Blue Hour Rooftop: grasses and small trees.
- **W2 Rain** `#AFC4FF` — Blue Hour Rooftop: rain streaks and ripple rings.
- **W2 Ink** `#F3EEDF` — Blue Hour Rooftop: --ink. Scrim (--shade) is #070B26.
- **W3 Turquoise** `#0FA3C7` — Sky Reef: top of the sky.
- **W3 Aqua Haze** `#BFF3EC` — Sky Reef: horizon, fog and cloud shadow.
- **W3 Reef Rock** `#2B6E86` — Sky Reef: floating rock.
- **W3 Coral Pink** `#FF5E8A` — Sky Reef: branch coral and jellyfish glow.
- **W3 Coral Orange** `#FF8F5C` — Sky Reef: brain coral and tube clusters.
- **W3 Magenta** `#D83A8F` — Sky Reef: fan coral; --accent.
- **W3 Sea Teal** `#12C7B2` — Sky Reef: sea grass ribbons.
- **W3 Jelly** `#FFD1E8` — Sky Reef: jellyfish bells.
- **W3 Sunlight** `#FFF4E0` — Sky Reef: color of the directional light.
- **W3 Ink** `#06303F` — Sky Reef: --ink (dark, because this world is bright). Scrim (--shade) is #D9F7F2.
- **W4 Zenith Violet** `#2B1672` — Salt Mirror: top of the sky.
- **W4 Rose** `#B0387F` — Salt Mirror: middle band of the sky.
- **W4 Tangerine** `#FF7A2F` — Salt Mirror: horizon band; --accent.
- **W4 Sun Glow** `#FFD08A` — Salt Mirror: glow where the sun has just set, planet ring.
- **W4 Planet Lit** `#E9C9F2` — Salt Mirror: lit side of the ringed planet.
- **W4 Planet Shadow** `#5B3FA8` — Salt Mirror: dark side of the planet.
- **W4 Fog** `#C24C7A` — Salt Mirror: fog.
- **W4 Silhouette** `#1C0E3F` — Salt Mirror: cairns and posts; scrim (--shade).
- **W4 Ink** `#FFF4E6` — Salt Mirror: --ink.
- **W5 Vault** `#2A0508` — Murmuration Library: ceiling vault.
- **W5 Oxblood** `#5C0F14` — Murmuration Library: walls and the long carpet.
- **W5 Fog** `#3A070B` — Murmuration Library: fog.
- **W5 Shelf Wood** `#3B0A0D` — Murmuration Library: shelves, ladders, tables.
- **W5 Spine Red** `#A3271F` — Murmuration Library: 55% of the book spines (another 30% use #7A1420, 5% use #1F3A3A).
- **W5 Gilt** `#C8922E` — Murmuration Library: 10% of the spines, balcony rail.
- **W5 Paper** `#FFF1CF` — Murmuration Library: the flying pages; --ink.
- **W5 Candle Gold** `#FFC24B` — Murmuration Library: flames and their light; --accent.
- **W5 Floor** `#1A0305` — Murmuration Library: floor outside the carpet; scrim (--shade).
- **W6 Overcast** `#DDE6F0` — Lightfall Canyon: the slit of sky.
- **W6 Fog** `#8F98A6` — Lightfall Canyon: fog.
- **W6 Concrete Light** `#B9BEC6` — Lightfall Canyon: lit concrete faces.
- **W6 Concrete Mid** `#7C838E` — Lightfall Canyon: most wall surfaces.
- **W6 Concrete Dark** `#2E333B` — Lightfall Canyon: undersides and deep recesses.
- **W6 Cyan** `#00E5FF` — Lightfall Canyon: four of the seven lightfalls; --accent.
- **W6 Magenta** `#FF2BD6` — Lightfall Canyon: three of the seven lightfalls.
- **W6 Channel** `#1B1F26` — Lightfall Canyon: the water channel. Scrim (--shade) is #14171C; --ink is #F4F7FA.
- **W7 Night** `#05070F` — Whale Aurora: sky; scrim (--shade).
- **W7 Horizon** `#0E1B2E` — Whale Aurora: horizon glow.
- **W7 Fog** `#070B18` — Whale Aurora: fog.
- **W7 Aurora Green** `#3DFFA2` — Whale Aurora: lower edge of the aurora; --accent.
- **W7 Aurora Teal** `#19D3C5` — Whale Aurora: middle of the aurora.
- **W7 Ice Violet** `#B39DFF` — Whale Aurora: top of the aurora, whale rim light.
- **W7 Deep Violet** `#6B4BD8` — Whale Aurora: snow shadows.
- **W7 Snow** `#DCE8F5` — Whale Aurora: snow where the moon hits it.
- **W7 Whale Glass** `#CFE6FF` — Whale Aurora: whale bodies. --ink is #EAF6FF.
- **W8 Deep Teal** `#052B33` — Clockwork Orchard: top of the sky.
- **W8 Fog** `#0B4A52` — Clockwork Orchard: fog and horizon.
- **W8 Ground** `#06343B` — Clockwork Orchard: ground.
- **W8 Moss** `#0E6B66` — Clockwork Orchard: moss between the brass rails.
- **W8 Brass** `#D9A441` — Clockwork Orchard: trunks, gears, leaves.
- **W8 Brass Light** `#FFD98A` — Clockwork Orchard: highlights; --accent.
- **W8 Brass Dark** `#7A5417` — Clockwork Orchard: shaded brass.
- **W8 Copper** `#C4683A` — Clockwork Orchard: every third gear and the pendulum bobs.
- **W8 Verdigris** `#3FC1A5` — Clockwork Orchard: patina on trunk collars.
- **W8 Bulb** `#FFE6A8` — Clockwork Orchard: glowing glass fruit. --ink is #FFF3D6; scrim (--shade) is #031D22.

## Typography
- **Display: wordmark, intro line, world names, drawer headings. Fraunces Variable with font-variation-settings 'opsz' 144, 'SOFT' 100, 'WONK' 0. World names at weight 300, upright. Intro line at weight 300 italic. Wordmark at weight 500.** — Fraunces Variable (OFL), weights 300/500. Self-host the font files.
- **Text: captions, buttons, drawer body. 16px/24px body, 14px/20px controls, weight 400, 500 for buttons and names in the index.** — Manrope Variable (OFL), weights 400/500. Self-host the font files.
- **Mono: world numbers, countdown, eyebrows, prices. 12px, letter-spacing 0.08em, uppercase for eyebrows.** — DM Mono (OFL), weights 400. Self-host the font files.

## Spacing & shape
- Spacing: 8px base unit. Desktop overlay margin 40px on all sides; phone margin 20px (12px for the bottom bar). Card slot max-width 620px. Controls are 44px circles with 12px gaps. Drawer width 440px with 32px padding; drawer sections are separated by 40px and a 1px hairline. The page never scrolls: html and body are 100dvh with overflow hidden; only the drawer and the bottom sheet scroll inside themselves.
- Radius: Controls and the phone bottom bar are fully round (999px). Panels: 20px on the drawer's inner corners and the top corners of the bottom sheet. The gate is a capsule: a rectangle 2.6 units wide and 4.4 units tall whose top and bottom are half circles of radius 1.3. No other rounded shapes in the interface.

## Motion
- Journey clock: every world runs the same 22.4 s timeline. 0 to 1.6 s arrive, 2.5 s title card in, 12.5 s title card out, 14.0 s gate opens, 20.0 s approach starts, 22.4 s crossing. Eight worlds loop in 179.2 s and never stop.
- Camera drift: the camera rides a centripetal Catmull-Rom rail. Speed is baseSpeed times m(t). m falls from 3.0 to 1.0 over the first 1.6 s with easeOutCubic, holds 1.0 until 20.0 s, then rises from 1.0 to 3.0 over 2.4 s with easeInCubic. baseSpeed is railLength / 24.4, about 1.5 units per second, so the speed leaving one world equals the speed entering the next.
- Gate opening: at 14.0 s a vertical hairline of light widens into the full capsule over 1600 ms with cubic-bezier(0.16, 1, 0.3, 1). The rim glow then breathes between 70% and 100% opacity on a 4 s sine until the crossing.
- Gate pass-through: 2.4 s, accelerating with easeInCubic. Over the same 2.4 s the overlay colors (--ink, --accent, --shade), the outer fog tint and the sound cross-fade with cubic-bezier(0.45, 0, 0.55, 1). The swap of worlds happens 0.15 units before the gate plane and must be invisible: no flash, no fade to black, no cut.
- Title card in: number fades in 400 ms; the name rises 18px and fades in over 900 ms with cubic-bezier(0.22, 1, 0.36, 1), 80 ms stagger per line; the caption follows 250 ms later over 600 ms. Title card out: 700 ms, 8px upward, cubic-bezier(0.4, 0, 1, 1). Same place every time.
- Interface: hover, press and toggle states take 200 ms with cubic-bezier(0.2, 0, 0, 1). The drawer and the bottom sheet slide in over 520 ms with cubic-bezier(0.22, 1, 0.36, 1) and out over 320 ms with cubic-bezier(0.4, 0, 1, 1).
- Look mode: drag input is smoothed with an exponential half-life of 120 ms. When look mode is switched off, or when an approach starts, the view returns to the rail direction over 1200 ms with easeOutCubic.
- One signature motion per world, named in each world section. Everything else in a world is still or moves only because of that motion (leaves move because fog passes, reflections move because rain lands). Nothing spins, pulses or floats for decoration, and no interface element animates on a loop except the progress tick.
- Reduced motion: the camera stands still at each world's rest pose, worlds change by a 2500 ms cross-fade every 20 s, in-world motion runs at 40% speed, title cards fade without moving, and the film grain is static.

## Imagery
No image, model, texture or audio files. Every world is built at run time from three.js primitives, instanced meshes, noise-displaced geometry, points and small GLSL shaders; any sprite or matcap texture is painted on an in-memory canvas at start-up. No shadow maps, no transmission materials and no post-processing passes: glow is additive geometry, depth is fog. All sky and fog gradients add a one-step hash dither so dark gradients never band. A film-grain layer sits above the canvas: a 128px noise tile painted on a canvas at start-up, used as a CSS background at 6% opacity with mix-blend-mode overlay, shifted to a new offset 8 times per second. A soft vignette (radial gradient, transparent to 22% black at the corners) sits under the overlay text. Behind the text in the lower left there is a scrim: a radial gradient of the current world's --shade color, 72% at the corner fading to 0 at 60% of the viewport width, strong enough that the caption keeps a contrast of at least 4.5:1 in every world.

## Tone
Calm, exact, a little dry. Short sentences with concrete nouns and numbers. No exclamation marks, no hype words, nothing about technology on the surface: the copy talks about rooms, light and time.

---
Inspired by Hands-off journey through code-drawn 3D worlds linked by portals, with synthesized ambient sound by @Ethan Mollick — https://www.oneusefulthing.org/p/fable-52-and-jagged-agi
— Prompt by VibeFather · https://vibefather.ai/t/3d-portal-worlds-journey · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
