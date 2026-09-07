# Found placeholder asset: "`<asset_name>`"

`<asset_name>` matches at least one of the placeholder texts.

It is enabled with the `--no-placeholders` argument. It expects a list of
regular expression patterns to check against the assets name and path.

Especially useful for finding raw files (e.g `.pds`, `.blend`, `.godot`, `.java`, etc.).
Those are meant to be compiled or baked before reaching the player.

With proper file naming, it can even find assets that should not be leaked.
As an example see the [Step by step use case](#step-by-step-use-case) below.

Cheat sheet for commonly used patters:
| File to catch | Pattern|
|---|---|
| Debug binaries anywhere in the path (starting with lowercase or capital D)| `".*[Dd]ebug.*" ".*dbg.*"`
| Debug symbol files on Windows | `".*.pdb"`
| `.psd` extension at the end of the file| `".*.psd"`
| `.blend` extension at the end of the file| `".*.blend"`
| Placeholder assets (placeholder in the file name or path) | `".*placeholder.*"`
| Placeholder images (only png files) | `".*placeholder.*.png"`
| Anything in the "temp" directory (Windows) | `".*temp\.*"`
| Anything in the "temp" directory (Linux) | `".*temp/.*"`

## Problem description
Placeholder images, or debug binaries should not reach the end user.  
Debug binaries might include debug symbols, that can help with malicious actors reverse engineer the code.
Placeholder images, as the name suggests, meant to be short lived and not final.

## Possible solution
Depends on the type of the file,
either remove it from the shipped product (in case of debug files),
or replace with finished artwork (in case of placeholder).

Renaming the asset also resolves the finding.

## Step by step use case
Imagine working on Half-Life 3 in the Source engine. Every asset related
to that project has somewhere a `hl3` in the asset name.
Then a small bug was fixed in the engine, and needs urgent deployment.

Let's use `asset-lint` to prevent leaking HL3 assets:
```
asset-lint --assets-path ./assets/ --no-placeholders .*hl3.*
```
It will generate the following finding (just as an example):
> Found placeholder asset: "./hl3.exe"

1. Find all places of `hl3.exe` in your project, and (temporary) disable to export or pack it.
2. After baking the project again, validate that the command above doesn't
list any more `hl3` assets.

## Rationale
Relying on strict file naming, this rule can prevent unwanted files to reach the end user.

## Edge cases
Symlinks are not followed, and relative paths are not resolved.

## Technical details
The tool iterates over the file paths as strings, and compares to each
pattern. At the first pattern match, it will generate a warning for
that asset.

Since `asset-lint` `v0.1.0`.