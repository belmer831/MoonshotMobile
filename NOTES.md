# Moonshot remaster: base prototype notes

Playable prototype: https://claude.ai/artifact/58mf15SfFH9jKMqpCq2ihB (source: `index.html` in this folder, one self-contained HTML/canvas/JS file).

## What the research found about the original (Pump Action Games, Steam app 426930, Early Access Dec 21, 2015)
- Pitched as Angry Birds Space x Smash Bros x Scorched Earth: real-time "space artillery" for up to 4 local players (plus networked play listed), Unity, 3D art with 2D play.
- Small solar systems: a central sun, planets/asteroids on set orbits, sometimes an asteroid belt. Levels were described as randomly generated layouts in one preview; the review build had 2 maps, with 4 promised.
- Gravity bends shells and tanks. Tanks drive around planets and thrust off to fly; bombs could be dropped while boosting.
- When a tank is hit, the pilot ejects and floats with limited control; landing on a planet gives a new tank. Pilot kills are worth more.
- Shield: stationary dome that blocks/reflects shots and makes your own shots faster ("Siege"). Charged shot.
- Modes: Deathmatch, Team Deathmatch, Last Man Standing (only pilot deaths cost a life).
- Power-ups: tiered weapon upgrades (homing missiles, laser; duplicate pickup = double shot); timed deflector shield.
- Hazards: shooting the sun fires a force cone to its far side; planet cores can be shot until the planet explodes; periodic supernova kills anyone not behind cover; solar flares, asteroid belts.
- AI bots at Timid / Average / Crackshot.

Sources: Steam store page, KeenGamer review, SideQuesting PAX East 2016 preview.

## In the prototype now
Sun + 3 planets on rails + a moon; summed gravity on everything that flies; tanks stuck to surfaces; boost to launch, thrust and rotate in flight, fuel meter; hold-to-charge shots; reflecting shield that speeds up your shots; pilot eject and re-tank on landing; sun kills; arena boundary; Deathmatch (tank kill 1, pilot kill 2, first to 10) and Last Man Standing (3 lives); 2 keyboard players + gamepads, up to 4; simulation-aiming bots; optional aim guide (T).

## Still missing vs the original
Destructible planets / core hits, sun force-cone and supernova, solar flares, asteroid belts; weapon power-ups (homing missile, laser, double shot); bombs while boosting; Team Deathmatch; multiple / random maps; bot difficulty levels; online play; 3D models, music, voice-over; match options (time limits, lives, power-up toggles); tank-on-tank collisions.
