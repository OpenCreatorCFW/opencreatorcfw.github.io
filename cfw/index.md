# OpenCreator CFW

OpenCreator full custom firmware, or CFW, is the deeper Creator 5 integration effort. It aims to make the printer's host software, MCU behavior, toolchanging, and configuration maintainable as one community-developed stack. The goal is more features and more stable software overall compared to stock. CFW is in public beta ([what's new in Beta 3](<https://opencreatorcfw.github.io/beta-3/index.md>)); get the [latest release](<https://github.com/FlashForge-C5-Modding-Group/OpenCreator/releases/latest>). The mostly stock alternative is [OpenCreator Legacy](<https://opencreatorcfw.github.io/legacy/index.md>).

The work is split between [kalico](<https://github.com/FlashForge-C5-Modding-Group/kalico>) for Klipper and MCU integration (it replaces klipper-c5, which is archived), and [opencreator-fs](<https://github.com/FlashForge-C5-Modding-Group/opencreator-fs>) for printer files, configuration, and installation helpers.

| Page | What it covers |
| --- | --- |
| [Feature status](<https://opencreatorcfw.github.io/cfw/status/index.md>) | The support goals and current state of the newer CFW path |
| [Touchscreen](<https://opencreatorcfw.github.io/cfw/touchscreen/index.md>) | Choosing and switching between HappyScreen, GrumpyScreen and HelixScreen |
| [Commands and support](<https://opencreatorcfw.github.io/cfw/support/index.md>) | Printer-side SSH commands, support bundles and common messages |
| [AFC commands](<https://opencreatorcfw.github.io/cfw/afc-commands/index.md>) | Fix a wrong loaded status, load and unload filament, clear AFC errors |
| [Full feature set](<https://opencreatorcfw.github.io/cfw/cfwfeatures/index.md>) | The detailed implementation and status list |

For configuration, filament hardware and host choices, see [Making the configs yours](<https://opencreatorcfw.github.io/cfw/configs-guide/index.md>), [ACE Pro and ACE 2 Pro](<https://opencreatorcfw.github.io/cfw/ace/index.md>) and [OpenCreator for SBC](<https://opencreatorcfw.github.io/cfw/rpi-klipper/index.md>).

## What's on the printer

OpenCreator CFW replaces FlashForge's printer software with a standard Klipper-style stack. The [Architecture](<https://opencreatorcfw.github.io/reference/architecture/index.md>) section covers each part in depth.

| Part | What it is | More |
| --- | --- | --- |
| Kalico | The Klipper host, plus OpenCreator's Creator 5 modules (toolchanger, motor control, dryer, power loss recovery) | [Interfaces](<https://opencreatorcfw.github.io/reference/architecture/interfaces/index.md#kalicos-creator-5-modules>) |
| MCU firmware | Kalico firmware on all four boards: mainboard, eBoard, heaterBoard and levelBoard | [Firmware, installer and updates](<https://opencreatorcfw.github.io/reference/architecture/firmware-and-updates/index.md#mcu-firmware>) |
| Moonraker, Fluidd, Mainsail | The API and web UIs, mainstream versions with an OpenCreator theme | [Interfaces](<https://opencreatorcfw.github.io/reference/architecture/interfaces/index.md#klipper-moonraker-and-the-web-ui>) |
| Touchscreen | HappyScreen, GrumpyScreen or HelixScreen, one at a time | [Touchscreen](<https://opencreatorcfw.github.io/cfw/touchscreen/index.md>) and [Interfaces](<https://opencreatorcfw.github.io/reference/architecture/interfaces/index.md#touchscreen>) |
| Startup scripts | Bring up the clock, SFTP, USB, the MCUs, Klipper, Moonraker, the camera and the screen at boot | [Boot and services](<https://opencreatorcfw.github.io/reference/architecture/boot-and-services/index.md#startup-scripts>) |
| Configs | Plain Klipper configs in `/usr/data/opencreator/klipper/config`, merged on update | [Making the configs yours](<https://opencreatorcfw.github.io/cfw/configs-guide/index.md>) |
| Updater | Keeps configs, startup files, Kalico and MCU firmware current | [Firmware, installer and updates](<https://opencreatorcfw.github.io/reference/architecture/firmware-and-updates/index.md#the-updater>) |
| Plugins | Optional add-ons, installed with `oc-plugin` | [Plugins](<https://opencreatorcfw.github.io/reference/plugins/index.md>) |

> [!WARNING]
>
> **Some of these are heavily changed**
>
> Our Kalico and several other parts are forks, changed to work on the Creator 5. That includes the AFC modules and HappyScreen. Commands, settings and behaviour can differ from the originals, and their guides may not fully apply here. Use these docs first.
>
> Don't replace our versions with the original ones: the Creator 5 parts are missing there. If something breaks, [ask us](<https://opencreatorcfw.github.io/cfw/support/index.md#getting-help>) and not the original projects, unless you see the same problem on their own version. Moonraker, Fluidd and Mainsail are not forked.

How it's installed is in [OpenCreator Installer](<https://opencreatorcfw.github.io/getting-started/installer/index.md>). What the installer chose is recorded in `/usr/data/opencreator/install.json`: the installer version, printer model, install mode, web UI, touchscreen, backup and install time. A later install or update reads it to keep your choices.

## Updates

Updates come through Moonraker's update manager in Fluidd or Mainsail. Updating **opencreator** pulls the newest opencreator-fs; within a minute the updater on the printer then:

- merges the new config templates into your configs, keeping your edits and calibration (see [How updates treat your changes](<https://opencreatorcfw.github.io/cfw/configs-guide/updates/index.md#how-updates-treat-your-changes>));
- updates OpenCreator's own files (startup scripts, Moonraker components, Fluidd layout, plugin manager);
- brings Kalico to the newest commit of its branch, unless a print is running;
- flashes the MCU boards live when their firmware changed, only once Moonraker confirms the printer is idle.

It doesn't restart Klipper. Restart Klipper after an update so the new configs and code load. New startup scripts run from the next reboot. Kalico, Moonraker, Mainsail and Fluidd also have their own entries in the update manager, and each plugin adds one.
