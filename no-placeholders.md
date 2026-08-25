# Found placeholder asset: "`<asset_name>`"

`<asset_name>` matches at least one of the placeholder texts.

It is enabled with the `--no-placeholders` argument. It expects a list of
regular expression patterns to check against the assets name and path.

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

## Rationale
Relying on strict file naming, this rule can prevent unwanted files to reach the end user.

## Edge cases

## Technical details