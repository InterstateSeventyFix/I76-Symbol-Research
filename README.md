# Interstate ’76 • Alpha to Gold symbol map

In December 2026 it was discovered that Interstate '76 had an alpha release that contained debugging information.  The information includes the names that the original developers used for the functions and variables etc. in the game's source code.  

[alpha_gold_symbols.csv](alpha_gold_symbols.csv) maps ~1,600 functions and ~800 variables from the February 10, 1997 Alpha builds to Interstate ’76 Gold Edition v1.2. This research was conducted as part of the [Interstate SeventyFix](https://github.com/InterstateSeventyFix/InterstateSeventyFix) project and is intended for use by developers studying the original game. It is being made available for the benefit of the wider Interstate '76 community.

## How to use it

The data is provided in a *.CSV file. CSV stands for comma separated values.

If you are looking at a disassembly of Interstate '76 Gold and wondering what the different subroutines do and what the variables represent, search the Gold address in the CSV. For example, Gold virtual address `00493550` corresponds to `Terrain_FindFloor` in the Alpha build.

If you are importing the data into spreadsheet software like Excel: Import both address columns as text. Spreadsheet applications may remove leading zeros or incorrectly interpret hexadecimal addresses containing the letter E as scientific notation.

| Field | Meaning |
| --- | --- |
| gold_va | Virtual address in the original Gold executable, sorted ascending |
| kind | Function or variable |
| name | Case-sensitive identifier recorded in the specified Alpha build |
| alpha_build | There were two EXE files in the Alpha release and symbols were taken from both - I76INT.EXE or I76DBG.EXE |
| alpha_va | Virtual address in that Alpha build |
| alpha_module | Alpha object filename where available. Some records have no module attribution. |
| status | Only matches classified as trusted are included. Questionable matches were deliberately excluded to avoid a domino effect in which one incorrect match leads to numerous other incorrect matches. |

Use `gold_va` as the Gold key and the pair `(alpha_build, alpha_va)` on the Alpha side. All ~2,000 Gold addresses are unique. There are ~30 repeated names. For example, `Local_Camera` appears at both `0054ACC8` (Bspobj.obj) and `005DBAC4` (Shadows.obj). This is because the C programming language allows variables and functions declared with file scope and internal linkage (static) to share the same name across different source files.  If you require unique labels, it is recommended to prepend the module name to the symbol name ex. `0054ACC8` matches to Bspobj_Local_Camera and `005DBAC4` to Shadows_Local_Camera. In rare cases where duplicate names occur within the same module, the Gold address can also be appended to distinguish them ex. Local_Camera_0054ACC8.

These are preferred virtual addresses. For a rebased Gold image, subtract the original image base of `00400000` and add your loaded base. Virtual addresses are not the same as file offsets. Check the executable hash first. Different versions and releases of the game may have different layouts.

## How the matches were made

The project compared Alpha debug records with Gold using function behaviour, constants, callers, data references and table positions. The research used ChatGPT for analysis and matching. A match was classified as trusted only when supported by substantial evidence. Many things were changed in the game between the Alpha release and the Gold release. Prominent examples are bugfixes, the addition of force-feedback, and the addition of hardware acceleration. Gold may inline a function that was independent in alpha, change its arguments or move it to another caller. Keep in mind that significant effort has been made to ensure that the matches are correct, but there are no guarantees.

## Reference files

| Build | SHA-256 |
| --- | --- |
| Gold I76.EXE | `baef2fff7dfce5fbb5a8b67e3aa99e7ea354e9160e6de5ebeb757d3ae2d30fb7` |
| Alpha I76INT.EXE | `0542874cb3ba5db6bb74dbfe678828851c266d8be599f9bac0cb83975e871fb7` |
| Alpha I76DBG.EXE | `55d2bbe8dd504db159a40e8589c931bf562fa2e63ceeab3a80afa9c0d712ef8e` |

## Corrections and attribution

For a correction, provide the executable hash, both addresses, the proposed name and a short explanation of the evidence. Please leave binaries and proprietary code out of reports.

Disclaimer: This is unofficial research, independent of Activision and Microsoft. Original identifiers come from Alpha debug information. The project claims no ownership of the game, its trademarks or third-party material. This release contains only the mapping table and this guide.
