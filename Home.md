![asset-lint logo](https://github.com/zerocukor287/asset-lint/blob/main/assets/asset-lint.png)

## Welcome to the `asset-lint` wiki!

This is the detailed documentation that can be used as a reference.

This documentation is compatible with  
`asset-lint` version **0.1.1**

## Use cases
### Meet itch.io web build's requirements
There are a few requirements listed on [itch.io website](https://itch.io/docs/creators/html5#zip-file-requirements).  
As of writing:
> HTML5 zip requirements for itch.io:
> 1. The ZIP file should not contain more than 1,000 individual files after extraction.
> 2. The maximum length of a file name including path should not be greater than 240 characters long.
> 3. The size of all the extracted content should not be greater than 500MB.
> 4. The size any single extracted file should not be greater than 200MB.
> 5. The filenames are case sensitive and should be encoded as UTF-8.

The following parameters will list any assets that breaks rule 3:
```bash
asset-lint --assets-path . --max-size 209715200
```

### Check what the player sees in your Unity game
This is a step by step validation after you have a release build.
To extract the packed assets, the following steps use [AssetRipper](https://github.com/assetripper/assetripper).
1. Copy the release candidate to an arbitrary location
2. Use AssetRipper to extract the assets into a new folder
3. Use `asset-lint` within the previously created folder to find duplicates, debug binaries, or placeholder assets you didn't mean to publish yet.

### Check what the player sees in your Godot game
This is a step by step validation after you have a release build.
To extract the packed assets, the following steps use [Godot RE Tools](https://github.com/GDRETools/gdsdecomp).
1. Copy the release candidate to an arbitrary location
2. Use Godot RE Tools to extract the assets into a new folder
3. Use `asset-lint` within the previously created folder to find duplicates, debug binaries, or placeholder assets you didn't mean to publish yet.

## Arguments
Use `asset-lint --help` to get the list of calling arguments.
For reference, the supported calling arguments listed here:
- `--assets-path <ASSETS_PATH>` Path of the root of the asset folder.
- `--export-asset-list <PATH>` Exports the asset lists, so future runs are faster. Helpful when refining the checks while having managing many big assets. The file should be re-exported if assets are changed.
- `--list-biggest-files <LIST_BIGGEST_FILES>` Creates info messages mentioning the biggest files along their sizes. More info at [list-biggest-files]
- `--max-file-count <FILE_COUNT>` Creates a single warning if the number of files exceeds `<FILE_COUNT>`. More info at [max-file-count](./max-file-count.md)
- `--max-filename-length <MAX_FILENAME_LENGTH>` Creates a warning for each file whose path is too long. More info at []()
- `--max-size <MAX_SIZE>` Creates a warning for every asset that is bigger than the `<MAX_SIZE>`. More information at [max-size](./max-size.md).
- `--max-total-size <MAX_SIZE>` Creates a single warning if the total size
of the assets exceeds `<MAX_SIZE>`. More information at [max total size](./max-total-size.md)
- `--no-duplicates` Creates a warning for every duplicated file pair. More info at [no-duplicates](./no-duplicates.md)
- `--no-placeholders <PATTERN_1> <PATTERN_N>` Creates a warning if an asset path + file name matches at least one of the patterns. It takes variable number of patters. More information at [no-placeholders](./no-placeholders.md)
- `--quiet` Don't print the results on the standard output. Useful for CI integrations.
- `--sarif` Creates [SARIF](https://sarifweb.azurewebsites.net/) format output.
- `-h` or `--help` prints a short help.
- `-v` or `--version` prints the version info.