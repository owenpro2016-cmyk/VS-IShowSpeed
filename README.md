# VS ISHOWSPEED — Silent Development Build

Unofficial Friday Night Funkin' fan mod targeting the official game's Polymod mod loader on Android.

## Project status

**Part 1 complete: repository and character-data scaffold.**
- Mod metadata: API compatibility baseline `0.8.0`, mod version `0.1.0`.
- IShowSpeed character definition added at `data/characters/ishowspeed.json`.
- Boyfriend will use the built-in official `bf` character for the first prototype.
- Sprite atlas contract documented in `art/SPRITE_SPEC.md`.
- GitHub Actions validates the JSON metadata and character definition.

**Not playable yet.** The IShowSpeed PNG/XML atlas, a stage, a level, and a chart still need to be added and tested in the exact Android game version. No APK or installable `.fnfmod` has been built.

## Scope

- Opponent: IShowSpeed (custom 2D character).
- Player: Boyfriend (built-in character for prototype; Week 6 reference sheet guides the intended visual style).
- Audio: none in this development stage.
- Planned: one VS week, an arena stage, character animations, UI portraits.

## Development steps

1. Repository, metadata, and character-data scaffold — complete.
2. Prepare and validate the IShowSpeed Sparrow atlas (PNG + XML), then test the character in-game.
3. Add stage and a silent chart/level.
4. Package as a `.fnfmod` and test on the official Android build.

## References

- [Official FNF modding docs — metadata](https://github.com/FunkinCrew/funkin-modding-docs/blob/main/src/01-fundamentals/01-01-the-metadata-file.md)
- [Official FNF modding docs — creating a character](https://github.com/FunkinCrew/funkin-modding-docs/blob/main/src/03-custom-characters/03-02-creating-a-character.md)
- [Official FNF modding docs — custom levels](https://github.com/FunkinCrew/funkin-modding-docs/blob/main/src/02-custom-songs-and-custom-levels/02-03-adding-a-custom-level.md)

## Credits and permissions

Friday Night Funkin' and Boyfriend are the property of The Funkin' Crew Inc. IShowSpeed is a public figure. This is an unofficial fan project. Preserve credits and verify permissions for third-party art before distributing it. The user-provided Boyfriend reference sheet is not copied into this public repository.
