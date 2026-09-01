# Too big asset: "`<asset_one>`" size of `X` bytes exceeds `Y` bytes

`<asset_one>` considered too big in file size. `X` is the size of the asset, and `Y` is the upper limit for file size.

This rule is enabled with the `--max-size` taking exactly one number in bytes.

Cheat sheet for sizes:
|File size | byte count|
|---|---|
| 1 Kb | 1024 |
| 64 Kb | 65 536 |
| 256 Kb | 262 144 |
| 1 Mb | 1 048 576 |
| 10 Mb | 10 485 760 |
| 64 Mb | 67 108 864 |
| 128 Mb | 134 217 728 |
| 200 Mb | 209 715 200 |
| 256 Mb | 268 435 456 |
| 500 Mb | 524 288 000 |
| 512 Mb | 536 870 912 |
| 1 Gb | 1 073 741 824 |
| 2 Gb | 2 147 483 648 |
| 4 Gb | 4 294 967 296 |

## Rationale
Some platforms introduce hard limits for file sizes.

> [!WARNING]
Some file systems (e.g. FAT32) only supports files up to 4 GB