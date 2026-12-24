# CCE-SimpleModSync

Hosting repository for SimpleModSync content used by "The Complete Create Experience" (CCE) modpack.

| File | Purpose | SimpleModSync entry |
|---|---|---|
| `schema.json` | Sync schema (142 mods incl. ccebridge-neoforge + mcef + The Great Outdoors, 2 resource packs, 2 config archives) | schema_file_url |
| `mods/ccebridge-neoforge-1.6.1.jar` | CCE Bridge 1.6.1 (1.6.0 + fixed screen textures/models, correctly anchored in-world UI, desktop with openable Chrome app + taskbar cast toggle, router-gated internet, projector mirrors wired laptop with clipped wall projection, distance fade, continuous aim/zoom config screen and tripod legs) | type `mod`, name `ccebridge-neoforge`, version `1.6.1` |
| `mods/mcef-euXLgkSB.jar` | MCEF 2.1.6-1.21.1 (Chromium Embedded Framework wrapper; downloads its Chromium runtime on first launch) | type `mod`, name `mcef`, version `euXLgkSB` |
| `mods/the-great-outdoors-JkY0yQGn.jar` | The Great Outdoors 1.6 (worldgen/ambience mod; needs GeckoLib) | type `mod`, name `the-great-outdoors`, version `JkY0yQGn` |
| `configs/cce-configs-2026-12-23.zip` | `minecraft/config` files (extracted to `config/`) - fixed FTB Quests (266 quests) + perf configs | type `config`, name `cce-configs`, version `2026-12-23`, directory `config` |
| `controls/cce-controls-2026-12-23.zip` | `options.txt` keybinds/controls (extracted to instance game dir) | type `config`, name `cce-controls`, version `2026-12-23`, directory `` |

Raw schema URL: https://raw.githubusercontent.com/hackkboi2020/CCE-SimpleModSync/main/schema.json

SimpleModSync downloads each mod to `mods/<name>-<version>.jar` (e.g. `ccebridge-neoforge-1.6.1.jar`, `mcef-euXLgkSB.jar`).
IMPORTANT when updating ccebridge: the schema `modify` rules (SimpleModSync built-in, type `remove`, timing `pre-sync`, path `mods`) automatically delete old `ccebridge-neoforge-*.jar` files (1.2.0 through 1.6.0) before syncing, so newer versions do not cause a duplicate-mod error. On SimpleModSync older than 1.4.2 (no `modify` support) delete `mods/ccebridge-neoforge-1.5.0.jar` manually.

MCEF 2.1.6-1.21.1 requires internet on first launch: it downloads its Chromium (JCEF) runtime into `mods/mcef-libraries/` before the game reaches the title screen.
To publish updated configs: upload a new zip with a new version in the filename (e.g. `cce-configs-2026-12-30.zip`),
update the matching `url`/`version` in `schema.json`, and replace `schema.json` here (and in the gist mirror).
