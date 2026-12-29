# Endless Swell — Visual & Audio Polish Log

This document records the rendering pipeline migration, GPU visual upgrades, procedural audio upgrades, and next high-impact graphic enhancements for **Endless Swell** (`100%` static, zero build step, GitHub Pages ready).

---

## 1. Libraries Added (Static CDN / Zero-Asset)

| Library | Source / Delivery | Role |
| :--- | :--- | :--- |
| **PixiJS v8 (`pixi.js@8.6.6`)** | `https://cdn.jsdelivr.net/npm/pixi.js@8.6.6/dist/pixi.min.js` | Hardware-accelerated **WebGL / WebGPU** 2D scene graph, batched sprite rendering, additive light blending, anti-aliased vector graphics, and DPR-aware (`Math.min(dpr, 2)`) responsive canvas scaling. |
| **ZzFX (Embedded Procedural Synth)** | Embedded compact Web Audio synthesizer (`zzfx()`) | Zero-asset, pitch-varied micro-SFX for paddle strokes, wave catch chimes, pump boosts, carve slashes, trick/combo hits, wipeout splashes, lineup wave passes, and UI clicks—layered alongside the procedural pink/white noise Ocean Surf & Barrel ambience. |

---

## 2. Visual, Lighting & Performance Upgrades Implemented

### GPU Scene Graph & Atmospheric Depth (11-Layer Pipeline)
1. **Dynamic GPU Gradient Strips (`skyGradRes`, `waveGradRes`, `fgGradRes`, `hazeGradRes`):** Offscreen canvas gradient strips upload to GPU textures only during spot/time-of-day color transitions (`~40ms` throttled uploads), keeping per-frame texture upload cost near zero while preserving silky color transitions across all **10 surf breaks** and **4 times of day**.
2. **Real-Time Celestial & Water Lighting Cues:**
   - Pre-baked soft radial bloom (`softGlowTex`), crisp sun disc (`sunDiscTex`), and alpha-composited crescent moon (`crescentMoonTex`) rendered with **additive GPU blending (`blendMode = 'add'`)**.
   - Shimmering additive sun/moon specular reflection column dancing across the glassy foreground ocean swells.
   - Crisp twinkling starfield during Twilight / Dusk and Nazaré's warm pulsing cliffside lighthouse beacon.
3. **Subsurface Scattering (SSS) Wave Crest Glow:**
   - Dual-pass backlit translucent emerald/gold glow rendered along the thin upper wave lip with **additive GPU blending** (`sssGfx`), dynamically brightening when approaching steep barrels or golden-hour lighting.
4. **Layered Atmospheric Fog & Vignette:**
   - Dedicated `hazeSprite` band along the ocean horizon that thickens naturally at moody breaks (Nazaré, Mavericks, Hossegor) and Dawn Patrol.
   - Subtle pre-baked radial edge vignette (`vignetteSprite`) that frames the portrait viewport and boosts foreground contrast without obscuring the HUD or touch controls.
5. **Grounded Contact Shadows & Motion Interpolation:**
   - Dynamic elliptical contact shadow (`shadowSprite`) projected onto the wave face directly beneath the surfboard—scaling and softening accurately with aerial height during launches and tightening during bottom turns and barrel tucks.
   - Soft golden/aqua **pump compression glow** (`pumpGlowSprite`) under the board during sweet-spot down-face pumps so players get instant visual timing feedback.
   - Smooth spring-damped pitch, lean, knee-bend, and spin interpolation across `LINEUP`, `PADDLING`, `RIDING`, `AIRBORNE`, and `WIPEOUT` states.
6. **Zero-Allocation GPU Sprite Object Pools:**
   - Pre-allocated GPU `PIXI.Sprite` pools eliminate garbage-collection frame spikes during heavy carves, lip blows, and aerial chains:
     - **Sea Spray Pool:** `320` pooled droplet sprites fanning from board rails, carving tails, paddle strokes, and landings.
     - **Breaking Lip Mist Pool:** `96` pooled soft atmospheric mist sprites rising continuously from the whitewater pocket.
     - **Boost & Trick Spark Pool:** `48` additive spark sprites triggered by sweet-spot pumps, air wedges, and combo landings.
     - **Diegetic Callout Pool:** `14` pooled GPU `PIXI.Text` nodes for trick names, speed callouts (`SWEET PUMP!`, `DROP IN!`), and multiplier popups.

### Gameplay & Readability Refinements Preserved & Added
- **Seated Lineup Wave Selector (`LINEUP`):** Sit upright on your board outside the break reading incoming swells (`Inside Roller 1x`, `Clean Set 1.4x`, `Bomb Set 2x`, `Mushy Swell`) with clean diegetic wave-preview cards and `PASS` / `PADDLE` right-side buttons.
- **Uneven Dynamic Wave Sections:** Spatially interpolated scrolling sections (`CLEAN WALL`, `FAST WALL`, `FLAT SPOT`, `HOLLOW TUBE`, `AIR WEDGE`) reshape the wave profile ahead, with a dynamic green target-speed bracket inside the `SPD` bar and an `AHEAD:` horizon preview badge.
- **High-Contrast Foreground Readability:** Rim-lit surfer silhouette and cream surfboard rails remain immediately legible against deep ocean troughs, bright midday foam, and dark twilight swells.

---

## 3. High-Impact Graphic Improvements to Try Next

1. **Custom GLSL Water Caustics & Barrel Refraction Shader (`PIXI.Filter`):**
   - Attach a lightweight procedural GLSL fragment shader to the `waveContainer` and `barrelCurtainGfx` to animate subtle Voronoi light caustics across the glossy wave face and bend light through the translucent arching barrel curtain in real time.
2. **Real-Time Planar Reflection Pass on Glassy Foreground Water:**
   - Render the sky, celestial glow, coastal silhouette, and airborne surfer into a half-resolution offscreen `RenderTexture`, flip it vertically onto the bottom 20% foreground ocean layer, and displace it horizontally with a fast sine/ripple shader for true glassy water reflections during Dawn Patrol and Golden Hour.
3. **Dynamic Weather & Squall Micro-Climates:**
   - Add optional per-break weather states (light offshore spray streaks, passing tropical rain squalls at Teahupo'o/Uluwatu, rolling coastal fog banks at Mavericks/Nazaré, and distant heat-lightning flashes at Twilight) using a pooled screen-space rain/streak layer and dynamic sky/fog color grading.
