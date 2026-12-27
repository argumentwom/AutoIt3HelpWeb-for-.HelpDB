**AutoIt3HelpWeb for .HelpDB — v0.2026.1227.1**

A fast, offline, dark/buuf/light-themed `.HelpDB` help viewer, SciTE `F1` / `Alt+F1` / `Ctrl+F1` drop-in replacement, and per-book translation studio for AutoIt3 (`v3.3.18.0+`).

### Links

- **GitHub Repository**: https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB
- **Offline Translation Packs Folder (`42` languages)**: https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/tree/main/Translations_AutoIt_v3.3.18.0
- **Support Thread**: https://www.autoitscript.com/forum/topic/214038-autoit3helpweb-for-helpdb-support-thread/

### What's New Since v0.2026.1224.10

- **3 Pre-Built Official `.helpdb` Books Included**:
  - The package now ships ready to browse out of the box with `AutoIt3_v3.3.18.0.helpdb`, `SciTE4AutoIt3_v4.4.6.helpdb`, and `Books\Docs\AutoIt3HelpWeb.helpdb` — no install-time CHM conversion step needed.
- **42 Optional Full Offline AutoIt3 v3.3.18.0 Language Packs (`.helpdbtr`)**:
  - Complete offline translations of all `3,813` AutoIt3 v3.3.18.0 pages, TOC entries, and UI strings in **42 languages** (+ English = **43 total languages**), alongside `136` interface language packs.
  - Drag and drop any `.helpdbtr` pack anywhere onto the viewer window — including directly over the open topic pane — to install and switch immediately, backed by fast streaming uploads (`O(N)` temp-file staging) and a **Clear User Cache** option in Manage Translations (safely moving local overrides to the Recycle Bin).
- **52.7% Smaller Release Archives (`PLAIN-CRC` + Standard DEFLATE)**:
  - Default `.helpdb` and `.helpdbtr` builds now use `PLAIN-CRC` (`4K` pages, full FTS5 search intact, transparent read compatibility with `LZNT1-CRC` and legacy books) with standard RFC-1951 DEFLATE `.zip` packaging — cutting the 42 language packs from `339.68 MB` down to **`150.44 MB`** (`3.35–3.94 MB` per language) and significantly shrinking the main release zip.
- **Unified Settings for `Program Files` & Read-Only Installs**:
  - Installs located under Windows protected folders (`Program Files`, `Program Files (x86)`, `SystemRoot`) or read-only directories automatically seed and save live user settings in `%LOCALAPPDATA%\AutoIt3HelpWeb\AutoIt3HelpWeb.ini` (regardless of UAC elevation), while portable installs continue saving locally in `Scripts\AutoIt3HelpWeb.ini`.
- **Cleaner Scripts Zip, 2-State Installer, SciTE Help Engine Switcher & 2-Choice Uninstaller**:
  - **2-Item Scripts Zip Root**: `AutoIt3HelpWeb_Scripts(v0.2026.1227.1).zip` extracts cleanly to `Install_AutoIt3HelpWeb.au3` + `files\`.
  - **2-State Installer & SciTE Help Engine Switcher**: Fresh installs take one click; installed systems expose a live 2-radio **SciTE Help Engine** switcher (`AutoIt3HelpWeb (.helpdb)` vs `Stock AutoIt Help (.chm)`), also available standalone via `AHWD_SwapHelpHandler.au3`.
  - **2-Choice Uninstaller & Prior-Version Migration**: Automatically detects and cleanly migrates or reverts older `SciTEUser.properties` hooks, Dual-SciTE `au3.properties` hooks, and `.helpdb` Explorer associations, with seamless window handoffs and persistent `TopMost` visibility.
  - **Fail-Closed CLI**: Unknown flags or missing arguments exit cleanly with code `2` before touching disk, SciTE, or the registry.
- **Desktop GUI, Web UI, Editor Showcase & Revised Built-in Docs**:
  - Upgraded 6-size (`16–256px`) window and taskbar icons with dedicated `AppUserModelID`.
  - Fixed dark-mode `ComboBox` dropdown hover contrast and dark scrollbars (`LyGUIDarkTheme 3.4.7`), replaced hover-triggered dropdown changes with event-driven commit-only selection (no focus snap-back), reclaimed Settings label width so controls render unclipped, and added a dedicated `Translators\` pulldown (`*_Translator.au3` / `.exe`) with 1-click `Edit .ini`.
  - Clicking anywhere inside the open topic pane now immediately dismisses open translation, language, and theme popovers; removing a language pack or clearing cache updates the topbar immediately.
  - Ships `HelpDB_Editor.au3` showcase script for inspecting and editing `.helpdb` / `.helpdbtr` books, plus updated `QUICKSTART.md`, `ReadMe.md`, `API_CONTRACT.md`, and rebuilt `Books\Docs\AutoIt3HelpWeb.helpdb`.

### Download & Package

- **Script-Only Package — `AutoIt3HelpWeb_Scripts(v0.2026.1227.1).zip`** (`14,428,010` bytes / `13.76 MB`, `223` files)
  - Download from GitHub: https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB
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
