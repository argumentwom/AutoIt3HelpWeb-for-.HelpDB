# AutoIt3HelpWeb for .HelpDB — v0.2026.1230.3

A fast, offline, dark/buuf/light-themed .HelpDB help viewer, SciTE F1 / Alt+F1 / Ctrl+F1 drop-in replacement, and per-book translation studio for AutoIt3 (v3.3.18.0+).

## Links

- **GitHub Repository**: https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB
- **Distribution Folder (v0.2026.1230.3)**: https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/tree/main/AutoIt3HelpWeb_v0.2026.1230.3
- **Offline Translation Packs Folder (42 languages)**: https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/tree/main/Translations_AutoIt_v3.3.18.0
- **Support Thread**: https://www.autoitscript.com/forum/topic/214038-autoit3helpweb-for-helpdb-support-thread/

## Key Features

- **100% Independent of AutoIt3\Include\ & Tidied Source (AutoIt Beta Ready)**:
  - Ships a minimal, auto-linked Scripts\include\AHWD_CommonStd.au3 covering only the reachable stock stdlib functions and constants, leaving 0 angle-bracket #include <...> references anywhere in the package. Every shipped .au3 file is formatted with SciTE Tidy.exe so the released source stays clean and legible.
  - Runs cleanly on AutoIt 3.3.18.0, AutoIt Beta (3.3.19.x), future header changes, or even a modified/broken Include\ folder, with LyGUIDarkTheme.au3 (v3.4.10) fully namespaced for zero Beta or GUIDarkAPI.au3 collisions.
- **3 Pre-Built Official .helpdb Books Included**:
  - Ready to browse out of the box with AutoIt3_v3.3.18.0.helpdb (3,920 full HTML topics including all 107 standalone $tag* StructureConstants pages, 0 broken TOC/keyword links), SciTE4AutoIt3_v4.4.6.helpdb, and Books\Docs\AutoIt3HelpWeb.helpdb (v0.2026.1230.3) — full FTS5 instant search with no install-time CHM conversion step required.
- **Fast Startup, Cached Sanitizer & Lazy TOC**:
  - Bounded per-request-nonce LRU sanitized HTML cache (huge pages like libfunctions.htm drop from ~541 ms to ~50–59 ms cold and ~23 ms warm), lazy Contents sidebar subtree rendering with full F1 deep-link auto-expansion and filter search, fast-path contrast normalization, and a leaner cold launcher.
- **Native Windows itss.dll CHM Importer & Legacy Safety Net**:
  - Extracts CHM archives via native Windows System32\itss.dll (IITStorage COM) so $-prefixed pages ($tag*.htm) that hh.exe -decompile silently skips are recovered in full, while keeping a clean runtime fallback for any older .helpdb files missing $tag* pages.
- **42 Optional Full Offline AutoIt3 v3.3.18.0 Language Packs (.helpdbtr)**:
  - Complete offline translations of all 3,920 AutoIt3 v3.3.18.0 pages (including all 107 standalone $tag* StructureConstants pages), 264 TOC entries, and 226 UI strings in 42 languages (3.42–4.02 MB per zip, 153.19 MB total; + English = 43 total languages), alongside 136 interface language packs.
  - Drag and drop any .helpdbtr pack anywhere onto the viewer window — including directly over the open topic pane — to install and switch immediately, with inline editing, delta sharing, and Clear User Cache (moves local overrides safely to the Recycle Bin).
- **1-Click Installer, SciTE Help Engine Switcher, Clean Uninstaller & No-WebView2 Browser Fallback**:
  - AutoIt3HelpWeb_Scripts(v0.2026.1230.3).zip extracts cleanly to Install_AutoIt3HelpWeb.au3 + files\ (with full child error diagnostics in the wrapper if anything goes wrong).
  - Runs 1-click setup directly with your AutoIt3 installation (no compiling required), wires SciTE F1 / Alt+F1 / Ctrl+F1 and .helpdb file associations to the scripts, and provides a live 2-radio SciTE Help Engine switcher (AutoIt3HelpWeb (.helpdb) vs Stock AutoIt Help (.chm), also available standalone via AHWD_SwapHelpHandler.au3) plus a clean uninstaller that restores prior SciTE hooks.
  - When WebView2 is unavailable, cleanly falls back to your Windows default browser (excluding Opera from Chromium --app= auto-detection so Opera is not hijacked instead of Firefox/your default browser) on both F1 and .helpdb double-click.
- **Portable or Program Files Ready**:
  - Portable installs keep settings right in Scripts\AutoIt3HelpWeb.ini; installs under Windows protected folders (Program Files, Program Files (x86), SystemRoot) or read-only locations automatically store live user settings in %LOCALAPPDATA%\AutoIt3HelpWeb\AutoIt3HelpWeb.ini.
- **Dark / Buuf / Light Themes, Unified Code Cards, CSP-Safe Sortable Tables & Built-In Docs**:
  - Unified code cards (Open this Script, script filename badge, and right-aligned Copy Code in the top header bar — zero floating overlap) for both stock official CHM/SVN help books and custom books, across original and translated pages, plus working toolbar theme switching (Auto / Light / Buuf / Dark) in embedded WebView2.
  - Strict nonce-only CSP on documentation pages with built-in native column sorting (@OSLang Values / OSLangCodes.htm sortable table works out of the box across Dark, Buuf, and Light themes with zero inline scripts).
  - Full Win32 dark-theme desktop dialogs, custom Translators\ pulldown (*_Translator.au3 / .exe) with 1-click Edit .ini, HelpDB_Editor.au3 showcase script for inspecting and editing .helpdb / .helpdbtr books, plus complete QUICKSTART.md, ReadMe.md, API_CONTRACT.md, and built-in AutoIt3HelpWeb Docs.

## Download & Package

- **Script-Only Package — [AutoIt3HelpWeb_Scripts(v0.2026.1230.3).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/AutoIt3HelpWeb_v0.2026.1230.3/AutoIt3HelpWeb_Scripts%28v0.2026.1230.3%29.zip)** (14,637,112 bytes / 13.96 MB, 224 files)
  - Extracts cleanly to AutoIt3HelpWeb\Install_AutoIt3HelpWeb.au3 + AutoIt3HelpWeb\files\. Includes all Tidy-formatted .au3 sources, bundled Scripts\include\ UDFs (including auto-linked AHWD_CommonStd.au3 with 0 stock #include <...>), icons, HelpDB_Editor.au3, starter Translators\, 136 UI language packs, and all 3 pre-built .helpdb books (AutoIt3_v3.3.18.0.helpdb, SciTE4AutoIt3_v4.4.6.helpdb, Books\Docs\AutoIt3HelpWeb.helpdb).
  - **Runs Directly from Source (No Compiling Required)**: Pre-compiled .exe binaries are not distributed and are not needed — Install_AutoIt3HelpWeb.au3 runs directly through your installed AutoIt3 (including SciTE F1 and .helpdb file associations). If you still prefer standalone .exe files, everything needed to compile locally (--compile-exe / Aut2Exe) is included.
  - **SHA-256**: 963624558E6D2AADB37AD8ABA853840FA879BFB50BB8140ED82F088B9354210A

## Optional Offline AutoIt3 v3.3.18.0 Translation Packs (42 Languages, 153.19 MB Total)

Click any language link below for a direct download (or browse the [Translations_AutoIt_v3.3.18.0 folder on GitHub](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/tree/main/Translations_AutoIt_v3.3.18.0)), extract the .helpdbtr file, and drag-and-drop it onto the open AutoIt3HelpWeb window (or copy it into your Translations\ folder). Every zip also includes a localized HOW_TO_INSTALL.txt. *(All 42 packs are unchanged and work directly with v0.2026.1230.3 — no re-download needed.)*

| Language | Code | Direct Download |
| :--- | :--- | :--- |
| Arabic — العربية | ar | [AutoIt3_v3.3.18.0_Arabic_(ar).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Arabic_%28ar%29.zip) |
| Bengali — বাংলা | bn | [AutoIt3_v3.3.18.0_Bengali_(bn).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Bengali_%28bn%29.zip) |
| Bulgarian — Български | bg | [AutoIt3_v3.3.18.0_Bulgarian_(bg).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Bulgarian_%28bg%29.zip) |
| Chinese (Simplified) — 简体中文 | zh-hans | [AutoIt3_v3.3.18.0_Chinese_Simplified_(zh-hans).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Chinese_Simplified_%28zh-hans%29.zip) |
| Chinese (Traditional) — 繁體中文 | zh-hant | [AutoIt3_v3.3.18.0_Chinese_Traditional_(zh-hant).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Chinese_Traditional_%28zh-hant%29.zip) |
| Croatian — Hrvatski | hr | [AutoIt3_v3.3.18.0_Croatian_(hr).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Croatian_%28hr%29.zip) |
| Czech — Čeština | cs | [AutoIt3_v3.3.18.0_Czech_(cs).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Czech_%28cs%29.zip) |
| Danish — Dansk | da | [AutoIt3_v3.3.18.0_Danish_(da).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Danish_%28da%29.zip) |
| Dutch — Nederlands | nl | [AutoIt3_v3.3.18.0_Dutch_(nl).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Dutch_%28nl%29.zip) |
| Esperanto | eo | [AutoIt3_v3.3.18.0_Esperanto_(eo).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Esperanto_%28eo%29.zip) |
| Estonian — Eesti | et | [AutoIt3_v3.3.18.0_Estonian_(et).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Estonian_%28et%29.zip) |
| Finnish — Suomi | fi | [AutoIt3_v3.3.18.0_Finnish_(fi).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Finnish_%28fi%29.zip) |
| French — Français | fr | [AutoIt3_v3.3.18.0_French_(fr).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_French_%28fr%29.zip) |
| German — Deutsch | de | [AutoIt3_v3.3.18.0_German_(de).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_German_%28de%29.zip) |
| Greek — Ελληνικά | el | [AutoIt3_v3.3.18.0_Greek_(el).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Greek_%28el%29.zip) |
| Hebrew — עברית | he | [AutoIt3_v3.3.18.0_Hebrew_(he).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Hebrew_%28he%29.zip) |
| Hindi — हिन्दी | hi | [AutoIt3_v3.3.18.0_Hindi_(hi).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Hindi_%28hi%29.zip) |
| Hungarian — Magyar | hu | [AutoIt3_v3.3.18.0_Hungarian_(hu).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Hungarian_%28hu%29.zip) |
| Indonesian — Bahasa Indonesia | id | [AutoIt3_v3.3.18.0_Indonesian_(id).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Indonesian_%28id%29.zip) |
| Italian — Italiano | it | [AutoIt3_v3.3.18.0_Italian_(it).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Italian_%28it%29.zip) |
| Japanese — 日本語 | ja | [AutoIt3_v3.3.18.0_Japanese_(ja).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Japanese_%28ja%29.zip) |
| Korean — 한국어 | ko | [AutoIt3_v3.3.18.0_Korean_(ko).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Korean_%28ko%29.zip) |
| Latin — Latina | la | [AutoIt3_v3.3.18.0_Latin_(la).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Latin_%28la%29.zip) |
| Latvian — Latviešu | lv | [AutoIt3_v3.3.18.0_Latvian_(lv).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Latvian_%28lv%29.zip) |
| Lithuanian — Lietuvių | lt | [AutoIt3_v3.3.18.0_Lithuanian_(lt).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Lithuanian_%28lt%29.zip) |
| Persian — فارسی | fa | [AutoIt3_v3.3.18.0_Persian_(fa).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Persian_%28fa%29.zip) |
| Polish — Polski | pl | [AutoIt3_v3.3.18.0_Polish_(pl).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Polish_%28pl%29.zip) |
| Portuguese (Brazil) — Português (Brasil) | pt-br | [AutoIt3_v3.3.18.0_Portuguese_Brazil_(pt-br).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Portuguese_Brazil_%28pt-br%29.zip) |
| Romanian — Română | ro | [AutoIt3_v3.3.18.0_Romanian_(ro).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Romanian_%28ro%29.zip) |
| Russian — Русский | ru | [AutoIt3_v3.3.18.0_Russian_(ru).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Russian_%28ru%29.zip) |
| Sanskrit — संस्कृतम् | sa | [AutoIt3_v3.3.18.0_Sanskrit_(sa).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Sanskrit_%28sa%29.zip) |
| Serbian — Srpski / Српски | sr | [AutoIt3_v3.3.18.0_Serbian_(sr).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Serbian_%28sr%29.zip) |
| Slovenian — Slovenščina | sl | [AutoIt3_v3.3.18.0_Slovenian_(sl).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Slovenian_%28sl%29.zip) |
| Spanish — Español | es | [AutoIt3_v3.3.18.0_Spanish_(es).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Spanish_%28es%29.zip) |
| Swedish — Svenska | sv | [AutoIt3_v3.3.18.0_Swedish_(sv).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Swedish_%28sv%29.zip) |
| Tamil — தமிழ் | ta | [AutoIt3_v3.3.18.0_Tamil_(ta).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Tamil_%28ta%29.zip) |
| Telugu — తెలుగు | te | [AutoIt3_v3.3.18.0_Telugu_(te).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Telugu_%28te%29.zip) |
| Thai — ไทย | th | [AutoIt3_v3.3.18.0_Thai_(th).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Thai_%28th%29.zip) |
| Turkish — Türkçe | tr | [AutoIt3_v3.3.18.0_Turkish_(tr).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Turkish_%28tr%29.zip) |
| Ukrainian — Українська | uk | [AutoIt3_v3.3.18.0_Ukrainian_(uk).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Ukrainian_%28uk%29.zip) |
| Urdu — اردو | ur | [AutoIt3_v3.3.18.0_Urdu_(ur).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Urdu_%28ur%29.zip) |
| Vietnamese — Tiếng Việt | vi | [AutoIt3_v3.3.18.0_Vietnamese_(vi).zip](https://github.com/argumentwom/AutoIt3HelpWeb-for-.HelpDB/raw/main/Translations_AutoIt_v3.3.18.0/AutoIt3_v3.3.18.0_Vietnamese_%28vi%29.zip) |

## Quick Start

- **1-Click Install**: Extract AutoIt3HelpWeb_Scripts(v0.2026.1230.3).zip and run Install_AutoIt3HelpWeb.au3 to install directly in script mode (no compiling required), wire SciTE F1 / Alt+F1 / Ctrl+F1, and register .helpdb file associations.
- **Manual / Portable Setup**: Copy the contents of files\ into <AutoItRoot>\Extras\AutoIt3HelpWeb\ (or any portable folder) and run directly from there.
- **Documentation & Support**: See the included QUICKSTART.md and ReadMe.md — or open AutoIt3HelpWeb Docs right inside the viewer — for full CLI, configuration, and translation studio reference. Questions and feedback go in the Support Thread: https://www.autoitscript.com/forum/topic/214038-autoit3helpweb-for-helpdb-support-thread/
