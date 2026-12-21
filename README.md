# Barrel Duel

A 3D one-on-one surfing game for phones. Two surfers share one breaking wave for a 75 second heat.

- Left thumb climbs the face, right thumb drops down it. Both thumbs: grab in the air, boost on the wave.
- Launch off the lip and spin, ride the barrel, ride through rings, float over crumbling sections.
- The wave changes as you ride: sets of bigger swell, bowl sections where the lip throws over and you ride inside the tube, and closeouts you have to get under or jump.
- Each heat runs down a coast through four spots (the Point, the Reef, the Sandbar, the Outer Bank), each with its own kind of wave, water colour and landmarks sliding past.
- Online play is a direct phone-to-phone link (WebRTC via PeerJS). Quick match, or create a heat and share the 4 character code.
- Practice against a bot works offline.

## Deploy

It is a single static file, `index.html`. No build step.

On Vercel: Add New > Project > import this repository > Deploy. Framework preset "Other", no build command, output directory left empty.
