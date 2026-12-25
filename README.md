# VS ISHOWSPEED — Silent Development Build

Unofficial Friday Night Funkin' fan mod targeting the official game's mod system on Android.

## Project status

**Part 1:** repository, metadata, and character-data scaffold — complete.

**Part 2:** IShowSpeed pose mapping and provisional XML — incomplete. The matching PNG atlas is missing, so Speed cannot render yet.

**Part 3:** Boyfriend integration uses the built-in `bf` character ID. Speed Arena stage data exists as a prototype and has not been runtime-tested.

**Part 4:** VS week, SUIIIII metadata, and Easy/Normal/Hard chart data exist. No audio files are included. Audio-free song loading is unverified and may not be supported by the target build.

**Part 5:** GitHub Actions source-packaging workflow and Android test checklist added. This creates a source ZIP artifact, **not an APK** and not a verified playable mod.

## Contents

- `data/characters/ishowspeed.json` — IShowSpeed character definition scaffold.
- `images/characters/ishowspeed.xml` — provisional frame map; matching PNG is missing.
- `data/stages/speedArena.json` — Speed Arena stage prototype.
- `data/levels/vs-ishowspeed.json` — VS week definition.
- `data/songs/suiiiii/` — song metadata and chart-only data.
- `.github/workflows/validate-mod.yml` — JSON/link validation.
- `.github/workflows/package-mod.yml` — creates a source ZIP workflow artifact.
- `ANDROID_TEST_CHECKLIST.md` — manual Android validation steps.

## Packaging

GitHub Actions runs the source packaging workflow on pushes to `main`, on version tags, or manually via workflow dispatch. Download the artifact from the Actions run page.

The package is currently expected to be **source-only** because the IShowSpeed PNG atlas has not been added. A source ZIP is not an installable APK or proof of in-game compatibility.

## Remaining release blockers

1. Add a clean transparent IShowSpeed Sparrow PNG atlas and validate it against the XML.
2. Verify all character, stage, level, and chart schemas against the exact official Android build.
3. Confirm whether a song can load without an instrumental audio file.
4. Perform an actual Android install and gameplay test.
5. Only then decide whether an APK is necessary or whether the official mod loader can load the mod folder.

## References

- [Official FNF modding documentation](https://funkincrew.github.io/funkin-modding-docs/)
- [Official game assets](https://github.com/FunkinCrew/funkin.assets)

## Credits and permissions

Friday Night Funkin' and Boyfriend are the property of The Funkin' Crew Inc. IShowSpeed is a public figure. This is an unofficial fan project. Preserve credits and verify permissions for third-party art before distributing it. The user-provided Boyfriend reference sheet is not copied into this public repository.
