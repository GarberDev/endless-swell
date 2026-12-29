# Endless Swell

A single-file, GPU-accelerated mobile-first vertical (portrait) 2D surfing game powered by **PixiJS v8 (WebGL / WebGPU)**, **ZzFX** procedural audio, CSS, and vanilla JavaScript—100% static with zero build step.

**Play Live:** https://garberdev.github.io/endless-swell/

## Features
- **GPU-Accelerated Rendering (PixiJS v8):** Crisp hardware-accelerated WebGL/WebGPU graphics with DPR scaling, additive subsurface scattering (SSS) crest glow, sun/moon water reflections, layered atmospheric haze, subtle vignette, grounded board contact shadows, and zero-allocation GPU sprite object pools for sea spray, mist, and boost sparks.
- **10 Famous Surf Breaks:** Pipeline, Teahupo'o, Nazaré, Mavericks, Uluwatu, J-Bay, Malibu, Snapper Rocks, Trestles, and Hossegor—each with unique wave geometry, water palette, sea mist, and coastal horizon silhouettes.
- **4 Dynamic Times of Day:** Dawn Patrol, Midday, Golden Hour, and Twilight / Dusk with smooth procedural lighting transitions.
- **Lineup Wave Selection:** Sit out in the lineup bobbing over incoming swells (`Inside Roller 1x`, `Clean Set 1.4x`, `Bomb Set 2x`, `Mushy Swell`) and decide whether to **PASS** or **PADDLE** into each wave.
- **Uneven Dynamic Wave Sections & Active Speed Management:** Read changing wave sections ahead (**Clean Wall**, **Fast Wall**, **Flat Spot**, **Hollow Tube**, **Air Wedge**) using the dynamic target-speed bracket on your `SPD` gauge—pump down steep fast sections, carve cutbacks through flat spots, stall inside hollow barrels, and boost off air wedges.
- **Active Paddle-In, Pumping & Barrel Riding:** Build paddle speed to clear each swell's catch threshold, pop up cleanly, hold **PUMP** down the face and release upward for speed boosts, or lock into **TUBE** rides behind a translucent water curtain.
- **Full Trick Arsenal & Combos:** Chain directional wave-face maneuvers (**Off-The-Lip Snap**, **Lip Floater**, **Roundhouse Cutback**, **Layback Slash**, **Power Bottom Turn**) and aerial combos (**Indy**, **Stalefish**, **Tail**, **Nose Grabs** with tweaked holds, **Air Reverse 360**, **Alley-Oop Flip**, **360 Shuv-It**, and **Superman Flip**) with a live combo multiplier.
- **Ergonomic Mobile & Desktop Controls:** Compact left thumb joystick + 2 context-aware right-side action buttons. Desktop keys: `W`/`A`/`S`/`D` or Arrow keys, `Space`/`J` (Paddle/Pop Up/Pump/Tube/Grab), `K`/`Shift` (Pass/Paddle/Trick/Spin).
- **Procedural Audio (ZzFX + Web Audio):** Dynamic pink/white noise ocean swell and hollow barrel acoustics paired with pitch-varied ZzFX micro-SFX for paddles, catches, pump boosts, carves, tricks, and UI feedback.

See [POLISH_LOG.md](./POLISH_LOG.md) for rendering architecture details and future graphics roadmap.
