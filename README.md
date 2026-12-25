# VS ISHOWSPEED — Silent Development Build

Unofficial Friday Night Funkin' fan mod targeting the official game's Polymod mod loader on Android.

## Project status

**Part 1 complete:** repository, metadata, and character-data scaffold.

**Part 2 partially complete:** five IShowSpeed poses mapped to standard FNF animation names. Provisional Sparrow XML and extraction notes are committed, but the matching PNG atlas is still missing and the poses need cleanup. IShowSpeed is not yet loadable in-game.

**Part 3 complete as a data prototype:** Boyfriend uses the official built-in `bf` character ID, and a custom `Speed Arena` stage JSON has been added. The stage currently uses solid-color placeholder props, not final stadium artwork. It has not yet been tested inside the Android game.

## Scope

- Opponent: IShowSpeed (custom 2D character, atlas pending).
- Player: Boyfriend (official built-in character for the first prototype; supplied Week 6 sheet is a visual reference only).
- Stage: Speed Arena (solid-color layout prototype).
- Audio: none.
- Planned: one VS week, final arena art, character animations, UI portraits, silent chart.

## Development steps

1. Repository, metadata, and character-data scaffold — complete.
2. Extract Speed poses and define Sparrow frame names — provisional; PNG upload and cleanup pending.
3. Boyfriend integration and Speed Arena stage data — prototype complete; in-game visual validation pending.
4. Add a silent chart/level referencing `speedArena`, `bf`, and `ishowspeed`.
5. Package as a `.fnfmod` and test on the official Android build.

## Key files

- `data/characters/ishowspeed.json` — IShowSpeed character definition scaffold.
- `images/characters/ishowspeed.xml` — provisional frame map; matching PNG is not committed yet.
- `data/stages/speedArena.json` — arena stage layout prototype.
- `art/ISHOWSPEED_ATLAS_NOTES.md` — Part 2 sprite notes.
- `art/BOYFRIEND_STAGE_PLAN.md` — Part 3 decisions and validation notes.

## References

- [Official FNF modding docs — creating a stage](https://funkincrew.github.io/funkin-modding-docs/04-custom-stages/04-01-creating-a-stage.html)
- [Official FNF modding docs — using a stage in a song](https://funkincrew.github.io/funkin-modding-docs/04-custom-stages/04-02-using-a-stage-in-a-song.html)
- [Official FNF modding docs — creating a character](https://funkincrew.github.io/funkin-modding-docs/03-custom-characters/03-02-creating-a-character.html)

## Credits and permissions

Friday Night Funkin' and Boyfriend are the property of The Funkin' Crew Inc. IShowSpeed is a public figure. This is an unofficial fan project. Preserve credits and verify permissions for third-party art before distributing it. The user-provided Boyfriend reference sheet is not copied into this public repository.
