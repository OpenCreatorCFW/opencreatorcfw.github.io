# How to toggle features

Most OpenCreator CFW features are switches you can turn on or off. They are virtual switches: they look like outputs in the web UI, but they drive no pin. Print start, print end and the rest of the firmware read them. Each one keeps its setting across Klipper restarts and reboots.

| Page | What it covers |
| --- | --- |
| [Per-print overrides and defaults](<https://opencreatorcfw.github.io/cfw/toggle-features/print-start-and-defaults/index.md>) | Overriding switches from the slicer, where states are saved, and changing shipped defaults |
| [Purge wipe and door notifications](<https://opencreatorcfw.github.io/cfw/toggle-features/purge-wipe-and-doors/index.md>) | Setting up the wipe pad and configuring door alerts |

[![Fluidd with the OpenCreator macro groups and the switches under Fans & Outputs](<https://opencreatorcfw.github.io/assets/images/fluidd-macros-switches.png>)](<https://opencreatorcfw.github.io/assets/images/fluidd-macros-switches.png>)

## Ways to change a switch

Open the dashboard and find the **Fans & Outputs** card. Every switch is listed there by name.

The switches are on the dashboard under **Miscellaneous**.

Each switch has a pair of macros, for example `C5_MISC_PURGE_ON` and `C5_MISC_PURGE_OFF`. In Fluidd they are grouped under *Misc* on the Macros card. They print every switch's state when they finish (the chamber heater fan pair is the exception; it only answers for itself).

Any switch can be set from the console with `SET_PIN`:

```
SET_PIN PIN=purge_line VALUE=0
```

Klipper answers `Creator 5 purge_line disabled` (or `enabled`). Any `VALUE` above 0 turns a switch on. `C5_MISC` lists the state of every switch, then the doors.

## Switches

| Switch | Default | Macros | What it does |
| --- | --- | --- | --- |
| **flow\_calibration** | No effect | None | Disabled for now: print start ignores it, whatever it is set to. It was FlashForge's pressure advance test, which is very inaccurate. Calibrate [pressure advance](<https://opencreatorcfw.github.io/reference/printer-features/calibration/index.md>) yourself instead. |
| **purge** | On | `C5_MISC_PURGE_ON` / `_OFF` | Purges each prepared tool into the bucket at print start. With this off, tool preparation is skipped. |
| **purge\_line** | On | `C5_MISC_PURGE_LINE_ON` / `_OFF` | The KAMP purge line drawn in front of the print, just before it starts. Separate from **purge**. |
| **purge\_line\_all\_tools** | Off | `C5_MISC_PURGE_LINE_ALL_TOOLS_ON` / `_OFF` | With **purge\_line** on, every tool the print uses draws its own purge line at its own temperature, not only the first. This puts a thin layer at the front of the plate. Needs Kalico. See [Print Workflow](<https://opencreatorcfw.github.io/reference/print-workflow/index.md>). |
| **purge\_wipe** | Off | `C5_MISC_PURGE_WIPE_ON` / `_OFF` | Wipes the nozzle on a pad beside the purge spot after each purge. The pad ships set for the X265 wiper mod. See [Purge wipe pad](<https://opencreatorcfw.github.io/cfw/toggle-features/purge-wipe-and-doors/index.md#purge-wipe-pad>). |
| **bed\_leveling** | On | `C5_MISC_BED_LEVEL_ON` / `_OFF` | Probes a fresh bed mesh before each print. Uses KAMP if slicer settings are correct. Off loads the saved `default` mesh instead. |
| **bed\_soak** | Off | `C5_MISC_BED_SOAK_ON` / `_OFF` | Once the bed is hot, waits before homing Z and the bed mesh, so the plate stops warping first. 2 minutes unless you [change the time](<https://opencreatorcfw.github.io/cfw/toggle-features/print-start-and-defaults/index.md#bed-soak-time>). Skipped when the bed target is below 45 °C. |
| **clog\_detection** | Off | `SET_PIN PIN=clog_detection` | Pauses the print when a tool's filament wheel stops turning while filament is loaded. If you get false positives, turn it off. It has no macro pair. |
| **runout\_delay** | Off | `C5_MISC_RUNOUT_DELAY_ON` / `_OFF` | When a tool runs out, keeps printing on the filament still between its runout sensor and the nozzle, leaving about 130 mm to pull out (`runout_sensor_to_nozzle_distance` and `runout_remaining_length` per tool in `printer.afc-standalone.cfg`, measured on T1). Then the tool docks and the empty carriage waits at the bed centre; **Load** picks it up, purges and resumes. Off: the runout stops the print 10 s after the sensor clears and waits at the purge bucket. With a backup tool set in AFC, either way switches to it. |
| **lower\_bed\_on\_end** | Off | `C5_MISC_LOWER_BED_ON_END_ON` / `_OFF` | After docking at print end, lowers the bed to `lower_bed_z` (246 shipped; 256 is the bottom) at `lower_bed_speed` (10 mm/s), so the plate is easy to take out. |
| **dock\_on\_cancel** | On | `C5_MISC_DOCK_ON_CANCEL_ON` / `_OFF` | On: cancelling an active print docks the attached tool (and runs **park\_carriage\_on\_end**). Off: a cancel leaves the tool on the head and skips carriage parking; a normal print end still docks. |
| **park\_carriage\_on\_end** | Off | `C5_MISC_PARK_CARRIAGE_ON_END_ON` / `_OFF` | After docking at print end, moves the empty carriage to `park_x` / `park_y` (5, 250: back left), away from the docks. It first moves inboard of the docks. |
| **gentle\_toolchange** | Off | `C5_MISC_GENTLE_TOOLCHANGE_ON` / `_OFF` | Softer tool changes, about 4 seconds instead of 3. Caps the speed between the docks at 250 mm/s, into and out of them at 60 mm/s, and the acceleration at 10000 mm/s² (`gentle_toolchange_speed`, `gentle_toolchange_contact_speed` and `gentle_toolchange_accel` in `printer.creator5.cfg`). The print speed (`M220`, the speed slider) applies to these changes too, up to the speed of a normal change. It can be switched during a print; the next change uses it. Needs Kalico. |
| **chamber\_wait** | Off | `C5_MISC_CHAMBER_WAIT_ON` / `_OFF` | On: print start heats the chamber and waits for it before homing, so Z is homed at chamber temperature, and `M191` waits for the chamber to reach temperature. Off: it sets the target and the print carries on while the chamber heats. |
| **chamber\_filter** (Pro) | Off | `C5_MISC_CHAMBER_FILTER_ON` / `_OFF` | Runs the chamber loop fan at 100% for the whole print with ABS, ASA, PC, nylon and other high-temperature filament. In any other print with a chamber temperature, it turns the fan on at print start and the slicer takes over from there. Either way the exhaust and cooling fans are off while the print starts, and the loop fan runs for 10 more minutes after the print. Needs Kalico. New, so tell us how it goes. |
| **door\_notify** | Off | `C5_MISC_DOOR_NOTIFY_ON` / `_OFF` | When a door is opened during a print, or a print starts with one open, shows an error pop-up in Fluidd and Mainsail and beeps. See [Door notifications](<https://opencreatorcfw.github.io/cfw/toggle-features/purge-wipe-and-doors/index.md#door-notifications>). |
| **quiet\_mode** | Off | `C5_MISC_QUIET_MODE_ON` / `_OFF` | Silences the buzzer for anything that uses `BEEP` (startup, print start and print end tunes, door notifications). |
| **chamber\_heat\_fan\_full** (Pro) | Off | `C5_MISC_CHAMBER_HEAT_FAN_FULL_ON` / `_OFF` | Keeps the chamber heater fan at 90% while the chamber heater is on, instead of dropping it to 50% within 1.5 °C of the target. |
| **host\_pressure\_advance** (PA BRANCH ONLY INDEV) | Off | `C5_MISC_HOST_PRESSURE_ADVANCE_ON` / `_OFF` | Runs the host pressure advance test at print start, see [Host pressure-advance test](<https://opencreatorcfw.github.io/reference/printer-features/calibration/index.md#host-pressure-advance-test-opencreator-experimental>). |

A switch that can't be turned on right now refuses with the reason. For example, **purge\_wipe** refuses when the saved pad is outside the area the head can reach.
