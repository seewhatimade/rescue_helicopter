# Rescue Helicopter

A small browser game I built for my four-year-old daughter. You fly a
helicopter into disaster zones, lower a rescue cage to pick people up, and
ferry them back to a hospital where an ambulance takes over.

https://seewhatimade.github.io/rescue_helicopter/

## Playing it

Open `rescue_helicopter.html` in any modern browser. No build step, no
server, nothing to install.

## Controls

Keyboard:

* Arrow keys or WASD: fly the helicopter
* Space: lower or raise the cage. The helicopter is locked in place while
  the cage is extended; wind it back up before flying off
* X: drop a passenger on the surface below the cage. Only works outside
  the safety zone
* M: toggle background music
* Shift + D, then 1, 2 or 3: jump straight to a level (developer shortcut)

Touch (shown on phones and small tablets):

* Virtual D-pad on the left
* CAGE and OUT buttons on the right

## What you do

There are three levels and they cycle.

**Volcano Valley.** Lava begins at the peaks, flows down the slopes, then
spreads along the ground. Big eruptions throw flaming rocks into the air
and shake the screen.

**Twister Town.** Tornadoes form in place over a few seconds, then start
sweeping back and forth across their territory. Wind gusts push the
helicopter sideways, lightning flashes overhead, and the funnels
occasionally hurl wooden planks at you.

**Flood Plains.** A dam holds the water in on one side and a hill blocks
it on the other. The dam slowly cracks open as the level progresses.
Logs and barrels drift on the surface. People stand on rooftops, hills,
and the dam itself.

Picking people up: lower the cage near them and they walk in. Fly back to
the hospital, lower the cage on the helipad, and they walk to the
ambulance. Alternatively, drop them anywhere safe outside the safety zone
with X and the ambulance will drive over to collect them. The ambulance
cannot drive through volcanoes, dams, hills, flood water, or active
tornadoes, so pick a sensible spot.

One random person per level is a VIP, marked with a gold crown. They are
worth 500 points instead of 100.

Power-ups appear in the sky from time to time. Fly through them to grab
them: hearts restore lost health, lightning bolts give a short speed
boost.

You start each level with five hearts. You lose one when someone dies,
when a hazard hits the helicopter, or when the helicopter crashes into a
building or volcano. Run out and the level ends; run out across all
levels and you start over from level one.

## Files

```
rescue_heli/
  rescue_helicopter.html    the entire game, in one file
  LICENSE.md                license and asset notes
  README.md                 this file
```

## Audio

Every sound effect and the background music are generated at runtime by
the Web Audio API. There are no audio files. The music is a sixteen-step
chord loop (I, vi, IV, V in C major) at 110 BPM with a triangle bass, a
square melody and a sine kick.

## License

MIT. See `LICENSE.md` for the full text and notes on the procedurally
generated assets.
