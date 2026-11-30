# 物编工坊 · ObjForge

Warcraft III 物编数据与 Excel/CSV 双向转换工具。

ObjForge exports Warcraft III object data to editable, styled spreadsheets and rebuilds binary object files after editing.

## 教程视频

[物编工坊使用教程（Bilibili）](https://www.bilibili.com/video/BV1FqxR6oEk1/)

## Features

- Supports `.w3u`, `.w3a`, `.w3t` and `.w3q`.
- Merges inherited SLK/TXT data with object-file overrides.
- Exports complete unit, ability, item and upgrade properties.
- Preserves ability/upgrade levels and ability data channels.
- Create and delete custom objects directly from the spreadsheet using the `operation` column.
- Styled `.xlsx` output with English and Chinese header rows, frozen panes, filters and colour-coded sections.
- `.xlsx` and `.csv` can both be imported back into a new object-data file.
- Lossless round trip when the exported table is not modified.
- Windows GUI built with Tkinter; no third-party Python packages required.

## Requirements

- Windows
- Python 3.8 or later
- The bundled object data in `data/Units`, or matching object editor data from another Warcraft III version

The repository includes the complete `Units` object-data tables extracted from Warcraft III `zhCN-1.27.0` (units, abilities, items, upgrades, destructables and related strings). The full game-data folder and map test fixtures are not included.

## Landing page

The static landing page lives in `site/`. Pushes to `main` deploy it to GitHub Pages through `.github/workflows/deploy-pages.yml`.

```powershell
python -m http.server 4173 --directory site
```

Open <http://localhost:4173/> for a local preview. The deployed site is <https://siborne.top/warcraft-objforge/>.

## Run

```powershell
python .\w3u_gui.py
```

Or double-click:

```text
打开W3U图形面板.bat
```

On first launch:

1. Select the source `.w3u`, `.w3a`, `.w3t` or `.w3q` file.
2. Select the data folder containing files such as `UnitMetaData.slk`, `AbilityMetaData.slk` and `UpgradeMetaData.slk`.
3. Choose an `.xlsx` or `.csv` output path.
4. Export, edit the table, then rebuild a new object-data file.
5. Import the generated file with the corresponding World Editor command.

## Create a custom object

1. Export a complete table.
2. Copy one complete object row.
3. Set `operation` to `new`.
4. Clear `object_index`.
5. Set `object_id` to a new unique four-character ID.
6. Set `base_id` to the original object being inherited.
7. Edit any desired properties and rebuild the object-data file.

Set `operation` to `delete` for an existing object to remove it. Every existing object must keep at least one row or be explicitly marked `delete`.

## Command line

```powershell
python .\w3u_tool.py full-export .\单位.w3u .\单位.xlsx --data .\data\Units
python .\w3u_tool.py apply-full-csv .\单位.w3u .\单位.xlsx .\单位-已修改.w3u --data .\data\Units

python .\w3u_tool.py mod-export .\技能.w3a .\技能.xlsx --data .\data\Units
python .\w3u_tool.py apply-mod-csv .\技能.w3a .\技能.xlsx .\技能-已修改.w3a --data .\data\Units
```

Use `.w3t` for items and `.w3q` for upgrades with the same `mod-export` / `apply-mod-csv` commands.
The bundled `data/Units` contains the complete object-data tables, so unit, ability, item and upgrade workflows work out of the box.

## Notes

- The source object file is never overwritten.
- Keep identifier columns unchanged when editing exported tables.
- Import the rebuilt file through World Editor, then save the map.
- The complete `Units` object-data tables are bundled from Warcraft III `zhCN-1.27.0`. Other game data and map files remain external.

See [W3U工具使用说明.md](W3U工具使用说明.md) for the complete Chinese guide.

## License

Copyright (C) 2026 Siborne.

This project is licensed under the **GNU General Public License v3.0 only** (`GPL-3.0-only`).

Commercial use is allowed. If you distribute the program or a modified version, you must provide the corresponding source code under the same license and retain the copyright and license notices. See [LICENSE](LICENSE).
