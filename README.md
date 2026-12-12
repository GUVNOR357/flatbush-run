# Flatbush Run

A free focus-training game for the browser. You're a runner in a red hoodie on a Brooklyn street at night: steer with one thumb to grab subway tokens and dodge construction barriers, and with the other thumb press TAP only when your drone flies across. Decoy drones should be left alone. Difficulty adapts after every run across 30 levels.

Built on the engine of [Attention Bay](https://github.com/GUVNOR357/attention-bay) (Beta Test version), with the same levels, scoring and rules.

> Flatbush Run is a free practice tool, not a medical treatment, and it has not been clinically tested.

## How to play

Each session is five 1-minute runs.

- **Steer (left thumb):** stay on the road and follow the lines of gold subway tokens. Each token is +10, and collecting a whole line adds +30.
- **Tap (right thumb):** before each run you're shown your drone, such as a teal triangle. Press TAP only while yours is on screen.
- **Hold back:** let decoy drones fly by. Ignoring a decoy earns +10.
- **Avoid barriers:** construction barriers cost 30 points and break your streak.
- **Power-ups (rare):** shields block one mistake. Slow time slows drones for 5 seconds.
- **Drone switches:** when the streetlights flash and a horn beeps, your target drone has changed.
- **Listening runs:** runs 3 and 5 are about sound. Every drone looks the same and honks as it appears. Tap only on the high horn. With sound off, these become normal runs.

## Controls

- **Phone:** drag the strip at the bottom left to steer and press TAP at the bottom right, or switch to tilt steering in Settings.
- **Keyboard:** ← → (or A / D) to steer, Space to tap, P or Esc to pause.

Progress is saved in your browser's local storage on the device you play on.

## Run it locally

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. There's no build step; three.js r128 loads from cdnjs.

## Publish with GitHub Pages

Settings → Pages → Deploy from a branch → `main`, `/ (root)`. The game is then live at `https://guvnor357.github.io/flatbush-run/`.
