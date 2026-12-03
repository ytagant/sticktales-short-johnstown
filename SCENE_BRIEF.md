# SCENE BRIEF — Stick Tales Short: The Johnstown Flood (1889)

## Package / engine
- Vertical Short, 1080x1920, 30 fps. Voice: 51.01 s, **total 1530 frames (f0–f1529)**.
- Voice: voice.mp3 (Muse TTS, avocado_v2:MAI_03). Timing: work/phrases.json, work/words.json, work/segments.json (regenerate only if the voice changes: `python3 timing.py voice.mp3 script.txt --out work`).
- **Engine: the project-10 shorts kit.** The rendering machine clones THIS package and builds on the project-10 engine structure (render.mjs + web/ world/cast/story pattern, finish.sh pipeline) exactly as in ~/workspace/stickman-claude/project-10/. Author the world + story from this brief; keep characters as simple stick figures in the kit's style.
- Shot boundaries below follow work/phrases.json exactly — every frame f0–f1529 is covered, no gaps.

## Shot list (6 shots)

### Shot 1 — HOOK: a lake in the sky (frames 0–208)
Narration: "Fourteen miles above a town sat a lake in the sky, twenty million tons of water behind a dam weakened by rich men."
Scene: Vertical composition built for the hook: at the TOP of frame, a wide blue lake held in a green bowl of hills behind a long earthen dam; far BELOW it, tiny in the valley, the town of Johnstown — rooftops, church spire, iron works chimneys. One slow push-in toward the dam so the height difference (and the danger) reads instantly. The dam face already shows a thin crack line.

### Shot 2 — The day it gave up (frames 209–318)
Narration: "On the last day of May, 1889, the dam gave up."
Scene: Storm clouds mass over the lake; the water level sits at the very lip of the lowered dam crest, spilling over it in sheets. The crack in the dam face widens; a chunk of the crest slumps. Beat ends on the first bulge of earth giving way — the collapse itself lands in Shot 5, this shot is the held breath before it.

### Shot 3 — How the rich men weakened it (frames 319–783)
Narration: "The lake was the private playground of a millionaires' club, steel kings like Andrew Carnegie. To make it nicer, they lowered the top of the dam. The dam's safety pipes had already been sold for scrap. A screen across the spillway, to keep their fish in, choked its only escape."
Scene: Four quick beats on and around the dam. Beat 1 — wealthy stick figures in top hats fishing from a wooden dock, a clubhouse behind them. Beat 2 — workers shaving the dam crest lower while a carriage rolls across the flattened top. Beat 3 — the dam's iron discharge pipes being carted away on a wagon (sold for scrap). Beat 4 — an iron-bar screen fixed across the spillway with fish shapes behind it, driftwood already piling against the bars.

### Shot 4 — The warning nobody heeded (frames 784–996)
Narration: "Daniel Morrell, who ran the iron works below, warned the club for years. They promised repairs, and did almost nothing."
Scene: Down in the valley, Morrell (older stick figure, works manager's coat) points up at the dam from the iron works yard, letter in hand. Cut to the clubhouse porch: club members wave the letter off, one pats the air in a "repairs, yes, yes" gesture, then all turn back to their fishing rods. Nothing is repaired — hold a beat on the untouched, cracked dam.

### Shot 5 — The collapse and the wall of water (frames 997–1341)
Narration: "Then the rains came, ten inches in a single day. At ten minutes past three, the dam collapsed. The wall of water covered fourteen miles in under an hour and smashed into Johnstown."
Scene: Beat 1 — heavy rain streaks over the lake, water rising over the crest. Beat 2 — at the clock beat ("ten minutes past three") the dam bursts open in the middle, the lake pouring through the gap as a white wall. Beat 3 — the wall of water races down the valley carrying trees, a railway car and rooftops, growing as it comes. Beat 4 — it smashes into the edge of Johnstown, first houses lifting and spinning. Fast, loud-feeling motion; this is the energy peak of the Short.

### Shot 6 — The toll (frames 1342–1529)
Narration: "When it fell back, two thousand two hundred and nine people were dead, ninety-nine whole families gone."
Scene: The water drains back through a wrecked street — splintered houses, an upturned railway car, debris everywhere, the valley quiet again. Slow, still camera. Final frame: the broken ends of the dam standing empty in the hills above a subdued town (the memorial image) — no figures celebrating, no motion jokes. Sombre close.

## Notes for the rendering machine
- Geography must stay consistent: lake + dam high, valley + town low, in every wide shot — the vertical 1080x1920 frame is made for this; use it.
- The dam is one continuous set across shots 1–5: same crest, same crack, growing damage only.
- Water is the main "character": lake calm → spilling → bursting → racing wall → gone. Keep its colour/foam style consistent.
- No on-screen text in frames (kit style: no captions; subtitles are added at finish time, not in frames).
