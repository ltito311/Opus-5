# Sizzle Rush — Kitchen Frenzy

A complete cooking time-management game in a **single self-contained HTML file**.
Zero external assets: every pixel of art, every sound, and all UI is generated
procedurally in code. No images, no fonts, no audio files, no CDN links.

Open `index.html` in any modern browser — desktop or phone.

## Play

| Gesture | Effect |
| --- | --- |
| Tap an ingredient chip (or its appliance) | Starts that item cooking in a free slot |
| Tap food when its ring reads READY | Plates it |
| Tap a plate | Sends that dish to the customer who needs it most urgently |
| Tap a customer | Hands over everything their order still needs |
| Tap the trash bin | Dumps the whole plating board |
| Tap burnt food | Bins it |

The drink dispenser pours by itself and serves straight from the machine, so
drinks cost no taps and never occupy a plate. Every item handed to a customer
refills part of their patience meter, so chipping away at a big order keeps
them happy. Serve fast for bigger tips, chain quick serves for a combo
multiplier. Five walkouts and the kitchen closes. Keyboard: `Space`
starts/pauses, `M` mutes.

## Levels

The level-select map is painted artwork, supplied as AI-generated sprite
sheets and embedded as WebP data URIs (~470KB) so the game stays a single
self-contained file. Two venues use full-bleed scenes (Docks & Port, Tropical
Archipelago), two are framed scene panels (jungle ruins, mountain peaks), and
the cut-out tropical island has its studio backing keyed to transparent so it
floats on the sea. Level chips lay over the art.

**100 levels across 8 themed venues** — Sunset Diner, Harbour Grill, Park Café,
Midnight Express, Stadium Snack Bar, Alpine Lodge, Route 66 Stop and Neon
Nights. Each venue repaints the same room: wall and tile colours, trim, lamp,
counter timber and the view through the window (dusk city, sea sunset with
sailboats, daytime park, night skyline, stadium floodlights, snowy pines,
desert mesas, neon rain). Progress and stars are saved to local storage.

Levels vary by goal as well as difficulty:

| Goal | Asks for |
| --- | --- |
| Coins | Earn a coin total |
| Customers | Serve a number of customers |
| Likes | Serve customers while their patience is still above half |

Some levels add a constraint that ends the shift instantly: **no burnt food**
or **no waste**. The first venue is a deliberate on-ramp — slower arrivals,
longer patience and more walkout headroom, easing to the normal curve by
level 13.

### Calibration

Star targets are not guesses. `scratchpad/calibrate.js` drives a bot through
every level with a realistic tap budget, where every cook, plate and serve
costs exactly one tap. Three stars sits at ~92% of what a comfortable 1.7
taps/s run achieves; one and two stars sit well below it. Measured across the
whole game:

| Pace | Result |
| --- | --- |
| 2.4 taps/s | 3 stars throughout |
| 1.7 taps/s | ~2.9 stars average |
| 1.2 taps/s | clears all 100 levels, 1-2 stars |
| 0.9 taps/s | clears most of venue 1, struggles later |

## Meta loop

Coins earned in service go into a wallet and buy permanent upgrades, along the
two axes the genre teardown describes:

| Axis | Upgrades |
| --- | --- |
| Food value | Burger, Fries, Soda prices (+15% per tier, 5 tiers) |
| Kitchen hardware | Grill Bay and Fry Bay (+1 slot), Prep Speed, Heat Guard, Plating Board (5 → 7 plates) |

**Boosters are earned, never bought** — that is the deliberate departure from
the reference, which sells them for hard currency. Three stars grants one at
random; two stars sometimes grants a cupcake. Extra Time, Burn Proof and
Double Tips are armed on the level card; Cupcake is a live button that fully
restores whoever is closest to walking out.

The level card follows the reference wireframe: title plate, star track with
targets, a goal strip (target / time / walkouts or constraint), the booster
row with owned counts, and Upgrade + Play side by side.

## Characters

Customers are assembled procedurally — skin tone, hair style and colour,
shirt, accessory, facial features, head and shoulder scale. Roughly a third of
arrivals are one of six recognisable regulars: chef (toque), cowboy (wide-brim
hat), punk (mohawk), elder (glasses and grey buzz), kid (smaller, capped) and
diva (long blonde hair).

## Technical notes

- Canvas 2D throughout. 900x1600 portrait virtual resolution, letterboxed to
  any screen; pointer events so mouse and touch share one path.
- Fixed 1/60 timestep accumulator with interpolated rendering.
- Depth is real: the room bakes into a **back** layer and the counter/prep bar
  into a **front** layer, so customers are genuinely clipped by the counter.
- Static art (room, three appliance bodies, serving board and plates) is baked
  into offscreen canvases; gradients are memoised. Only live effects — embers,
  frying bubbles, steam, particles, tweens — are redrawn each frame.
- All audio is synthesised with WebAudio. The music is a generated four-bar
  loop — marimba arpeggios over a C/Am/F/G progression, soft bass on the
  downbeats and a light shaker — scheduled ahead on the audio clock so timing
  never depends on the render loop. It lifts with your combo chain and in the
  closing seconds. Effects are voiced softly and share a pentatonic ladder, so
  coins and combos always land in key.
