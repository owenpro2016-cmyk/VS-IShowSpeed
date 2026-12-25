# VS ISHOWSPEED — Silent Development Build

Unofficial Friday Night Funkin' fan mod targeting the official game's Polymod mod loader on Android.

## Project status

**Part 1 complete:** repository, metadata, and character-data scaffold.

**Part 2 partially complete:** five IShowSpeed poses mapped to standard FNF animation names. Provisional Sparrow XML and extraction notes are committed, but the matching PNG atlas is still missing and the poses need cleanup. IShowSpeed is not yet loadable in-game.

**Part 3 is a data prototype:** Boyfriend uses the official built-in `bf` character ID, and a Speed Arena stage definition is included. The stage has no final art props yet and has not been tested in the Android game.

**Part 4 complete as a chart/level data scaffold:** added the VS ISHOWSPEED week, SUIIIII metadata, and Easy/Normal/Hard chart note data. No audio files were added. The song is not confirmed playable: the game may require an instrumental file even when the chart and metadata exist.

## Scope

- Opponent: IShowSpeed (custom 2D character, atlas pending).
- Player: Boyfriend (official built-in character for the first prototype).
- Stage: Speed Arena (empty-prop layout prototype).
- Song: SUIIIII (chart data only).
- Audio: none.
- Planned: final character atlases, arena artwork, UI portraits, and Android validation.

## Key files

- `data/characters/ishowspeed.json` — IShowSpeed character definition scaffold.
- `images/characters/ishowspeed.xml` — provisional frame map; matching PNG is not committed yet.
- `data/stages/speedArena.json` — arena stage layout prototype.
- `data/levels/vs-ishowspeed.json` — VS ISHOWSPEED week definition.
- `data/songs/suiiiii/suiiiii-metadata.json` — song and character/stage metadata.
- `data/songs/suiiiii/suiiiii-chart.json` — note chart for Easy, Normal, and Hard.
- `art/ISHOWSPEED_ATLAS_NOTES.md` — Part 2 sprite notes.
- `art/BOYFRIEND_STAGE_PLAN.md` — Part 3 decisions and validation notes.

## Development steps

1. Repository, metadata, and character-data scaffold — complete.
2. Extract Speed poses and define Sparrow frame names — provisional; PNG upload and cleanup pending.
3. Boyfriend integration and Speed Arena stage data — prototype; in-game validation pending.
4. VS week, song metadata, and silent chart data — complete as data scaffold; audio-free runtime loading unverified.
5. Package as a `.fnfmod` and test on the official Android build.

## Validation

GitHub Actions checks that the JSON files parse and that the week, stage, character IDs, and chart difficulties are linked consistently. Passing JSON checks does not prove that the game loads the assets or plays the song.

## References

- [Official FNF modding documentation](https://funkincrew.github.io/funkin-modding-docs/)
- [Official game asset examples](https://github.com/FunkinCrew/funkin.assets)

## Credits and permissions

Friday Night Funkin' and Boyfriend are the property of The Funkin' Crew Inc. IShowSpeed is a public figure. This is an unofficial fan project. Preserve credits and verify permissions for third-party art before distributing it. The user-provided Boyfriend reference sheet is not copied into this public repository.
