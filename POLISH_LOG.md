# Endless Swell — Visual & Audio Polish Log

This document records the rendering pipeline migration, GPU visual upgrades, realistic ocean & whitewater overhaul, viewport options, procedural audio upgrades, and next high-impact graphic enhancements for **Endless Swell** (`100%` static, zero build step, GitHub Pages ready).

---

## 1. Libraries Added (Static CDN / Zero-Asset)

| Library | Source / Delivery | Role |
| :--- | :--- | :--- |
| **PixiJS v8 (`pixi.js@8.6.6`)** | `https://cdn.jsdelivr.net/npm/pixi.js@8.6.6/dist/pixi.min.js` | Hardware-accelerated **WebGL / WebGPU** 2D scene graph, batched sprite rendering, additive light blending, anti-aliased vector graphics, and DPR-aware (`Math.min(dpr, 2)`) responsive canvas scaling. |
| **ZzFX (Embedded Procedural Synth)** | Embedded compact Web Audio synthesizer (`zzfx()`) | Zero-asset, pitch-varied micro-SFX for paddle strokes, wave catch chimes, pump boosts, carve slashes, trick/combo hits, wipeout splashes, lineup wave passes, and UI clicks—layered alongside the procedural pink/white noise Ocean Surf & Barrel ambience. |

---

## 2. Visual, Lighting & Performance Upgrades Implemented

### Realistic Ocean, Wave Face, Whitewater & Water Reflections Pass (Build 4)
1. **Chaotic Billowing Churning Whitewater (Zero Solid Wall or C-Arcs):**
   - Replaced the solid polygon foam wall and repeated C-arc strokes with a 3-layer GPU sprite foam mass driven by a pre-baked multi-lobed feathered puff texture (`foamPuffTex`, `128x128`) and feathered spray streaks (`sprayStreakTex`, `96x32`):
     - **Aerated Aqua/Teal Under-Wash (`18` sprites):** Pale aerated aqua/teal billows where churning foam dissolves back into the dark water below and ahead.
     - **Billowing Churning Core (`50` sprites):** Tumbling, overlapping organic foam clouds shading from deep shaded foam-blue in the underbelly to crisp bright white along the upper/outer rim.
     - **Exploding Outer Edge & Flying Plumes (`18` sprites + pooled droplets & mist):** Bright white bursts and spray streaks punching unevenly out of the front edge, paired with outward-shooting spray droplets and upward-drifting mist plumes rising behind the curl.
2. **Organic Jagged Crashing Lip & Crest-Hugging Backlit Translucent Glow:**
   - Replaced the rigid geometric curl claw with a softly curved, translucent organic hood and `16` animated feathered `sprayStreakTex` / `foamPuffTex` bursts tearing apart into uneven spray streaks as the lip pitches forward.
   - Added a 3-band **crest-hugging backlit glow** (`waveBacklitGfx`) spanning the upper `15–20%` of the wave face right under the undulating crest, blending subsurface scattering (`th.sss`) with the horizon sky hue (`th.skyHoriz`) so twilight purple/cyan or sunset gold shines through the thin upper lip.
3. **Wave Face Texture, Steepness-Bending Vertical Tension Lines & Foamy Webbing:**
   - Replaced straight diagonal lines with **curved vertical tension lines** (`v^2.25` J-curve) that bend dynamically with local wave steepness—nearly vertical near the pitching lip, sweeping smoothly out toward the flat trough—plus subtle animated cross-ripples and a scrolling pre-baked micro-ripple texture (`waveRippleTex`, batched sprite pair).
   - Added a pre-baked seamless cellular **foamy webbing / sea-lace** texture (`foamWebTex`, `256x128` with baked vertical alpha feathering) scrolling across both the lower wave trough and upper foreground ocean so the whitewater, trough, and foreground feel organically connected.
4. **Twilight Moonlight Reflections & Surfer Water Connection:**
   - Added broken, twinkling additive moonlight/sunlight highlights across **all four water zones**: distant horizon ocean (`10` glints), the undulating top wave crest (`14` crest-aligned glints), the steep curving wave face (`18` slope-tilted glints), and multi-octave **choppy foreground swells** (`34` ridge-riding sparkles + broken swell-crest rim segments).
   - Enhanced the surfer's connection to the water with a tightened grounded contact shadow directly under the board (which softens and projects onto the crest when airborne) and a feathered **V-shaped spray rooster-tail** (`roosterTailGfx` + `6` V-fanned `sprayStreakTex` sprites + continuous tail droplets) kicking off the board tail proportional to speed and carve intensity.
5. **Full-Screen & Vertical 9:16 Mode:**
   - Added compact **Vertical 9:16** (`#hudOrientBtn` / `#menuOrientBtn`) and **Full-Screen** (`#hudFsBtn` / `#menuFsBtn`) glass toggle buttons to both the top-right HUD and start menu header, backed by a `ResizeObserver`-driven `#app` resize loop and optional `screen.orientation.lock('portrait')`.

### Core GPU Scene Graph & Zero-Allocation Object Pools (Build 3 Foundation)
- **11-Layer Depth-Sorted PixiJS v8 Pipeline:** Dynamic offscreen gradient strips (`skyGradRes`, `waveGradRes`, `fgGradRes`, `hazeGradRes`), pre-baked procedural GPU textures (zero per-frame canvas blurs, zero external asset paths), additive celestial glow, layered horizon fog, and subtle vignette.
- **Zero-Allocation GPU Particle & Text Pools:** Pre-allocated sprite pools (`320` sea spray droplets, `96` rising mist plumes, `48` additive boost sparks, `14` pooled GPU `PIXI.Text` callouts) to keep mobile portrait rendering locked at 60 FPS with zero GC hitches.

---

## 3. High-Impact Graphic Improvements to Try Next

1. **Custom GLSL Water Caustics & Barrel Refraction Shader (`PIXI.Filter`):**
   - Attach a lightweight procedural GLSL fragment shader to the wave face and barrel water curtain to animate subtle Voronoi light caustics across the glossy water and refract background light through the arching barrel tube in real time.
2. **Real-Time Planar Sky & Surfer Reflection Pass on Glassy Foreground Water:**
   - Render the sky, celestial glow, coastal silhouette, and airborne surfer into a half-resolution offscreen `RenderTexture`, flip it vertically onto the bottom 20% foreground ocean layer, and displace it horizontally with a fast sine/ripple shader for true glassy mirror reflections during Dawn Patrol and Twilight.
3. **Dynamic Weather & Squall Micro-Climates:**
   - Add optional per-break weather states (offshore wind-blown spray gusts, passing tropical rain squalls at Teahupo'o/Uluwatu, rolling coastal fog banks at Mavericks/Nazaré, and distant Twilight horizon lightning) using a pooled rain-streak layer and dynamic sky/fog grading.
