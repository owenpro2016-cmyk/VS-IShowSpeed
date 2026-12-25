# VS ISHOWSPEED — Silent Development Build

Unofficial Friday Night Funkin' fan mod targeting the official game's Polymod mod loader on Android.

## Project status

**Part 1 complete:** repository, metadata, and character-data scaffold.

**Part 2 partially complete:** five IShowSpeed poses were mapped to the standard FNF animation names. A provisional Sparrow XML frame map and extraction notes were committed. The corresponding PNG atlas is not in the repository yet, and the extracted frames need better cleanup and higher resolution. This is not yet a loadable character.

## Scope

- Opponent: IShowSpeed (custom 2D character).
- Player: Boyfriend (built-in official character for the first prototype; supplied Week 6 sheet is the visual reference).
- Audio: none in this development stage.
- Planned: one VS week, an arena stage, character animations, UI portraits.

## Development steps

1. Repository, metadata, and character-data scaffold — complete.
2. Extract Speed poses and define Sparrow frame names — provisional; PNG upload and cleanup still blocked.
3. Add a stage and a silent chart/level.
4. Package as a `.fnfmod` and test on the official Android build.

## Asset notes

See [Part 2 atlas notes](art/ISHOWSPEED_ATLAS_NOTES.md) for exact pose mapping, current limitations, and remaining cleanup. The XML file is provisional and must be checked against the final PNG before use.

## References

- [Official FNF modding docs — character assets](https://funkincrew.github.io/funkin-modding-docs/03-custom-characters/03-01-character-assets.html)
- [Official FNF modding docs — creating a character](https://funkincrew.github.io/funkin-modding-docs/03-custom-characters/03-02-creating-a-character.html)
- [Official FNF modding docs — metadata](https://github.com/FunkinCrew/funkin-modding-docs/blob/main/src/01-fundamentals/01-01-the-metadata-file.md)

## Credits and permissions

Friday Night Funkin' and Boyfriend are the property of The Funkin' Crew Inc. IShowSpeed is a public figure. This is an unofficial fan project. Preserve credits and verify permissions for third-party art before distributing it. The user-provided Boyfriend reference sheet is not copied into this public repository.
