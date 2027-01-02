# Printer features

OpenCreator keeps the Creator 5's four-tool hardware, calibration fixtures, camera and sensors available through Klipper, Fluidd or Mainsail, and the touchscreen. These pages describe the printer-facing features and the macros that control them.

| Page | What it covers |
| --- | --- |
| [First-time setup](<https://opencreatorcfw.github.io/reference/printer-features/first-time-setup/index.md>) | The welcome dialog, the calibration inherited from stock firmware, heater and input-shaper calibration, and the macro layout |
| [Menus](<https://opencreatorcfw.github.io/reference/printer-features/menus/index.md>) | The Fluidd, Mainsail and touchscreen dialogs for loading filament, calibration, meshing and VFA |
| [Calibration](<https://opencreatorcfw.github.io/reference/printer-features/calibration/index.md>) | Input-shaper graphs, the pressure-advance tests, and where to find tool and dock calibration |
| [MPC heater control](<https://opencreatorcfw.github.io/reference/printer-features/mpc/index.md>) | Steadier nozzle temperatures with Kalico's MPC: turning it on, calibrating, and going back to PID |
| [Flow calibration](<https://opencreatorcfw.github.io/reference/printer-features/flow-calibration/index.md>) | How the factory pressure-advance test drives the extruder, how the eBoard judges it, and how a result is selected |
| [Tool offsets and docks](<https://opencreatorcfw.github.io/reference/printer-features/tool-calibration/index.md>) | Nozzle X/Y/Z offsets, per-tool baby stepping, dock positions and pickup errors |
| [Cartographer bed scanning](<https://opencreatorcfw.github.io/reference/printer-features/cartographer/index.md>) | Scanning the bed with an optional Cartographer V4 eddy probe, for faster bed meshes |
| [Camera and timelapse](<https://opencreatorcfw.github.io/reference/printer-features/camera-and-timelapse/index.md>) | MJPEG streaming, experimental ustreamer, and Moonraker Timelapse |
| [Sensors and safety](<https://opencreatorcfw.github.io/reference/printer-features/sensors-and-safety/index.md>) | Clog detection, motion guard, MCU temperatures, and temperature- and load-controlled board fans |
| [Wired Ethernet](<https://opencreatorcfw.github.io/reference/printer-features/network/index.md>) | Supported USB network adapters, addressing, fallback to Wi-Fi, and kernel requirements |
| [Local name](<https://opencreatorcfw.github.io/reference/printer-features/local-name/index.md>) | Opening the printer at `opencreator.local` instead of its IP address (mDNS), off by default |
| [Power loss recovery](<https://opencreatorcfw.github.io/reference/printer-features/power-loss-recovery/index.md>) | Going on with a print after a power cut: what is saved, what happens, and the settings |
| [USB drive](<https://opencreatorcfw.github.io/reference/printer-features/usb-drive/index.md>) | Printing from a USB drive: formats, where the files show up, and when you can pull it out |
| [Other features](<https://opencreatorcfw.github.io/reference/printer-features/other-features/index.md>) | The VDS filament dryer, screen timeout, maintenance reminder, buzzer and MIDI playback |

For the automated sequence that uses these features at the beginning and end of a job, see [Print workflow](<https://opencreatorcfw.github.io/reference/print-workflow/index.md>). For switches that turn optional preparation and safety features on or off, see [How to toggle features](<https://opencreatorcfw.github.io/cfw/toggle-features/index.md>).
