# CCE-SimpleModSync

Hosting repository for SimpleModSync content used by "The Complete Create Experience" (CCE) modpack.

| File | Purpose | SimpleModSync entry |
|---|---|---|
| `schema.json` | Sync schema (141 mods incl. ccebridge-neoforge + The Great Outdoors, 2 resource packs, 2 config archives) | schema_file_url |
| `mods/ccebridge-neoforge-1.5.0.jar` | CCE Bridge 1.5.0 (fixes + 26 cross-mod integration recipes + Refurbished QoL: grill burns while on, ceiling fans hurt in 3x3, stove heating glow, computer Chat app w/ notifications, Tic-Tac-Toe, Connect Four, Minesweeper, CCE Tube shared TV channels) | type `mod`, name `ccebridge-neoforge`, version `1.5.0` |
| `mods/the-great-outdoors-JkY0yQGn.jar` | The Great Outdoors 1.6 (worldgen/ambience mod; needs GeckoLib) | type `mod`, name `the-great-outdoors`, version `JkY0yQGn` |
| `configs/cce-configs-2026-12-23.zip` | `minecraft/config` files (extracted to `config/`) - fixed FTB Quests (266 quests) + perf configs | type `config`, name `cce-configs`, version `2026-12-23`, directory `config` |
| `controls/cce-controls-2026-12-23.zip` | `options.txt` keybinds/controls (extracted to instance game dir) | type `config`, name `cce-controls`, version `2026-12-23`, directory `` |

Raw schema URL: https://raw.githubusercontent.com/hackkboi2020/CCE-SimpleModSync/main/schema.json

SimpleModSync downloads each mod to `mods/<name>-<version>.jar` (e.g. `ccebridge-neoforge-1.5.0.jar`).
IMPORTANT when updating ccebridge: SimpleModSync does not delete the old jar, so delete `mods/ccebridge-neoforge-1.4.0.jar` before launching (two ccebridge jars = duplicate mod error).

To publish updated configs: upload a new zip with a new version in the filename (e.g. `cce-configs-2026-12-30.zip`),
update the matching `url`/`version` in `schema.json`, and replace `schema.json` here (and in the gist mirror).
