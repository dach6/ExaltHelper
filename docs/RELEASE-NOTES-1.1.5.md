ExaltHelper 1.1.5 updates the launcher and bundled game data for **RotMG Exalt 7.3.0.1.0**, building on Version 1.1.4's `7.3.0.0.0` update and Version 1.1.3's expanded combat tracker and dungeon visit navigation.

Download **ExaltHelper-1.1.5-Release.zip**, extract the entire ZIP to a writable folder, and run **ExaltHelper.exe**. Restart ExaltHelper after updating. Requires Windows, .NET Framework 4.8, and an installed RotMG Exalt client. Keep the assets, data folders, configuration, and DLLs beside the executable.

- Updates the launcher handshake (`ExaltHelper_Data/version.txt`) and compiled `Program.GameVersion` fallback to `7.3.0.1.0`.
- Refreshes bundled game catalogs (`Objects.xml`, `ObjectID.list`), flatbuffer sprite coordinates (`spritesheetf`), character sprite atlas (`characters.png`), and forge properties (`forgeProperties.xml`) from the installed `7.3.0.1.0` client.
- Covers `37,202` unique objects (`+5` added: `Memory Dead Alpha Prismimic`, `Nexus Tiramisu Food Dropper`, `Nexus Tiramisu Skin Dropper`, `Desert Wind Druid`, and `Desert Wind Druid Skin`; `3` changed: `PrC Boss` / `Ancient Worm Mother`, `Memory Alpha Prismimic`, and `Nexus Tiramisu`; `0` removed) and `12,944` items (`+1`).
- Leaves `GroundTypes.xml` (`10,499` grounds), `TileID.list`, `mapObjects.png`, `mods.xml`, `enchantments.xml`, `ID3.list`, and `ExaltHelper_Data/version.dll` unchanged (all 16 referenced IL2CPP exports remain present in `GameAssembly.dll`).

**Source:** ExaltHelper-1.1.5-Source.zip contains this release's source, required build inputs, documentation, and tests. SHA256SUMS.txt provides checksums for both ZIP downloads.

**Validation:** Clean Release build (`dotnet build ExaltHelper.csproj -c Release --no-incremental`) succeeded with `0` errors and `49` existing warnings. Ten offline regression suites (11 runs) passed against the `1.1.5` binary, including `Test-GameAssetBundle.ps1` (`201` assertions against the installed `7.3.0.1.0` game sources), `Test-PackagedAssets.ps1` (`24` assertions plus `-NamesOnly`), `Test-CombatTrackerView.ps1` (`34` assertions), `Test-CombatRunNavigation.ps1` (`45` assertions), `Test-ExpandedCalculator.ps1` (`79` assertions across `1,129` ability modes), `Test-CombatPolicy.ps1` (`118` checks), `Test-Callouts.ps1` (`89` checks), `Test-PlayerRoster.ps1`, `Test-Missions.ps1` (`133` checks), and `Test-LethalStrikeReplay.ps1` (`264` assertions). Live authenticated gameplay and the native hook's runtime mappings remain unverified for `7.3.0.1.0`.

See the [HUD guide](https://github.com/dach6/ExaltHelper/blob/v1.1.5/docs/HUD-GUIDE.md) and [source changes](https://github.com/dach6/ExaltHelper/compare/v1.1.4...v1.1.5).
