# VS ISHOWSPEED — Silent Development Build

A Friday Night Funkin' mod project targeting the **official Android game** and its Polymod-based mod loader.

## Current scope

- Mod title: **VS ISHOWSPEED**
- Version: **0.1.0-dev**
- Audio: **none** (no instrumental, vocals, or sound effects)
- Player: Boyfriend, using the Week 6 reference sheet supplied by the project owner
- Opponent: IShowSpeed, using the custom 2D concept sheet supplied/generated during the project
- Planned content: a VS week, a stage, character animations, and UI portraits

## Important status

This repository is currently a **mod scaffold**, not a finished or playable mod and not an APK. The supplied sprite sheets still need to be converted into clean transparent animation atlases with frame metadata and offsets. Character definitions, stage/level data, and an audio-free chart still need to be implemented and tested in the exact Android game version.

The official game supports Polymod mods. The game itself loads the mod; this repository is not a fork or repackaged copy of the official game.

## Planned asset pipeline

1. Slice the IShowSpeed sheet into idle and sing directions.
2. Extract the correct Boyfriend Week 6 frames from the supplied reference.
3. Clean backgrounds/transparency and normalize frame dimensions.
4. Export Sparrow atlases (PNG + XML) and add character data.
5. Add a silent chart/level and a stage.
6. Validate loading on the official Android build before calling it playable.

## References

- [Official Funkin' modding documentation](https://funkincrew.github.io/funkin-modding-docs/)
- [Polymod basic setup](https://github.com/FunkinCrew/polymod/blob/master/docs/docs/basic-setup.markdown)

## Credits

- Friday Night Funkin' is owned by The Funkin' Crew Inc.
- IShowSpeed is a public figure; this is an unofficial fan project.
- Boyfriend reference artwork is credited in the original sprite-sheet image. Preserve the original artist/ripper credits when distributing extracted assets.
- Do not redistribute the reference sheets or extracted art unless their respective permissions allow it.
