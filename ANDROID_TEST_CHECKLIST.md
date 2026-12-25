# Part 5 — Android validation checklist

## Packaging result

The GitHub Actions workflow `.github/workflows/package-mod.yml` creates a ZIP source package as a workflow artifact. It is **not an APK** and it is **not yet certified as a loadable mod**.

The package workflow checks JSON syntax and checks whether the IShowSpeed atlas files exist. At the current repository state, the PNG atlas is missing, so the package is expected to be marked source-only.

## Before an Android playtest

- [ ] Confirm the exact official FNF Android version/build.
- [ ] Complete `images/characters/ishowspeed.png` and validate it against the XML atlas.
- [ ] Verify the character JSON and Sparrow prefixes against the target build's schema.
- [ ] Verify the stage JSON and stage asset references in-game.
- [ ] Verify the level and song metadata load in the target build.
- [ ] Determine whether the target build permits a chart without instrumental audio. If not, the project cannot be called playable while audio is intentionally omitted.
- [ ] Install the extracted mod folder using the official game's documented Android mod path / mod manager for that exact release.
- [ ] Test menu entry, week selection, stage loading, character rendering, chart entry, and returning to menu.
- [ ] Record any crash log or missing-asset message and fix it before release.

## Important distinctions

- A GitHub Actions green check means the automated checks passed; it does not mean the game loaded the mod.
- A ZIP source artifact is not an Android APK.
- This repository does not contain or redistribute the official game APK.
- No installable release should be advertised until the atlas, level, stage, and Android runtime checks pass.
