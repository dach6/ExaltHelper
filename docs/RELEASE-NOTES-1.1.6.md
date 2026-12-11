ExaltHelper 1.1.6 updates the launcher version and verified asset manifest for **RotMG Exalt 7.3.0.2.0**, building on Version 1.1.5's `7.3.0.1.0` update and Version 1.1.3's expanded combat tracker and dungeon visit navigation.

Download **ExaltHelper-1.1.6-Release.zip**, extract the entire ZIP to a writable folder, and run **ExaltHelper.exe**. Restart ExaltHelper after updating. Requires Windows, .NET Framework 4.8, and an installed RotMG Exalt client. Keep the assets, data folders, configuration, and DLLs beside the executable.

- Updates the launcher handshake (`ExaltHelper_Data/version.txt`) and compiled `Program.GameVersion` fallback to `7.3.0.2.0`.
- Re-extracted all 257 XML, sprite atlas, and flatbuffer files from the installed `7.3.0.2.0` client and recorded the new source fingerprints (`resources.assets`, `global-metadata.dat` marker at byte offset `11286306`, and `GameAssembly.dll`) in `assets/game-assets.json`.
- `7.3.0.2.0` is a client binary and metadata update with zero XML, sprite, or flatbuffer asset changes compared with `7.3.0.1.0` (`37,202` unique objects, `12,944` items, `10,499` ground definitions).
- Retains `ID3.list` and `ExaltHelper_Data/version.dll` unchanged (all 16 referenced IL2CPP exports remain present in `GameAssembly.dll`).

**Source:** ExaltHelper-1.1.6-Source.zip contains this release's source, required build inputs, documentation, and tests. SHA256SUMS.txt provides checksums for both ZIP downloads.

**Validation:** Clean Release build (`dotnet build ExaltHelper.csproj -c Release --no-incremental`) succeeded with `0` errors and `49` existing warnings. Ten offline regression suites (11 runs) passed against the `1.1.6` binary, including `Test-GameAssetBundle.ps1` (`201` assertions against the installed `7.3.0.2.0` game sources), `Test-PackagedAssets.ps1` (`24` assertions plus `-NamesOnly`), `Test-CombatTrackerView.ps1` (`34` assertions), `Test-CombatRunNavigation.ps1` (`45` assertions), `Test-ExpandedCalculator.ps1` (`79` assertions across `1,129` ability modes), `Test-CombatPolicy.ps1` (`118` checks), `Test-Callouts.ps1` (`89` checks), `Test-PlayerRoster.ps1`, `Test-Missions.ps1` (`133` checks), and `Test-LethalStrikeReplay.ps1` (`264` assertions). Live authenticated gameplay and the native hook's runtime mappings remain unverified for `7.3.0.2.0`.

See the [HUD guide](https://github.com/dach6/ExaltHelper/blob/v1.1.6/docs/HUD-GUIDE.md) and [source changes](https://github.com/dach6/ExaltHelper/compare/v1.1.5...v1.1.6).
