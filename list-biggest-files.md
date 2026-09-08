# The `Nth` biggest asset is: `<asset_name>` with size of `X` bytes

This rule lists the `N` biggest files in order. The 1st is the biggest file,
2nd is the 2nd biggest file, and so on.

This is an info message to help finding which file needs more optimization.

This rule is enabled with the `--list-biggest-files` taking exactly one number in bytes.

## Possible solution
It is an information message, no solution needed.

## Rationale
These info messages can help identify which assets could be optimized more,
or surface unusually big files.

## Technical details
This rule checks the size of each asset, and generates a warning
if the size is bigger than the margin.

This rule considered when calculating the total reclaimable space.

Since `asset-lint` `v0.1.1`.