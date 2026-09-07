# Found `X` files, but the maximum amount is `Y`. Delete `Z` files to meet the criteria.

There are too many files in the scanned folder.
`asset-lint` found `X` files, but the number of files should be less than `Y`.
`Z` is calculated based on the number of found files, and the number of allowed
files.

This rule is enabled with the `--max-file-count` taking exactly one number as the maximum number of files.

## Possible solution
Merge files together, or remove files to meet the criteria.

Removing not used, or duplicated files are the low hanging solution to this problem.

Some engines support asset packs - single files containing multiple assets. It goes in the name of "asset bundling" or "packaging assets".

When working with drawn 2D animations, prefer using a single "sprite sheet" or
"2D sprite animation" instead of separate image for each frame.

## Step by step use case
Let's imagine we're working on a 2D platformer, with 3 levels.
In total we have 4 folders: `base`, `level_1`, `level_2`, and `level_3`.
The base folder have 40 files, and each level contains 15 files.

The platform we're about to publish limits the upload to only 50 files.
Therefore we crafted the following command:
```
asset-linter --max-file-count 50
```
Running that command will result in 1 warning:
> Found 85 files, but the maximum amount is 50. Delete 35 files to meet the criteria.

One way is to merge some, or all the files into an asset pack, or asset bundle
(terminology depends on the used engine).
Let's try packing the 15 files that makes a level.  
- 15 files in `level_1` -> one single `level_1.pck`
- 15 files in `level_2` -> one single `level_2.pck`
- 15 files in `level_3` -> one single `level_3.pck`

Ultimately we ended up with 43 files: 40 in the `base` folder, and 3 `.pck` files.

>[!NOTE]Trivia
Counter-Strike 2 uses a single `.vpk` or `.vmap` file for a map. [Reference.](https://developer.valvesoftware.com/wiki/Counter-Strike_2/Maps)

## Rationale
Some platforms introduce hard limits for file count.

> [!TIP]
Merging assets that are used together can save disk read operations,
leading to increased runtime performance.

## Technical details
This rule checks the number of entries in the underlying `asset-lint-list.json` file.

Since `asset-lint` `v0.1.1`.