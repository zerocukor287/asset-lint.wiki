# Asset path is too long, `X` exceeds the maximum of `Y` for asset: `<asset_name>

`<asset_name>` is buried too deep in the folder structure, or having too
long name.

This rule is enabled with the `--max-filename-length` parameter and taking exactly one number as the maximum number of characters of the path.

## Possible solution
Make the folder structure shallow, or rename the asset.

## Rationale
Some platforms and operating systems introduce hard limits for file path lengths.

> [!NOTE]
Windows has a max path length limit of 260 characters.
And the default steam folder takes about 45 characters.
That leaves only 215 characters for your game asset paths.

## Technical details
This rule checks the length of the path in the `asset-lint-list.json`.

Since `asset-lint` `v0.1.1`.