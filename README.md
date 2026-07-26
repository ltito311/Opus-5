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
| Tap a customer | Hands over every plated item their order still needs |
| Tap the trash bin | Dumps the whole plating board |
| Tap burnt food | Bins it |

Serve fast for bigger tips, chain quick serves for a combo multiplier. Five
walkouts and the kitchen closes. Keyboard: `Space` starts/pauses, `M` mutes.

## Level design

100 seconds, escalating spawn rate, three stars at **$1600 / $2300 / $3050**.
Tuned against a scripted bot constrained by a realistic tap budget, where every
cook / plate / serve costs exactly one tap:

| Player | Coins | Result |
| --- | --- | --- |
| Expert (4.5 taps/s) | ~3900 | 3 stars |
| Sharp (3.2 taps/s) | ~3400 | 3 stars |
| Decent (2.4 taps/s) | ~2470 | 2 stars |
| Average (1.8 taps/s) | ~1680 | 1 star |
| Sloppy (1.2 taps/s) | ~970 | fails |

## Technical notes

- Canvas 2D throughout. 900x1600 portrait virtual resolution, letterboxed to
  any screen; pointer events so mouse and touch share one path.
- Fixed 1/60 timestep accumulator with interpolated rendering.
- Depth is real: the room bakes into a **back** layer and the counter/prep bar
  into a **front** layer, so customers are genuinely clipped by the counter.
- Static art (room, three appliance bodies, serving board and plates) is baked
  into offscreen canvases; gradients are memoised. Only live effects — embers,
  frying bubbles, steam, particles, tweens — are redrawn each frame.
- All audio is synthesised with WebAudio: filtered noise for sizzle and fryer
  drop, bell partials for the serve ding, pitch-stepped squares for coins, and
  a looping brown-noise room tone plus a slow warm pad for ambience.
