# The total size of assets `X` exceeding the limit of `<MAX_SIZE>`. Assets need to be reduced by `Y` MiB

The total size of all assets together exceeds the limit of `<MAX_SIZE>`.
There is not a single file which size is too big,
in general all files together consuming too much space.

This rule is enabled with the `--max-total-size` taking exactly one number in bytes.

Cheat sheet for sizes:
|File size | byte count| \| | File size | byte count|
|---|---|---|---|---|
| 1 MB | 1 048 576 | \| | 500 MB | 524 288 000 |
| 10 MB | 10 485 760 | \| | 512 MB | 536 870 912 |
| 20 MB | 20 971 520 | \| | 1 GB | 1 073 741 824 |
| 50 MB | 52 428 800 | \| | 2 GB | 2 147 483 648 |
| 64 MB | 67 108 864 | \| | 4 GB | 4 294 967 296 |
| 128 MB | 134 217 728 | \|| 10 GB | 10 737 418 240 |
| 200 MB | 209 715 200 | \|| 64 GB | 68 719 476 736 |
| 256 MB | 268 435 456 | \|| 128 GB | 137 438 953 472 |


## Possible solution
Reduce the file size to fit the required margin.

Removing unused or duplicated files is the easiest to start with.

For images, a higher compression level, a different file format,
or reduced resolution could help reaching the target.  
For audio files, higher compression level, a different format,
or reduced length could help reaching the target.  
For models, reducing the vertex/polygon count, merging vertices,
simplifying animation could help reaching the target.

## Rationale
Some platforms introduce hard limits for file sizes.

## Technical details
This rule checks the size of each asset, and generates a warning
if the size is bigger than the margin.

This rule considered when calculating the total reclaimable space.

Since `asset-lint` `v0.1.1`.