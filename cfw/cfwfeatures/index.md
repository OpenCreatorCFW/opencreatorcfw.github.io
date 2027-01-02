# OpenCreator CFW Full Feature Set

Finished works on a printer  Semi-Finished partly done  Testing in testing or untested  Broken not working yet

## Touchscreen, plugins and AI

| Feature | Status | Description |
| --- | --- | --- |
| Touchscreen choice | Finished | Pick HappyScreen (recommended), GrumpyScreen, HelixScreen or no screen in the installer, and switch later with the `switchscreen` macro or `oc-switchscreen` over SSH, no reboot. Only the chosen screen runs, even after an update. See [Touchscreen](<https://opencreatorcfw.github.io/cfw/touchscreen/index.md>). |
| Touchscreen plugins and apps | Finished | [HappyPlugins](<https://opencreatorcfw.github.io/happyscreen/plugins/index.md>) add tiles, pages, games and apps to HappyScreen, in Lua, Python or native code. Install them on the touchscreen |
| Plugins | Finished | Add-ons with their own Klipper modules, macros, Moonraker components and background programs, installed on the touchscreen, from Fluidd and Mainsail, or with `oc-plugin` over SSH, from a catalog of official and unofficial plugins or any git URL. Plugins say which printers they're made for, and their logs are kept in check; see [Plugins](<https://opencreatorcfw.github.io/reference/plugins/index.md>). |
| AI print monitoring | Finished | The [Creator 5 AI](<https://github.com/FlashForge-C5-Modding-Group/c5-ai>) plugin watches the camera during a print on the printer's own X2600 RISC-V core, warns on the screen and in Fluidd/Mainsail, and can pause the print. Its page is on port 7180; sharing photos to improve the model is optional and off until you turn it on. Install it with `oc-plugin install sep-ai`. |
| GrumpyScreen Toolchanger Support | Semi-Finished | GrumpyScreen now properly shows all extruders and currently in use extruder, but you cannot extrude yet. |

## Printing

| Feature | Status | Description |
| --- | --- | --- |
| [Power Loss Recovery](<https://opencreatorcfw.github.io/reference/printer-features/power-loss-recovery/index.md>) | Finished | Allows to resume a print from power loss or MCU errors. The resumed print keeps its bed mesh, layer count, print time and estimates, and its notower purge settings. Until you resume or discard it, the bed is kept at the print's temperature so the part stays stuck down; discarding turns the heaters off. |
| USB drive | Finished | Plug in a USB drive and print from it, in Fluidd, Mainsail and on the touchscreen. The file is copied to the printer first, so the drive can be pulled out while it prints. See [USB drive](<https://opencreatorcfw.github.io/reference/printer-features/usb-drive/index.md>). |
| 3MF uploads | Finished | Upload a sliced `.gcode.3mf` from OrcaSlicer or Bambu Studio straight to Fluidd or from the slicer; the first sliced plate is extracted with its thumbnail. SBC installs. |
| Timelapse | Finished | Moonraker Timelapse records a frame per layer from the printer camera and renders the video when the print ends; see [Timelapse](<https://opencreatorcfw.github.io/reference/printer-features/camera-and-timelapse/index.md#timelapse>). Installed by the OpenCreator Installer. |
| Make Camera Better / Faster | Finished | Uses the pre-installed MJPEG streamer over stock camera control in the touchscreen executable, making it efficient and fast, with white balance, saturation, contrast and hue set at boot. `ustreamer` can be chosen instead in `camera.conf` (experimental); see [Camera streamer](<https://opencreatorcfw.github.io/reference/printer-features/camera-and-timelapse/index.md#camera-streamer-experimental-option>). |
| Cancel during print start | Finished | Cancelling while print start is still running no longer waits for the whole start sequence: a heat-up being waited for stops at once, and print start stops at its next step. The `opencreator_cancel` Moonraker component sends the interrupt ahead of the cancel. |
| Dock on cancel | Finished | With the **dock\_on\_cancel** switch (on by default), cancelling an active print docks the attached tool; turn it off to leave the tool on the head and skip carriage parking. Normal print end still docks. |
| ZMax on Print End | Finished | With the **lower\_bed\_on\_end** switch, the bed drops after the print for easy grabbing, to `lower_bed_z` (Z246 by default; Z256 is the very bottom), a suggestion from @josemyab. See [How to toggle features](<https://opencreatorcfw.github.io/cfw/toggle-features/index.md>). |
| Park carriage on print end | Finished | With the **park\_carriage\_on\_end** switch, the empty carriage moves to the back left (`park_x` / `park_y`) after docking, away from the docks. |
| Allow for near zero purge printing | Finished | You can turn off purging to have almost zero purge on start, a half suggestion from @josemyab |
| Purge line toggle | Finished | The purge line in front of the print has its own **purge\_line** switch (on by default), separate from the bucket purge; see [How to toggle features](<https://opencreatorcfw.github.io/cfw/toggle-features/index.md>). |
| Purge wipe | Finished | With the **purge\_wipe** switch, the nozzle is wiped on a pad beside the purge bucket after each purge. Set for the X265 wiper mod; `C5_PURGE_WIPE` moves the pad and refuses spots the head can't reach. See [Purge wipe pad](<https://opencreatorcfw.github.io/cfw/toggle-features/purge-wipe-and-doors/index.md#purge-wipe-pad>). |
| Door open notification | Finished | With `C5_MISC_DOOR_NOTIFY_ON` (or the door\_notify switch in Fans & Outputs), opening the top or front door during a print, or starting a print with one open, shows an error pop-up in Fluidd and Mainsail and beeps (unless quiet mode is on). Uncomment `[notifier door_open]` in `moonraker.conf` to also get it on your phone. `C5_DOORS` shows whether each door is open. |
| Motion guard | Testing | Skipped step and stall detection for X, Y and Z, off by default; see [Motion guard](<https://opencreatorcfw.github.io/reference/printer-features/sensors-and-safety/index.md#motion-guard>). |

## Filament and tool changes

| Feature | Status | Description |
| --- | --- | --- |
| AFC Toolchanger | Finished | Allows for the use of AFC filament system, but with toolchangers. Should be fully functional except for "loaded" filament buttons. |
| Allow to switch toolheads arbitrarily | Finished | You can send commands T0-T3 or click the buttons to pick up the toolheads. |
| Allow to load multiple toolheads simultaneously | Finished | You can send the load command for multiple tools, which changes them, loads, then docks. |
| Filament runout and switchover support | Untested | Give a tool a backup in AFC ("Infinite Spool") and a runout switches to it by itself, with the run-out tool's Tx commands sent to the backup. With no backup, it pauses and asks: switch to another loaded tool, or load new filament. |
| ACE Pro auto feed and auto load | Finished | Each ACE slot feeds its own head. A new spool is fed to the head's filament sensor by itself, and pressing load takes it into the gears and purges. Feeds made during a print wait until it ends. |
| ACE Pro multiplexing | Testing | Several ACE slots feed one head, with the filament swapped over the purge bucket on a tool change; see [Multiplexing](<https://opencreatorcfw.github.io/cfw/ace/multiplexing/index.md>). |
| VDS filament dryer (SoC) | Finished | Start, stop and pause FlashForge's two-chamber dryer from Fluidd or macros, with each chamber graphed as a temperature sensor; see [Filament dryer](<https://opencreatorcfw.github.io/reference/printer-features/other-features/index.md#filament-dryer-vds>). |
| Filament sync | Finished | Syncs your filaments (material and colour) into OrcaSlicer. Needs a current OrcaSlicer development build; older releases had a bug that broke it. |
| Allow for reading colour information and material information on Orca | Finished | OrcaSlicer syncs the filament list from the printer like an AMS: material and colour for every tool. Needs a current OrcaSlicer development build. |
| Spoolman | Finished | Each tool books its filament on its own spool, with one address in `moonraker.conf`. FilaMan should work the same way, but hasn't been tried yet; see [Spoolman and FilaMan](<https://opencreatorcfw.github.io/reference/printer-features/other-features/index.md#spoolman-and-filaman>). |

## Calibration and motors

| Feature | Status | Description |
| --- | --- | --- |
| Quieter motors and VFA | Finished | The mainboard follows the real move between steps and cancels each X/Y motor's own ripple, sent ahead of its current control's lag so one calibration holds at every speed. **VFA** in Calibrations calibrates it in about 5 minutes; 54–59% less motor ripple on the printer tested. New in Beta 1: recalibrate VFA after updating from an earlier version. See [Quieter motors](<https://opencreatorcfw.github.io/reference/motor-noise/index.md>). |
| Input shaper graphs | Finished | `CALIBRATE_INPUT_SHAPER_GRAPH` calibrates input shaper and draws Klipper's frequency response graph for each axis on the printer itself, no PC needed; see [Input shaper graphs](<https://opencreatorcfw.github.io/reference/printer-features/calibration/index.md#input-shaper-graphs>). |
| Cartographer bed scanning | Finished | Add a Cartographer V4 eddy probe and the official plugin to scan the bed instead of tapping it, for faster and denser bed meshes; see [Cartographer bed scanning](<https://opencreatorcfw.github.io/reference/printer-features/cartographer/index.md>). |
| Bed warp stabilization (bed soak) | Finished | Optionally waits at bed temperature for a [configurable number of minutes](<https://opencreatorcfw.github.io/cfw/toggle-features/print-start-and-defaults/index.md#bed-soak-time>) before homing Z and the bed mesh, letting the plate finish warping/expanding so the mesh reflects its settled shape instead of its heat-up transient. Skipped when the bed target is below 45 °C. |
| Saved baby stepping per tool | Finished | Baby stepping Z during a print is saved to that tool's Z offset, so the next print starts from it. `LIST_BABYSTEP` shows each tool's value and `CLEAR_BABYSTEP TOOL=` resets one or all; see [Baby stepping](<https://opencreatorcfw.github.io/reference/printer-features/tool-calibration/index.md#baby-stepping>). |
| Allow for calibration of only one toolhead | Finished | You don't need to calibrate all offsets to update z-offset of a nozzle, for switching nozzles. |
| Allow for configuration of nozzle calibration | Finished | If your nozzle doesn't fit the min mm for levelboard, you can set it higher. |

## Chamber and fans

| Feature | Status | Description |
| --- | --- | --- |
| Chamber heats with the bed (Pro Only) | Finished | Print start turns the chamber heater on together with the bed, without waiting for it, using the chamber temperature from the slicer's filament settings. |
| Chamber heat wait toggle | Finished | Controls whether M191 blocks until the chamber actually reaches target, or just sets the target and lets the print start heating in the background while early layers print (M141-like). Toggle with C5\_MISC\_CHAMBER\_WAIT\_ON / OFF. |
| Chamber filter (Pro Only) | Testing | With the **chamber\_filter** switch, the chamber loop fan runs at 100% during prints with ABS, ASA, PC, nylon and the like, and for 10 minutes after them and after heated-chamber prints. Off by default. From @Talasarian. See [How to toggle features](<https://opencreatorcfw.github.io/cfw/toggle-features/index.md#switches>). |
| Automatic Fan control for Heated Chamber (Pro Only) | Finished | Removes user fan control, and makes it automatically turn on when the chamber is set to something. |
| Turn off cooling fan when chamber heater is on (Pro Only) | Finished | While the chamber heater has a target, `M106 P2` runs only the chamber loop fan and leaves the chamber cooling fan off, saying `Chamber heater is on; chamber cooling fan left off` in the console, so cold air won't mess with the heated chamber. |
| Chamber fan follows the heater | Finished | The chamber heater fan turns off as soon as the chamber heater's target is cleared, instead of running until the chamber cools below 50 °C. |
| Chamber heater fan full speed toggle (Pro Only) | Finished | The chamber heater fan normally slows to half speed once the chamber is near its target. Turn on **chamber\_heat\_fan\_full** in Fans & Outputs (or C5\_MISC\_CHAMBER\_HEAT\_FAN\_FULL\_ON / OFF) to keep it at 90% whenever the chamber heater is on. The setting survives restarts. |
| Quieter board fans | Finished | The mainboard and power supply fans ramp with the board's temperature and the power supply's load instead of running at full speed whenever the printer is busy; see [Mainboard and power supply fans](<https://opencreatorcfw.github.io/reference/printer-features/sensors-and-safety/index.md#mainboard-and-power-supply-fans>). |
| MCU temperatures | Finished | The mainboard and toolhead board chips' temperatures show in Fluidd and Mainsail; see [MCU temperatures](<https://opencreatorcfw.github.io/reference/printer-features/sensors-and-safety/index.md#mcu-temperatures>). |

## Web interface and network

| Feature | Status | Description |
| --- | --- | --- |
| Full WebUI support | Finished | You can avoid using the touchscreen, and don't even need it in general. |
| OpenCreator Fluidd theme | Finished | An extra-dark Fluidd theme with the OpenCreator logo. Installed and updated with the config. |
| Sorted macros | Finished | OpenCreator's macros come in categories in Fluidd and Mainsail, on the printer and on an SBC, and new ones join them after an update. A layout of your own stays; see [Macro layout](<https://opencreatorcfw.github.io/reference/printer-features/first-time-setup/index.md#macro-layout-and-switches>). |
| Wired Ethernet | Finished | The printer only has Wi-Fi, but a USB Ethernet adapter (or Android USB tethering) gives it a wired connection, used instead of Wi-Fi while the cable is in; see [Wired Ethernet](<https://opencreatorcfw.github.io/reference/printer-features/network/index.md#wired-ethernet>). |
| Local name (mDNS) | Finished | Opens Fluidd or Mainsail at `opencreator.local` instead of the IP address. Off by default; see [Local name](<https://opencreatorcfw.github.io/reference/printer-features/local-name/index.md>). |
| SFTP over SSH | Finished | Transfer and manage files over SSH using SFTP, unlike stock firmware, which requires SCP for file transfers. |
| SSH login banner | Finished | Logging in over SSH shows the OpenCreator logo with the uptime, IP address, free space, installed plugins and printer model, and a coloured prompt that shows the current folder; see [Login banner](<https://opencreatorcfw.github.io/getting-started/installer/root-login/index.md#login-banner>). |

## Klipper on a Raspberry Pi or other SBC

| Feature | Status | Description |
| --- | --- | --- |
| Raspberry Pi Host support | Finished | Allowing to use a Raspberry Pi over the stock MIPS32 CPU, by tunneling the MCUs through the SoC through gadget mode USBs. |
| One machine: the SBC and the printer | Testing | They link by themselves over the USB cable. The printer's screen and camera set themselves up, and an update of the SBC updates the printer too; see [Link the SBC and the printer](<https://opencreatorcfw.github.io/cfw/rpi-klipper/link/index.md>). |
| Move Klipper | Testing | The `switchhost` macro moves Klipper from the printer to the SBC or back, with its settings and without the installer; see [Moving Klipper](<https://opencreatorcfw.github.io/cfw/rpi-klipper/link/index.md#moving-klipper>). |
| Same settings on the SBC and the printer | Testing | Once linked, the SBC copies its config changes, calibrations and tool offsets to the printer, so nothing is lost when Klipper moves. It starts after the tunnel has worked once, and never copies during a print; see [Keeping the settings the same](<https://opencreatorcfw.github.io/cfw/rpi-klipper/link/index.md#keeping-the-settings-the-same>). |
| Plugins on the SBC and the printer | Finished | Manage the plugins on both from either one, and let a plugin use both through a local API; see [Link the SBC and the printer](<https://opencreatorcfw.github.io/cfw/rpi-klipper/link/index.md>). |
| Wi-Fi beep fallback | Finished (Pi-tunnel) | On a board pinned to 4 tunnel ports (no buzzer port on the USB cable), or when that port doesn't answer, beeps go over the network once the SBC and the printer are [linked](<https://opencreatorcfw.github.io/cfw/rpi-klipper/link/index.md>). |

## Installing, updating and support

| Feature | Status | Description |
| --- | --- | --- |
| Every FlashForge firmware version | Finished | Installs on any FlashForge release, 1.7.8 up to the latest 2.0.2 (kernel 2.0.8), with no need to update or downgrade first. See [Supported FlashForge firmware](<https://opencreatorcfw.github.io/getting-started/installation-and-safety/index.md#supported-flashforge-firmware>). |
| Stock Feature Parity | Finished | Should have feature parity. |
| Kalico Support | Finished | On all installs, you install Kalico, a beefed up Klipper fork with features such as [MPC heater control](<https://opencreatorcfw.github.io/reference/printer-features/mpc/index.md>). |
| Removal of FlashForge services | Finished | You can completely disable FlashForge's things, and make it like it never existed. Full Orcaslicer with Moonraker Agent. |
| First-time setup dialog | In development | After installing, Fluidd, Mainsail and the screen walk you through pressure advance calibration, purging, Clog Detection and bed heat soak, point out the calibrations worth running (VFA on the printer; offsets, input shaper and VFA on an SBC), then point you to the Discord. Input shaper and PID come from FlashForge's calibration, imported on a first install. Shown until finished once; `C5_FIRST_SETUP` shows it again. |
| OpenCreator Updater | Finished | Updating **opencreator** in Moonraker's update manager pulls opencreator-fs; the updater on the printer (checking every 60 seconds) then merges the new config templates into your live config without clobbering values you've customized, updates OpenCreator's own files, brings Kalico to its branch's newest commit and flashes changed MCU firmware once the printer is idle. Uses a real three-way merge, so a conflicting change is left for you to resolve by hand (`<file>.conflict`) instead of guessed at or silently overwritten. Restart Klipper afterwards. Tunnel SBCs run the same updater each time Moonraker pulls opencreator-tunnel. See [Making the configs yours](<https://opencreatorcfw.github.io/cfw/configs-guide/updates/index.md#how-updates-treat-your-changes>). |
| Updater self-repair | Untested | `repair.sh` fixes "No git repo detected" in the update manager: starts git where it is missing, syncs to the official main branch, fixes `moonraker.conf`. |
| Early boot and recovery stick | Finished | OpenCreator boots from a file FlashForge updates don't overwrite, so it still starts (with Wi-Fi and SSH) when `app_startup.sh` breaks, and a `runRecovery.sh` on a USB stick runs before anything else to fix a printer that won't boot. A FlashForge update or rollback still boots stock. Safer than stock, where a broken `app_startup.sh` means opening the printer; see [Early boot and recovery stick](<https://opencreatorcfw.github.io/reference/early-boot/index.md>). |
| Support zip | Finished | A button on the touchscreen (or one command) packs recent logs, configs with secrets removed and system details into `support.zip` in the config folder; see [Getting help](<https://opencreatorcfw.github.io/cfw/support/index.md#getting-help>). |
| Maintenance reminder | Finished | Every 100 print hours, after a print, a dialog lists what to clean and lubricate, in Fluidd, Mainsail and on the touchscreen; see [Maintenance reminder](<https://opencreatorcfw.github.io/reference/printer-features/other-features/index.md#maintenance-reminder>). |
