# LoomVibe GitHub Pages site

This branch hosts the LoomVibe launcher page and the compiled firmware files:

- `index.html` — launcher/instructions
- `loomvibe.wasm` / `loomvibe.zip` — the built LoomVibe v2.0 firmware (built from `main` at `loomvibe/`)

LoomVibe 2.0 adds a 2 s neon woven patch-cable splash screen, rearranged ARP pages with a
mode-linked piano-roll preview, engine-coloured envelope graphs, cross-track LFO routing
(LFO > LFO 2 > TRACK) and a tempo-linked SOUND oscilloscope whose traces recede/fade one
1/16 note per step at the current BPM (smoothly gliding between ticks). Tempo now goes down
to 12 BPM (12–240). State v8 (8144 B) loads v7–v2 saves.

The VIBE FM emulator/Playground itself is not hosted here: its licence does not allow redistribution or hosting.
The page links to the official VIBE FM Playground and explains how to drop `loomvibe.wasm` onto it.
