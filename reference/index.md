# Technical reference

This section explains how OpenCreator works on the Creator 5 and Creator 5 Pro. It covers both everyday printer features and the implementation details needed to change the firmware safely.

| Page or section | What it covers |
| --- | --- |
| [Architecture](<https://opencreatorcfw.github.io/reference/architecture/index.md>) | The Linux host, four MCU boards, filesystem and boot sequence, interfaces, firmware updates and MCLib motor control |
| [Printer features](<https://opencreatorcfw.github.io/reference/printer-features/index.md>) | Setup, menus, calibration, camera, timelapse, sensors, networking, dryer and utility macros |
| [Print workflow](<https://opencreatorcfw.github.io/reference/print-workflow/index.md>) | Automatic print-start parameters, tool preparation, bed mesh and purge sequence, stop/cancel behavior, and notower |
| [VFA compensation](<https://opencreatorcfw.github.io/reference/vfa-compensation/index.md>) | Stock and OpenCreator VFA calibration, commands, saved correction tables and behavior while printing |
| [Quieter motors](<https://opencreatorcfw.github.io/reference/motor-noise/index.md>) | Step interpolation, ripple correction, accelerometer measurements and phase-stepping background |
| [Plugins](<https://opencreatorcfw.github.io/reference/plugins/index.md>) | Installing and managing plugins, the plugin catalog, and writing or integrating a plugin |
| [MCU development](<https://opencreatorcfw.github.io/reference/mcu-development/index.md>) | Board source layout, building and testing firmware, flashing, and the shared extruder's pins |
| [Early boot](<https://opencreatorcfw.github.io/reference/early-boot/index.md>) | The update-resistant boot hook, recovery USB stick, boot logs and support bundle |
| [Project layout](<https://opencreatorcfw.github.io/reference/project-layout/index.md>) | The repositories, their responsibilities, release process and contribution entry points |

For installation and first use, start with [Getting started](<https://opencreatorcfw.github.io/getting-started/index.md>). For project status, releases and contribution instructions, see [Project](<https://opencreatorcfw.github.io/project/index.md>).
