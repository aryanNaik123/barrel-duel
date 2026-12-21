# Barrel Duel

3D one-on-one surfing game for phones. One static file, `index.html`, no build step. Deployed on Vercel from `main` (https://barrel-duel.vercel.app); every push redeploys.

## Layout of index.html

- First `<script>` (between `/*SIM*/` and `/*ENDSIM*/`): pure game logic, no rendering. `profile(u, z)` is the wave cross-section, `Surfer` is the physics and scoring, `botInput` is the bot. It can be run in Node on its own.
- Second `<script>`: three.js r128 scene, HUD, input, networking, main loop (`tick`).
- Coordinates: the breaking foam front is at z = 0, the open face is at z < 0. A surfer is `d` metres ahead of the foam and `s` (0..1) up the face. `WPH` is how far the water has travelled; wave sections, rings and crumbling sections are all functions of it so both players see the same wave.
- Water is one `ShaderMaterial` (`WATER_FS`) shared by the wave mesh and the flat sea. The wave mesh is rebuilt every frame in `updateWave()`.

## Online play

- Inside a Claude artifact it uses the `room` capability. Anywhere else it loads PeerJS and uses a WebRTC data channel (`p2pHeat`, `p2pJoin`), shaped like the room object so `onHeatPeers` is shared.
- Host owns the clock and phase (`ph`, `ep`, `t`); each side simulates its own surfer and sends its whole state about 12 times a second.
- Private heat id: `barrelduel-heat-<code>`. Quick match: first player takes the id `barrelduel-quick-v1`, the next one connects to it.
- Not yet tested between two real devices.

## Testing

Open the page with `#test` in the address. `window.__bd.run(frames)` steps the game without waiting for real time and returns the player state; `__bd.input.kl / kr / kg` are left, right and grab; `__bd.me`, `__bd.rival`, `__bd.scene`, `__bd.waterMat` are exposed.

Headless check of the logic: extract the first script and loop `botInput` + `Surfer.step` in Node (advance `WPH += W * dt`).

## Open issues from the first playtest

- The barrel is hard to get into and stay in: the pocket pull (`d < 10` block in `Surfer.step`) pushes a low line out quickly. Needs tuning so a mid-high line holds position and the curl is visible on screen.
- The bot scores far more than a first-time player (thousands within 15 seconds). Tone down combo growth or the bot.
- The wave reads as a gentle slope from the chase camera. Wanted: a more dramatic, more varied wave (bigger face, visible throwing lip, closeout sections, sets).
- Trick popups are faint when they sit over the sun.
- A faint line is still visible where the wave mesh meets the flat sea (x = 11).
- Performance on older phones is unknown; there is no low-detail mode.
