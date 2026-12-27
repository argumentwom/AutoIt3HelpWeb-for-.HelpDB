**AutoIt3HelpWeb for .HelpDB — v0.2026.1227.1**

A fast, offline, dark/buuf/light-themed `.HelpDB` help viewer, SciTE `F1` / `Alt+F1` / `Ctrl+F1` drop-in replacement, and per-book translation studio for AutoIt3 (`v3.3.18.0+`).

### Links

- **GitHub Repository**: https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB
- **Distribution Folder (`v0.2026.1227.1`)**: https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/tree/main/AutoIt3HelpWeb_v0.2026.1227.1
- **Offline Translation Packs Folder (`42` languages)**: https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/tree/main/Translations_AutoIt_v3.3.18.0
- **Support Thread**: https://www.autoitscript.com/forum/topic/214038-autoit3helpweb-for-helpdb-support-thread/

### Key Features

- **3 Pre-Built Official `.helpdb` Books Included**:
  - Ready to browse out of the box with `AutoIt3_v3.3.18.0.helpdb`, `SciTE4AutoIt3_v4.4.6.helpdb`, and `Books\Docs\AutoIt3HelpWeb.helpdb` — full FTS5 instant search with no install-time CHM conversion step required.
- **42 Optional Full Offline AutoIt3 v3.3.18.0 Language Packs (`.helpdbtr`)**:
  - Complete offline translations of all `3,813` AutoIt3 v3.3.18.0 pages, TOC entries, and UI strings in **42 languages** (`3.35–3.94 MB` per zip, `150.44 MB` total; + English = **43 total languages**), alongside `136` interface language packs.
  - Drag and drop any `.helpdbtr` pack anywhere onto the viewer window — including directly over the open topic pane — to install and switch immediately, with inline editing, delta sharing, and **Clear User Cache** (moves local overrides safely to the Recycle Bin).
- **1-Click Installer, SciTE Help Engine Switcher & Clean Uninstaller**:
  - `AutoIt3HelpWeb_Scripts(v0.2026.1227.1).zip` extracts cleanly to `Install_AutoIt3HelpWeb.au3` + `files\`.
  - Runs 1-click setup, compiles locally with your AutoIt3 installation, wires SciTE `F1` / `Alt+F1` / `Ctrl+F1` and `.helpdb` associations, and provides a live 2-radio **SciTE Help Engine** switcher (`AutoIt3HelpWeb (.helpdb)` vs `Stock AutoIt Help (.chm)`, also available standalone via `AHWD_SwapHelpHandler.au3`) plus a clean uninstaller that restores prior SciTE hooks.
- **Portable or `Program Files` Ready**:
  - Portable installs keep settings right in `Scripts\AutoIt3HelpWeb.ini`; installs under Windows protected folders (`Program Files`, `Program Files (x86)`, `SystemRoot`) or read-only locations automatically store live user settings in `%LOCALAPPDATA%\AutoIt3HelpWeb\AutoIt3HelpWeb.ini`.
- **Dark / Buuf / Light Themes, Custom Translators & Built-In Docs**:
  - Full Win32 dark-theme desktop dialogs, custom `Translators\` pulldown (`*_Translator.au3` / `.exe`) with 1-click `Edit .ini`, `HelpDB_Editor.au3` showcase script for inspecting and editing `.helpdb` / `.helpdbtr` books, plus complete `QUICKSTART.md`, `ReadMe.md`, `API_CONTRACT.md`, and built-in **AutoIt3HelpWeb Docs**.

### Download & Package

- **Script-Only Package — [AutoIt3HelpWeb_Scripts(v0.2026.1227.1).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/AutoIt3HelpWeb_v0.2026.1227.1/AutoIt3HelpWeb_Scripts%28v0.2026.1227.1%29.zip)** (`14,428,010` bytes / `13.76 MB`, `223` files)
  - Extracts cleanly to `AutoIt3HelpWeb\Install_AutoIt3HelpWeb.au3` + `AutoIt3HelpWeb\files\`. Includes all `.au3` sources, bundled `Scripts\include\` UDFs, icons, `HelpDB_Editor.au3`, starter `Translators\`, `136` UI language packs, and all 3 pre-built `.helpdb` books (`AutoIt3_v3.3.18.0.helpdb`, `SciTE4AutoIt3_v4.4.6.helpdb`, `Books\Docs\AutoIt3HelpWeb.helpdb`).
  - **Note on Compiling**: Pre-compiled `.exe` binaries are not distributed, but everything required to compile `AutoIt3HelpWeb.exe` and `AutoIt3HelpCli.exe` locally with AutoIt (`Aut2Exe`) is included in the zip — `Install_AutoIt3HelpWeb.au3` handles local compilation and setup automatically.
  - SHA-256: `3139EE9EA57B45571668AC72754D5E978BAB77463F4B6C764959184A232B2BF8`

### Optional Offline AutoIt3 v3.3.18.0 Translation Packs (42 Languages, 150.44 MB Total)

Click any language link below for a direct download (or browse the [Translations_AutoIt_v3.3.18.0 folder on GitHub](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/tree/main/Translations_AutoIt_v3.3.18.0)), extract the `.helpdbtr` file, and drag-and-drop it onto the open AutoIt3HelpWeb window (or copy it into your `Translations\` folder). Every zip also includes a localized `HOW_TO_INSTALL.txt`.

| Language | Code | Direct Download | Size |
| :--- | :---: | :--- | ---: |
| Arabic | `ar` | [AutoIt3_v3.3.18.0_Arabic_(ar).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Arabic_%28ar%29.zip) | 3.60 MB |
| Bengali | `bn` | [AutoIt3_v3.3.18.0_Bengali_(bn).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Bengali_%28bn%29.zip) | 3.82 MB |
| Bulgarian | `bg` | [AutoIt3_v3.3.18.0_Bulgarian_(bg).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Bulgarian_%28bg%29.zip) | 3.81 MB |
| Chinese (Simplified) | `zh-hans` | [AutoIt3_v3.3.18.0_Chinese_Simplified_(zh-hans).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Chinese_Simplified_%28zh-hans%29.zip) | 3.45 MB |
| Chinese (Traditional) | `zh-hant` | [AutoIt3_v3.3.18.0_Chinese_Traditional_(zh-hant).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Chinese_Traditional_%28zh-hant%29.zip) | 3.46 MB |
| Croatian | `hr` | [AutoIt3_v3.3.18.0_Croatian_(hr).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Croatian_%28hr%29.zip) | 3.47 MB |
| Czech | `cs` | [AutoIt3_v3.3.18.0_Czech_(cs).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Czech_%28cs%29.zip) | 3.53 MB |
| Danish | `da` | [AutoIt3_v3.3.18.0_Danish_(da).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Danish_%28da%29.zip) | 3.44 MB |
| Dutch | `nl` | [AutoIt3_v3.3.18.0_Dutch_(nl).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Dutch_%28nl%29.zip) | 3.48 MB |
| Esperanto | `eo` | [AutoIt3_v3.3.18.0_Esperanto_(eo).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Esperanto_%28eo%29.zip) | 3.42 MB |
| Estonian | `et` | [AutoIt3_v3.3.18.0_Estonian_(et).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Estonian_%28et%29.zip) | 3.42 MB |
| Finnish | `fi` | [AutoIt3_v3.3.18.0_Finnish_(fi).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Finnish_%28fi%29.zip) | 3.48 MB |
| French | `fr` | [AutoIt3_v3.3.18.0_French_(fr).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_French_%28fr%29.zip) | 3.51 MB |
| German | `de` | [AutoIt3_v3.3.18.0_German_(de).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_German_%28de%29.zip) | 3.55 MB |
| Greek | `el` | [AutoIt3_v3.3.18.0_Greek_(el).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Greek_%28el%29.zip) | 3.94 MB |
| Hebrew | `he` | [AutoIt3_v3.3.18.0_Hebrew_(he).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Hebrew_%28he%29.zip) | 3.52 MB |
| Hindi | `hi` | [AutoIt3_v3.3.18.0_Hindi_(hi).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Hindi_%28hi%29.zip) | 3.84 MB |
| Hungarian | `hu` | [AutoIt3_v3.3.18.0_Hungarian_(hu).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Hungarian_%28hu%29.zip) | 3.59 MB |
| Indonesian | `id` | [AutoIt3_v3.3.18.0_Indonesian_(id).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Indonesian_%28id%29.zip) | 3.35 MB |
| Italian | `it` | [AutoIt3_v3.3.18.0_Italian_(it).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Italian_%28it%29.zip) | 3.45 MB |
| Japanese | `ja` | [AutoIt3_v3.3.18.0_Japanese_(ja).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Japanese_%28ja%29.zip) | 3.60 MB |
| Korean | `ko` | [AutoIt3_v3.3.18.0_Korean_(ko).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Korean_%28ko%29.zip) | 3.51 MB |
| Latin | `la` | [AutoIt3_v3.3.18.0_Latin_(la).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Latin_%28la%29.zip) | 3.43 MB |
| Latvian | `lv` | [AutoIt3_v3.3.18.0_Latvian_(lv).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Latvian_%28lv%29.zip) | 3.49 MB |
| Lithuanian | `lt` | [AutoIt3_v3.3.18.0_Lithuanian_(lt).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Lithuanian_%28lt%29.zip) | 3.52 MB |
| Persian | `fa` | [AutoIt3_v3.3.18.0_Persian_(fa).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Persian_%28fa%29.zip) | 3.68 MB |
| Polish | `pl` | [AutoIt3_v3.3.18.0_Polish_(pl).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Polish_%28pl%29.zip) | 3.54 MB |
| Portuguese (Brazil) | `pt-br` | [AutoIt3_v3.3.18.0_Portuguese_Brazil_(pt-br).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Portuguese_Brazil_%28pt-br%29.zip) | 3.46 MB |
| Romanian | `ro` | [AutoIt3_v3.3.18.0_Romanian_(ro).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Romanian_%28ro%29.zip) | 3.50 MB |
| Russian | `ru` | [AutoIt3_v3.3.18.0_Russian_(ru).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Russian_%28ru%29.zip) | 3.84 MB |
| Sanskrit | `sa` | [AutoIt3_v3.3.18.0_Sanskrit_(sa).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Sanskrit_%28sa%29.zip) | 3.89 MB |
| Serbian | `sr` | [AutoIt3_v3.3.18.0_Serbian_(sr).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Serbian_%28sr%29.zip) | 3.47 MB |
| Slovenian | `sl` | [AutoIt3_v3.3.18.0_Slovenian_(sl).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Slovenian_%28sl%29.zip) | 3.45 MB |
| Spanish | `es` | [AutoIt3_v3.3.18.0_Spanish_(es).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Spanish_%28es%29.zip) | 3.47 MB |
| Swedish | `sv` | [AutoIt3_v3.3.18.0_Swedish_(sv).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Swedish_%28sv%29.zip) | 3.43 MB |
| Tamil | `ta` | [AutoIt3_v3.3.18.0_Tamil_(ta).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Tamil_%28ta%29.zip) | 3.89 MB |
| Telugu | `te` | [AutoIt3_v3.3.18.0_Telugu_(te).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Telugu_%28te%29.zip) | 3.88 MB |
| Thai | `th` | [AutoIt3_v3.3.18.0_Thai_(th).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Thai_%28th%29.zip) | 3.73 MB |
| Turkish | `tr` | [AutoIt3_v3.3.18.0_Turkish_(tr).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Turkish_%28tr%29.zip) | 3.48 MB |
| Ukrainian | `uk` | [AutoIt3_v3.3.18.0_Ukrainian_(uk).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Ukrainian_%28uk%29.zip) | 3.81 MB |
| Urdu | `ur` | [AutoIt3_v3.3.18.0_Urdu_(ur).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Urdu_%28ur%29.zip) | 3.71 MB |
| Vietnamese | `vi` | [AutoIt3_v3.3.18.0_Vietnamese_(vi).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Vietnamese_%28vi%29.zip) | 3.50 MB |

### Quick Start

- **1-Click Install & Local Compile**: Extract `AutoIt3HelpWeb_Scripts(v0.2026.1227.1).zip` and run `Install_AutoIt3HelpWeb.au3` to compile locally with your AutoIt3 installation, wire SciTE `F1` / `Alt+F1` / `Ctrl+F1`, and register `.helpdb` file associations.
- **Manual / Portable Setup**: Copy the contents of `files\` into `<AutoItRoot>\Extras\AutoIt3HelpWeb\` (or any portable folder) and run or compile from there.
- **Documentation & Support**: See the included `QUICKSTART.md` and `ReadMe.md` — or open **AutoIt3HelpWeb Docs** right inside the viewer — for full CLI, configuration, and translation studio reference. Questions and feedback go in the Support Thread: https://www.autoitscript.com/forum/topic/214038-autoit3helpweb-for-helpdb-support-thread/
