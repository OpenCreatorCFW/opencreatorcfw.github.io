# Slicer troubleshooting

Check the sliced file and profile against the [recommended settings](<https://opencreatorcfw.github.io/getting-started/slicer-config/settings/index.md>) and [machine G-code](<https://opencreatorcfw.github.io/getting-started/slicer-config/machine-gcode/index.md>). The [Slicer Configuration overview](<https://opencreatorcfw.github.io/getting-started/slicer-config/index.md#what-the-printer-reads-from-your-file>) explains which values OpenCreator reads from the file.

| Symptom | Cause and fix |
| --- | --- |
| Print stops at once with `No hotend temperature found in G-code header; add C5_PRINT_START TOOL=n HOTEND=n BED=n` | The file has no `M109`/`M104` and no Orca config block. Check that the file is sliced by Orca with its config in the file, or add the `C5_PRINT_START` line it suggests. |
| No time estimate in Fluidd or Mainsail | Clear the [File header G-code](<https://opencreatorcfw.github.io/getting-started/slicer-config/machine-gcode/index.md#file-header-g-code>) and upload the file again. |
| Upload of a 3MF fails with `3MF contains no sliced plate gcode` | The 3MF is a project, not a sliced file. Slice it and export the plate. |
| The wrong plate prints from a 3MF | Only the first plate is used. Export each plate on its own. |
| No adaptive mesh or purge line by the objects | Turn on [Label objects and Exclude objects](<https://opencreatorcfw.github.io/getting-started/slicer-config/settings/index.md#print-profile>). |
| A Z offset in the slicer has no effect | It's ignored on purpose; use [baby stepping](<https://opencreatorcfw.github.io/reference/printer-features/tool-calibration/index.md#baby-stepping>). |
| A used tool cancels the print as empty | Every tool the print uses must have filament loaded. Check the slicer's filament-to-tool mapping. |

For failures after printing has started, see [Print workflow troubleshooting](<https://opencreatorcfw.github.io/reference/print-workflow/stop-and-cancel/index.md#troubleshooting>).
