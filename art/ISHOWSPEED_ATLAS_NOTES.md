# Part 2 — IShowSpeed pose extraction

## What was prepared

The custom concept sheet was inspected and five full-body poses were isolated as the first animation references:

1. Neutral standing pose → intended `idle`.
2. Pointing/shouting pose → provisional `singLEFT`.
3. Leaning-forward pose → provisional `singDOWN`.
4. Arms-open shouting pose → provisional `singUP`.
5. Leaning/pointing pose → provisional `singRIGHT`.

A rough 5-cell transparent preview atlas was generated locally for layout testing. The source art has a dark textured background, and automatic background removal left edge artifacts. The preview is therefore **not approved as final game art**.

## Repository changes

- `data/characters/ishowspeed.json` now declares FNF's standard animation names and matching Sparrow prefixes.
- `images/characters/ishowspeed.xml` contains a provisional 5-frame coordinate map for a 160×40 test atlas.

## Blocking issue

The matching binary file `images/characters/ishowspeed.png` has **not** been committed. The GitHub connection available for this session can create text files and Git blobs, but does not provide a direct binary-file upload action. Do not treat this character as loadable in-game yet.

The provisional 32×40 frames are also too small for final gameplay. The next pass must:
- clean the background edges by hand or with a proper segmentation pass,
- preserve the full character silhouette and microphone,
- export a larger transparent PNG atlas,
- verify XML frame bounds against the actual PNG,
- capture multiple frames per singing direction for smooth animation.

## Animation honesty

The five source poses are distinct stills, not complete frame sequences. The one-frame direction mappings are placeholders to establish naming and test the loader; they do not create fluid singing animation by themselves.
