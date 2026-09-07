# Duplicated assets: "`<asset_one>`" and "`<asset_two>`"

`<asset_one>` and `<asset_two>` have the same binary content.
If those assets are interchangeable, consider using only one of those to reduce the size of the shipped binary.

This rule is enabled by passing the `--no-duplicates` argument. It has no corresponding settings.

## Possible solution
Replace all usages of one of the duplicates and then remove it from the project.

## Step by step use case
Imagine that `assets/icon.png` and `assets/logo.png` is the same.  
Call asset linter with the following parameters to reveal the duplicates:
```
asset-lint --assets-path ./assets/ --no-duplicates
```
It will generate the following finding:
> Duplicated assets: "assets/icon.png" and "assets/logo.png"

1. Decide to use `assets/logo.png` instead of `assets/icon.png`
2. Find and replace all usage of `assets/icon.png` in your project, and replace it with `assets/logo.png`
3. _Sanity check_ (optional): after the replace, there are no usage of `assets/icon.png`
4. Remove `assets/icon.png` from the project, or delete it from disk

## Rationale
Both of the assets have the exact same binary content. Every place where `<asset_one>` is used, could be replaced with `<asset_two>` or vice versa.
Therefore unnecessary to have two copies of the same asset.
Delivering the same asset twice increases installation time, increases loading times, and in some cases degrade runtime performance.

> [!TIP]
With the current memory prices, players would appreciate smaller games with the same performance.

## Edge cases
Technically, if there are two empty files (exactly 0 byte filesize), then they would be duplicates too.  
The better question: why are there empty files?

## Technical details
This rule works based on the hash generated from the file content (using the [blake3](https://crates.io/crates/blake3) algorithm).
It compares those hashes against each other.
It lists each duplicate pair once.

This rule considered when calculating the total reclaimable space.

Since `asset-lint` `v0.1.0`.