# Engine Flames

A rocket engine's exhaust as burning gas: a blinding white-hot jet that leaves the nozzle, widens, cools out through
yellow into orange tongues, strikes the ground and runs out over it. Worked out bit by bit and drawn as a true
volume, not painted.

![Four flames: lift-off from close by, at dusk, by night, and the climb over the coast](src/EngineFlames/img/engine-flames.jpg)

![A big engine's flame on a test stand, its tongues breaking up as they cool](src/EngineFlames/img/engine-flames-stand.gif)

![The Kerbal X climbing over the coast, the camera going with it, its flames streaming below it](src/EngineFlames/img/engine-flames-climb.gif)

For Kerbal Space Program 1.12.x. **Needs two other mods**, each a separate download, and does nothing without both:
[Keystone](https://github.com/IshiakiZ/ksp-keystone) 0.11 or later ([on SpaceDock](https://spacedock.info/mod/4665/Keystone)) and
[Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) 0.8 or later
([on SpaceDock](https://spacedock.info/mod/4669/Volumetric%20Explosions)), in whose air the flame burns.

## What it does

* **Bright, as a rocket's flame is:** white-hot at the nozzle, then yellow, ending in ragged orange tongues.
* **What burns shows:** kerosene and solid fuel blinding, hydrogen a pale veil with shock diamonds in it, a nuclear
  engine a faint red.
* **The air shapes it:** a narrow column at the pad, wider as the air thins, a clear lobe in a vacuum.
* **A cluster burns as one** (0.8.0): engines side by side, burning the same fuel and pointing the same way, run their
  jets together into one flame as long as one jet as wide as all their mouths, as a Falcon 9's nine do at lift-off;
  boosters set further apart keep flames of their own.
* **It moves as fire does:** it wavers, trails when the ship turns, and is turned by the pad, the ground or another
  craft.
* With or without Waterfall: the game's or Waterfall's flame is hidden while this one burns, and the game's smoke comes
  out where this flame ends, as a real rocket's trail does, not at the nozzle through the fire.
* **Starts and stops as real engines do** (0.5.0): the flame builds as an engine lights (a kerosene engine with its igniter's green flash, a solid motor in a burst), falls back as it stops, flickers as the tanks run dry; a jet's afterburner as a thin flame with a row of shock diamonds; a vacuum engine's bell glowing red-orange through a long burn.
* **RCS puffs** (0.6.0): an RCS thruster's jet as it really looks, gas catching the sun: bright cones seen towards the sun,
  a flash as each pulse begins, faint wisps side on, nothing in a planet's shadow.

![The Kerbal X's kerosene engines lit on the pad, from close by: the flame building and the climb away](src/EngineFlames/img/engine-flames-ignite.gif)

## Install

Copy the `EngineFlames` folder from the download into your KSP's `GameData`, beside `Keystone` and
`VolumetricExplosions`.

## Settings

In the Keystone window (the keystone button on the game's toolbar, or Alt-K; Option-K on a Mac): how bright, long
and wide the flame is, whether it lights what is round it and burns in a vacuum, RCS puffs, and whether the game's own
flames are hidden. With Keystone 0.11.0, seven finer details in its Advanced view (0.7.0): a flame's length at the least
throttle, how unevenly its gas comes out and how far the jet wavers, how long engines take to start and stop, the
igniter's green flash, how fast bells heat and cool, and how strongly the flames light what is round them.
[All of them](https://github.com/IshiakiZ/ksp-engine-flames/wiki/The-long-description#settings).

## Good to know

* Rocket engines and jets' afterburners. Dry jets, ion engines and engines that burn something it does not know keep the flames they had.
  [Flames for other mods' engines](https://github.com/IshiakiZ/ksp-engine-flames/wiki/Other-engines).
* **With Volumetric Explosions 0.13 or later**, on Windows with Direct3D 11, that mod's new simulated air makes the
  engines' smoke (with Rocket Smoke) and the fire of blasts. The flame is still this mod's, drawn by that mod's particle
  engine as before; while it burns, the simulated air draws no engine flame or engine light of its own, so that nothing
  is drawn twice.
* It goes with [Rocket Smoke](https://github.com/IshiakiZ/ksp-rocket-smoke), whose smoke is lit by the fire at the nozzles; the light on ship
  and ground is [Natural Light](https://github.com/IshiakiZ/ksp-natural-light)'s.
* The flame costs less than the flames it hides, where it was measured (0.3.0, on a Mac). Beside Volumetric Explosions
  0.13's simulated air it costs a little more than the game's own flames: a Kerbal X's first 16 s off the pad at 74, 51,
  51 and 44 frames a second (0 to 4, 4 to 8, 8 to 12 and 12 to 16 s) with these flames, 91, 57, 52 and 46 with the
  game's, 0.7 to 2.5 ms a frame (Windows, an RTX 4080 SUPER at 1280 x 720, `high`, the release builds).
* **No re-entry fire:** the game's own re-entry streaks show. This mod's is being made again, and is not in the releases.

## Works on

Windows 11 (Direct3D 11): made and tried there since 0.7.0, this version beside Volumetric Explosions 0.13's simulated
air too; RCS puffs in air on the Mac only. Mac (OpenGL): tried up to 0.6.0, not since. Linux: never run.

**More:** [the long description](https://github.com/IshiakiZ/ksp-engine-flames/wiki/The-long-description) (everything in full, and what
was tried on each system) and the rest of the [wiki](https://github.com/IshiakiZ/ksp-engine-flames/wiki).

## Feedback

Keystone 0.12.0 or later has a **Send feedback** button in its window (at the foot of the list of mods, and **Feedback**
on this mod's page there) that sends a bug, an idea or a question straight to the author's inbox, with the mod's version
and, if you leave it ticked, your setup. Or open an issue here.

## Licence

[CC BY 4.0](LICENSE): use it, change it and pass it on as you like, as long as you credit Ishiaki and link back here.
