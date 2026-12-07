# Starfall Strike

Space shooter mini game for Cloud9 x JetBrains: Sky's The Limit, Category 3
(Event Mini Game). One session lasts up to 75 seconds. Mouse only. Built to replace
Skyline Flick as the Devpost submission game.

## How to run

Open `index.html` in any desktop browser. No build step, no install step, no
network needed. Everything (art, music, sound effects) is inside this one
file. A static server works too:

```
python3 -m http.server 8901
```

Then open http://localhost:8901/index.html

## How to play

- Move the mouse to fly the ship. Lasers fire automatically.
- Guide the beams into the void spiders. Spiders shoot back, and they shoot
  more often in later waves.
- Catch golden stars to level up the laser: 1 beam, then 2, 3, 3 heavy, 5
  heavy. Stars appear about every 13 seconds.
- Chain kills without getting hit to raise the combo multiplier (up to x3).
- At 55 seconds the Void Octopus boss arrives. Kill it for a 2000 point bonus:
  a short victory celebration (explosion, two bonus stars) follows, then the
  score screen appears. No waiting out the timer in an empty sky.
- 3 hearts. Getting hit costs one heart and breaks the combo. At 0 hearts the
  run ends early. At 0 seconds the score screen appears either way.
- Score screen shows rank (Rookie Pilot, Skilled Ace, Star Commander, Legend
  of the Void), kills, laser level, accuracy, boss status, and best score.
  PLAY AGAIN resets everything cleanly for the next player at the booth.

## The ship

A Su-35 inspired space fighter, redrawn from scratch as canvas vector art:
swept delta wings, canards, canted twin tails, bubble canopy, glowing twin
engines. Not a copy of any existing artwork.

## Audio

All audio is synthesized live with WebAudio, no audio files.

- Music: a step sequencer (Am F C G progression) with pad, bass, arpeggio,
  and hats. It gets denser and faster as the waves rise, and peaks at the
  boss (132 BPM).
- Sound effects: laser zap, spider explosion, player hit, power-up chime,
  boss hit tick, boss death, UI click, boss horn.
- Dynamic mix: music and SFX gains follow the game state. The music ducks
  briefly when the player is hit, rises for the boss while SFX pull back a
  little, and stays quiet on the title screen.

## Files

- `index.html`: the whole game (HTML, CSS, JS inline).
- `README.md`: this file.
- `QA-REPORT.md`: headless playtest evidence and audit notes.
- `space-shooter-trailer.mp4`: trailer recorded from real gameplay.
- `qa/`: test scripts output and frame audit samples (kept with the project).
