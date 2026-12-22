# Barrel Duel

3D one-on-one surfing game for phones. One static file, `index.html`, no build step. Deployed on Vercel from `main` (https://barrel-duel.vercel.app); every push redeploys.

## Layout of index.html

- First `<script>` (between `/*SIM*/` and `/*ENDSIM*/`): pure game logic, no rendering. `rowAt(z)` describes the wave at one distance along the line (height, how far the lip is thrown, which section is there), `profile(u, z)` is the cross-section built from it (one continuous strip: u 0..0.7 the face, 0.7..0.85 the underside of the lip out to its tip, 0.85..0.95 the top of the lip back to the crest, 0.95..1 the back of the wave; the lip follows the path of thrown water and its length grows with `c`), `Surfer` is the physics and scoring, `botInput` is the bot. It can be run in Node on its own.
- Second `<script>`: three.js r128 scene, HUD, input, networking, main loop (`tick`).
- Coordinates: the breaking foam front is at z = 0, the open face is at z < 0. A surfer is `d` metres ahead of the foam and `s` (0..1) up the face. `WPH` is how far the water has travelled; everything on the wave is laid out along `p = d + WPH`, so a feature appears far down the line and travels toward the break, and both players see the same wave. `WSEED` (set to the heat number `ep`) picks the order of the sections.
- Wave features: sets (`setAt`, a 150 m stretch of bigger swell every 340 m) and one section slot every 62 m (`slotType`): 1 crumble (ride high over it for a floater), 2 bowl (the lip throws over; riding inside it is a tube), 3 closeout (the top dumps once it is within about 38 m of the break; be low or in the air). The pocket next to the foam is also a barrel: a mid-high line settles at about d = 4.5 and the foam closes in the longer `barrelT` runs.
- Spots: `ZONES` in the sim. The heat runs down a coast, 250 m of `p` per spot (the Point, the Reef, the Sandbar, the Outer Bank), each with its own wave height, set strength and section mix; `zoneAt(p)` gives the spot and the blend into the next. In the renderer `PAL` holds each spot's water, haze and sky, and `zoneLook()` blends them.
- The wave also moves on its own: a peak that wanders along the crest and a slow breathing (`sectAt`), pulses of feathering lip (`rowAt`), and a break that surges and backs off (`surgeAt`, added to `W` inside `Surfer.step`). All are functions of `WPH`, so both phones agree.
- Landmarks (`buildWorld`): boats, buoys, rocks, a pier, sea stacks, a lighthouse. Each has a fixed `p` and loops every 1000 m; `stepWorld()` places it at `z = -(p - WPH)`, so it slides past as the wave travels. They are scenery only, with no collisions. Keep them at x > FACE + 5 or x < -50 so they stay off the wave.
- The look is close to photographic big-wave surfing: navy at the foot of the face, teal at the top, small riders, long white wakes, cumulus on the horizon. `BIG` (sim) makes the wave taller; the physics divides it back out, so changing it does not change scoring or balance.
- Light: `lightU` (sun direction and colour, horizon, mid and high sky) is shared by the sky, water, surfers, spray and headlands. `PAL` holds one palette per spot and `zoneLook()` blends them continuously, so a heat runs from hazy morning to sunset. `skyCol()` in `SKY_GLSL` is the one sky function; the water reflects it and fades into it, which is why there is no line at the horizon.
- Water is one `ShaderMaterial` (`WATER_FS`) shared by the wave mesh and the flat sea. The wave mesh is rebuilt every frame in `updateWave()`. The open sea is a grid that rolls in the vertex shader (`uSea`), fading to flat and level with the wave's outer edge at x = FACE; keep it that way or a seam shows.
- Two generated 256 px textures feed every shader: `noiseTex` (R, G: two noises; B, A: slope of R for ripples) and `foamTex` (R: foam lace, G: bubbles, B: billows for clouds and heaped foam, A: streaks). Do not go back to computing noise per pixel.
- Lens (`post`): the scene is drawn to an antialiased texture, then bloom, sun rays, water on the lens (`lens.wet`), the underwater view in a wipeout (`lens.dunk`), boost blur and the colour grade are added. `lens.on = false` draws straight to the screen; slow phones fall back to it after the resolution steps run out.
- Replay: `rec` holds the last 170 frames of both surfers; the best trick is kept in `best` and loops on the results screen through `rpA` / `rpB` (`playClip`). It is local only and sends nothing.
- Drawing cost is almost all pixels. Things that keep it down: the sky is drawn last so hidden sky is never shaded; the wave draws before the sea; the sea uses the short `SEA` path; landmarks out of view are hidden; the HUD only writes when a value changes; the pixel ratio starts at 1.35 at most and steps down to 0.7 when most frames run under about 45 a second.
- Surfers: `bodyGeo` is one continuous body of rings (`TOR`, `LEG`, `ARM` tables) rebuilt each frame around the skeleton in `poseRig()`; `limb()` rounds the knees and elbows. Head, hair, hands and feet are sculpted spheres. `place()` picks the pose from the surfer's state.

## Online play

- Inside a Claude artifact it uses the `room` capability. Anywhere else it loads PeerJS and uses a WebRTC data channel (`p2pHeat`, `p2pJoin`), shaped like the room object so `onHeatPeers` is shared.
- Host owns the clock and phase (`ph`, `ep`, `t`); each side simulates its own surfer and sends its whole state about 12 times a second.
- Private heat id: `barrelduel-heat-<code>`. Quick match: first player takes the id `barrelduel-quick-v1`, the next one connects to it.
- Not yet tested between two real devices.

## Testing

Open the page with `#test` in the address. `window.__bd.run(frames)` steps the game without waiting for real time and returns the player state; `__bd.input.kl / kr / kg` are left, right and grab; `__bd.me`, `__bd.rival`, `__bd.scene`, `__bd.waterMat` are exposed. `__bd.auto = true` lets the bot steer your surfer; `__bd.cam = [px, py, pz, lx, ly, lz]` fixes the camera relative to your surfer; `__bd.row(z)` is `rowAt`; `run` only draws its last three frames, so stepping is quick.

Balance check (300 heats in Node, bot alone): `botInput` takes a skill from 0 to 1 and averages about 3,500 points at 0.05, 9,000 at 0.45 and 13,000 at 1. In practice heats the skill follows the score gap, so the bot stays near the player. A scripted novice (zigzags, lets go of spins at random, ignores sections) averages about 8,000 with 2 to 3 wipeouts. Combo, boost and final rush multiply only up to x6. In the air, a near miss (30 to 66 degrees off a half turn) eases toward a clean landing when the player is not steering.

Headless check of the logic: extract the first script and loop `botInput` + `Surfer.step` in Node (advance `WPH += W * dt`).

## Open issues

- Sound is all generated in the page (`tone`, `burst`, the looping roar); it has not been listened to on a device, so levels may need adjusting.
- The game is still one wave you cannot leave. A free-roam version (paddling, choosing between waves) would need new physics, camera and netcode.

- None of the wave or scoring changes have been played by a person yet; the numbers come from bot heats. Likely to need tuning: how often closeouts come, how fast the foam closes in on a barrel, and whether the bot (about 10,000 a heat) is beatable by a new player.
- The chase camera moves in under any lip thrown over the surfer (`tubeCam`), because from outside the curtain hides them. Keep that if the lip shape changes.
- The barrel camera next to the foam sits close behind the surfer because the white water fills the space behind; it may feel cramped.
- Performance has only been measured on a software renderer, where this version runs about 20% fewer frames a second than the one before it (7.3 against 9.3), mostly from antialiasing and the lens passes. Real phones are untested.
- Online play is still not tested between two real devices.
