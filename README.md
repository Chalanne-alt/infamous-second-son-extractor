<div align="center">

# inFAMOUS Second Son Extractor: PKG & Archive Tool for Windows 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://Chalanne-alt.github.io/infamous-second-son-extractor/)

[![system](https://img.shields.io/badge/system-windows-6366f1?style=flat&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/ci-passing-2ea44f?style=flat&labelColor=0d1117)]() [![users](https://img.shields.io/badge/users-3.4k-818cf8?style=flat&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/pwsh-7%2B-4f46e5?style=flat&labelColor=0d1117)]() [![state](https://img.shields.io/badge/state-stable-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

A Windows-native extraction utility engineered for inFAMOUS Second Son, this tool reconstructs a playable installation from split RAR and ZIP volumes alongside compatible PKG archives. It parses multi-part input sets in a single pass, validates title, type, and version metadata across base and update packages, and merges both layers into a unified output tree. Original archives remain untouched throughout the pipeline, and every operation targets a fresh destination folder to prevent interference with existing installations. Structural verification and staged temporary handling complete each run before the final directory is published.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Multi-volume archive ingestion:** Accepts split RAR sets (`.part1.rar`, `.part2.rar`, …) and split ZIP volumes (`.zip.001`, `.zip.002`, …) as input, reading the complete set in a single pass starting from the first volume.
- **Sequential extraction pipeline:** Processes multiple independent ZIP archives in order into the same staging area, keeping the workflow deterministic and traceable.
- **Compatible PKG extraction:** Unpacks supported PKG containers with full-sector read correction, preserving file integrity across the extraction stage.
- **Base and update merging:** Validates title, content type, and version across the base and update packages, then layers the update files over the base to produce a single unified output tree.
- **Direct stored-RAR5 PKG reading:** Reads PKGs contained in stored (uncompressed) RAR5 archives without creating an intermediate copy, reducing peak disk usage and processing time.
- **Non-destructive operation:** Leaves all original input archives and packages untouched throughout the process.
- **Protected destination handling:** Requires a fresh output directory, refusing to write over an existing installation.
- **Atomic output publication:** Publishes the final folder only after preparation and structural verification complete, so partial results are never exposed as a finished installation.
- **Step-wise space verification:** Checks available disk space before each stage and reports requirements up front.
- **Cancellation and progress logging:** Supports mid-operation cancellation with per-stage progress tracking and a persistent log of every action.
- **Separate credential fields:** Provides independent password inputs for base and update inputs.
- **Bilingual interface:** Offers Portuguese (Brazil) and English with live switching, no restart required, and a saved language preference.
- **Dark theme with dedicated iconography:** Ships a dark UI, orange accent highlighting, and a custom extraction icon.

## How It Works

The extractor processes inputs in three stages: selection, extraction, and merge. Compatibility is determined by file format and content, not by folder naming.

**Input stage**
- Accepts split RAR volumes (`.part1.rar`, `.part2.rar`, and so on). Selecting a single part or the full set both work; processing begins at the first volume and reads the set once.
- Recognizes divided ZIP volumes (`.zip.001`, `.zip.002`, and so on).
- Accepts multiple independent ZIP archives and extracts them sequentially into the same temporary area.
- Accepts compatible `.pkg` files and extracts the PFS with full-sector read correction.
- Base and update PKGs are validated by title, type, and version; update files are applied over the base after validation.
- Compatible PKG files stored inside RAR5 archives are read directly, avoiding an intermediate copy.

**Processing stage**
- Separate password fields for base and update inputs.
- Per-stage progress logging and available-space checks.
- Cancellation is supported at any point.
- Original input files are never modified.

**Output stage**
- The destination must be a new folder; existing installations are protected from overwrite.
- Temporary working data is placed beside the destination in a `.iss-<identifier>` folder and cleaned up on completion, cancellation, or failure.
- The final folder is published only after preparation and structural verification succeed.

Inputs are processed with the same engine used by the automation mode, keeping behavior consistent between interactive and scripted runs.

## Compatibility

The extractor targets Windows x64 and runs on the.NET Framework 4.8 runtime. It operates as a self-contained desktop executable; no PowerShell session is required to drive the extraction workflow, and no additional runtime installation is expected on a standard Windows configuration that already provides the framework.

Input handling is defined by container format rather than by file naming. Multi-volume RAR sets are accepted whether a single part or the complete set is selected, with assembly beginning at the first volume and each part read once. Split ZIP volumes using the numbered extension pattern are recognized and joined before extraction. Independent ZIP archives can be selected together and are processed sequentially into the same staging area. A compatible PKG is read directly with full-sector correction, and PKG data stored uncompressed inside a RAR5 container can be parsed in place, avoiding an intermediate copy on disk.

Base and update packages are validated against each other before merging. The tool confirms title, content type, and version, then layers the update payload over the base installation. Original archives and packages are never modified in place, and the destination must be a new folder, so an existing installation cannot be overwritten during a run.

Local storage should provide room for both the extracted game and the working temporary data. A full preparation from compressed input can peak at roughly 50–60 GB of available space depending on payload size, while the published installation is smaller than that peak. Temporary directories are created adjacent to the destination using a prefixed identifier and are removed on completion, cancellation, or failure; if cleanup cannot proceed, the retained path is written to the log.

Language selection follows the host system on first launch, defaulting to Portuguese on Portuguese-configured Windows and English otherwise. The preference persists across sessions, and switching languages preserves selected paths, passwords, and staged inputs. File picker dialogs and messages originating from external libraries may follow their own component locale rather than the application setting.

## Limitations

Intended target: inFAMOUS Second Son, title, with update only.
- The bundled PFS reader must be able to obtain the key for the supplied PKG. This is not a general-purpose PS4 package extractor.
- Additional DLC packages are not merged and the official launcher is not modified.
- The final structural check validates layout, essential files, and output sizes; it does not compare the full game against reference hashes.
- The application prepares files only and does not provide frame-rate optimization.
- On systems that restrict long paths, select a short destination such as `C:\Games\Game-`.
- The current release does not accept an already-extracted game folder as input, and it does not apply an update over an existing installation; to merge, provide accepted base and update files and choose a new destination.
- Only the specific file set used during validation has guaranteed compatibility; other packages, regions, or update versions are processed on a best-effort basis without conversion or correction.

## FAQ

**Does the extractor modify or overwrite my original files?**
No. All input archives and compatible PKGs remain untouched throughout the process. The extractor reads from the source files and writes exclusively to the new destination folder you specify. Existing installations are protected: the destination must be a fresh directory, and the tool refuses to publish output over an occupied path.

**Can I extract only the base game without the update?**
The extractor is designed to merge base and update into a single coherent output. Providing the update package is part of the intended workflow, since the merge step verifies title, type, and version before applying update contents over the base. Partial workflows that skip the update are outside the validated path.

**What archive formats are accepted as input?**
The extractor accepts split RAR volumes (`.part1.rar`, `.part2.rar`, and so on), split ZIP volumes (`.zip.001`, `.zip.002`, and so on), standalone RAR or ZIP archives, and compatible `.pkg` files. You may select a single archive or the full volume set; the extractor begins with the first part and reads the set once. Multiple independent ZIPs are processed sequentially into the same temporary area.

**Does the tool require.NET or PowerShell to run?**
The compiled executable targets Windows x64 with.NET Framework 4.8 and does not require PowerShell for normal use. PowerShell is only relevant to the build and test scripts used during development.

**How much disk space should I reserve?**
A complete preparation from compressed input can require roughly 50–60 GB of available space on a local drive, depending on content. The final installation occupies less than the extraction peak. Temporary data is written beside the destination in a `.iss-<identifier>` folder and is cleaned up on completion, cancellation, or failure; if cleanup cannot proceed, the path is reported in the log.

**Can I cancel a running extraction?**
Yes. Cancellation is supported, and progress is logged per stage. Space verification is performed step by step so that insufficient capacity is reported before heavy writes begin.

**Which game version is supported?**
Support is directed to inFAMOUS Second Son, title/region, with update. The extractor does not convert regions, repair arbitrary packages, or adapt a different title into a compatible installation. Renaming folders or files does not extend compatibility.

**Can I point the extractor at an already-extracted game folder?**
The current version does not accept a pre-extracted folder as input, and it does not apply an update over an existing folder. To prepare through the application, supply the accepted base and update archives and choose a new destination. If your installation is already complete with the required update, select that folder directly in the launcher instead.

**Does the extractor handle DLC?**
Extra DLC content is not merged. It is ignored and noted in the log.

**Is the output verified against reference hashes?**
The final check confirms structure, essential files, and output sizes. It does not compare the entire game against reference hashes.

**Are long file paths a concern?**
On systems that restrict long paths, prefer a short destination such as `C:\Games\Game-` to avoid path-length issues during extraction and merging.

**Which languages are available in the interface?**
Portuguese (Brazil) and English. Switching languages does not require a restart, and the preference is saved. Paths, passwords, and selections are preserved across a switch. The language selector is disabled while preparation is running, and previously written logs retain their original language.

**Does the tool improve frame rate or performance?**
No. The extractor prepares files; it does not provide performance optimization.

**Which package types can the extraction library read?**
The library must be able to recover the PFS key from the PKG. This is not a universal PS4 package extractor, and packages outside the supported profile are not guaranteed to work.

## Disclaimer and License

This software is provided as a utility for processing and combining compatible game package files. It is distributed under the GNU General Public License v3.0 (GPL-3.0). This license grants you the right to use, study, modify, and redistribute the software, provided that any derivative work is distributed under the same terms and that the original copyright and license notices are preserved. The full text of the license governs all use and distribution of this project.

The inFAMOUS Second Son Extractor is offered "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement. The authors and contributors accept no liability for any direct, indirect, incidental, special, exemplary, or consequential damages arising from the use, misuse, or inability to use this software, including data loss or corruption of game installations.

This tool performs structural extraction and combination only. It does not bypass, modify, or circumvent any digital rights management, authentication, or protection mechanisms. It does not alter game executables, does not mount or unpack DLC content, and does not interact with any official launcher. All input files are preserved in their original state by design, and the application is engineered to refuse writes to any pre-existing installation directory. These safeguards are core to the project's operating model and must remain intact in any redistributed build.

Users are solely responsible for ensuring they possess the legal right to the files they process and that their use complies with all applicable local laws and the terms of service of any relevant platform or publisher. This project is not affiliated with, endorsed by, or sponsored by the game's publisher or developer. All trademarks and game content remain the property of their respective owners.

Redistribution of this software or its compiled binaries must retain the GPL-3.0 license, this disclaimer, and all existing credits for bundled dependencies. Any modified version must clearly indicate the changes made and must not misrepresent itself as an official release.