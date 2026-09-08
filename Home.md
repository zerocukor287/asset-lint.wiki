![asset-lint logo](https://github.com/zerocukor287/asset-lint/blob/main/assets/asset-lint.png)

## Welcome to the `asset-lint` wiki!

This is the detailed documentation that can be used as a reference.

This documentation is compatible with  
`asset-lint` version **0.1.1**

# Installation
Head to the
[GitHub releases](https://github.com/zerocukor287/asset-lint/releases)
and download the latest release for you operating system.

After unzipping, you can run the tool.

*In case you are a Rust developer*  
That gives a huge advantage, because (most likely) you already have
the rust toolchain. Install the package via cargo:
```
cargo install asset-lint
```

Alternatively, there is a ready to use
[itch.io](https://chromaticcarrot.itch.io/asset-lint-itchio)
package with premade `asset-lint.toml`, and a script to make life easier.

# Use cases
### 1. Meet itch.io web build's requirements
There are a few requirements listed on
[itch.io website](https://itch.io/docs/creators/html5#zip-file-requirements).  
As of writing:
> HTML5 zip requirements for itch.io:
> 1. The ZIP file should not contain more than 1,000 individual files
>    after extraction.
> 2. The maximum length of a file name including path should not be
>    greater than 240 characters long.
> 3. The size of all the extracted content should not be greater than 500MB.
> 4. The size any single extracted file should not be greater than 200MB.
> 5. The filenames are case sensitive and should be encoded as UTF-8.

The following parameters will list any assets that breaks rule 4:
```bash
asset-lint --assets-path . --max-size 209715200
```

### 2. Check what the player sees in your Unity game
This is a step by step validation after you have a release build.
To extract the packed assets, the following steps use
[AssetRipper](https://github.com/assetripper/assetripper).
1. Copy the release candidate to an arbitrary location
2. Use AssetRipper to extract the assets into a new folder
3. Use `asset-lint` within the previously created folder to find duplicates,
debug binaries, or placeholder assets you didn't mean to publish yet.

### 3. Check what the player sees in your Godot game
This is a step by step validation after you have a release build.
To extract the packed assets, the following steps use
[Godot RE Tools](https://github.com/GDRETools/gdsdecomp).
1. Copy the release candidate to an arbitrary location
2. Use Godot RE Tools to extract the assets into a new folder
3. Use `asset-lint` within the previously created folder to find duplicates,
debug binaries, or placeholder assets you didn't mean to publish yet.

# Arguments
Use `asset-lint --help` to get the list of calling arguments.
For reference, the supported calling arguments listed below.  
**Checks**:
- [`--list-biggest-files <LIST_BIGGEST_FILES>`](./list-biggest-files.md)
Creates info messages mentioning the biggest files along their sizes.
- [`--max-file-count <FILE_COUNT>`](./max-file-count.md)
Creates a single warning if the number of files exceeds `<FILE_COUNT>`.
- [`--max-filename-length <MAX_FILENAME_LENGTH>`](./max-filename-length.md)
Creates a warning for each file whose path is too long.
- [`--max-size <MAX_SIZE>`](./max-size.md)
Creates a warning for every asset that is bigger than the `<MAX_SIZE>`.
- [`--max-total-size <MAX_SIZE>`](./max-total-size.md)
Creates a single warning if the total size of the assets exceeds `<MAX_SIZE>`
- [`--no-duplicates`](./no-duplicates.md)
Creates a warning for every duplicated file pair.
- [`--no-placeholders <PATTERN_1> <PATTERN_N>`](./no-placeholders.md)
Creates a warning if an asset path + file name matches at least one of the patterns. It takes variable number of patters.

**Input/output**:
- `--assets-path <ASSETS_PATH>` Path of the root of the asset folder.
- `--export-asset-list <PATH>` Exports the asset lists, so future runs
are faster. Helpful when refining the checks while having many big assets.
The file should be re-exported if assets are changed.
- `--ignore <PATTERN_1> <PATTERN_N>` Ignores assets from all the checks that
matches at least one of the patterns.
- `--quiet` Don't print the results on the standard output.
Useful for CI integrations.
- `--sarif` Creates [SARIF](https://sarifweb.azurewebsites.net/) format output.

**Misc:**
- `-h` or `--help` prints a short help.
- `-v` or `--version` prints the version info.