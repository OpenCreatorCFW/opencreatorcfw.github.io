# Control and calibration

The page below Print in the sidebar has everything for working on the printer.

[![Tiles for Move, Extruder, Preheat, Fans, Fine Tune, Macros, Console and LED](<https://opencreatorcfw.github.io/assets/images/happyscreen/control.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/control.png>)

| Tile | What it does |
| --- | --- |
| Move | Homes and moves the head and the bed. A map of the bed lets you tap where the head should go |
| Extruder | Heats a tool and pushes or pulls filament |
| Preheat | Heats the nozzles, the bed and the chamber for a material, see [Preheat](<#preheat>) |
| Fans | The tile shows each fan you can control with its speed. The page sets them, and also lists the ones that run by themselves |
| Fine Tune | Speed, flow, Z offset and pressure advance |
| Macros | Your macro buttons. Hold one that has a small gear for its settings |
| Console | What Klipper says and when, and a line to send G-code |
| LED | A tap switches the light, holding it opens brightness and colour |

[![The extruder page](<https://opencreatorcfw.github.io/assets/images/happyscreen/extruder.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/extruder.png>) [![Preheat presets](<https://opencreatorcfw.github.io/assets/images/happyscreen/preheat.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/preheat.png>) [![The fans page](<https://opencreatorcfw.github.io/assets/images/happyscreen/fans.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/fans.png>)

[![Fine tuning](<https://opencreatorcfw.github.io/assets/images/happyscreen/finetune.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/finetune.png>) [![Macro buttons](<https://opencreatorcfw.github.io/assets/images/happyscreen/macros.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/macros.png>) [![The console](<https://opencreatorcfw.github.io/assets/images/happyscreen/console.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/console.png>)

**Plugins' tiles are here too** (HappyScreen 0.10.2), on pages after this one. Swipe sideways to get to them; the dots at the bottom show how many pages there are. They come by themselves when you turn a [plugin](<https://opencreatorcfw.github.io/happyscreen/plugins/index.md>) on.

**Hold a tile to change its colour.** The LED tile's colour is in the row of tiles in the same window.

[![Choosing a tile's colour](<https://opencreatorcfw.github.io/assets/images/happyscreen/tile-colours.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/tile-colours.png>)

## Preheat

The cards at the top show the heaters. The framed ones are heated when you tap a material: tap a card to include it or leave it out. At first that is the tool in use, the bed and the chamber.

- **Nozzle T0 to T3** are the printer's real toolheads, and any of them can be heated together. They stay in their docks. A printer with one nozzle shows a single **Nozzle**, however many filaments an ACE or another MMU feeds it.
- **Chamber** shows up on a printer with a chamber heater, such as the Creator 5 Pro. ABS/ASA warms it to 60 °C. A material without a chamber temperature turns it off.
- **Infinite preheat** keeps the heaters on until you turn them off. Without it, Klipper turns them off after its idle time, 10 minutes on OpenCreator. The motors stay on as well. It lasts until you switch it off or Klipper restarts; pausing and resuming a print also ends it on OpenCreator. Don't leave the printer alone with it.

From HappyScreen 0.9.5 on, the materials are PLA, PETG, ABS/ASA, PC/HT (275° nozzle, 110° bed, 65° chamber) and TPU, and you can change them under **Settings**, **Prints**, **Preheat temperatures**. Older versions can only change the temperatures there.

- Tap a temperature to change it.
- Tap a name to rename the material, move it or remove it.
- **Add a material** adds your own, and **Restore** brings the original ones back.

## Calibration

**Settings**, **Calibration** lists the printer's calibrations and what each is for.

[![The calibration page](<https://opencreatorcfw.github.io/assets/images/happyscreen/calibration.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/calibration.png>)

- On OpenCreator it uses OpenCreator's own menus. **Maintenance** shows the print hours since the last one and what to do; it also comes up by itself [every 100 print hours](<https://opencreatorcfw.github.io/reference/printer-features/other-features/index.md#maintenance-reminder>).
- On another Klipper printer it offers Klipper's calibrations that the printer is set up for: gantry level, Z tilt, bed screws, bed mesh, input shaper and the temperature tuning of nozzle and bed. It homes first when that is needed, and asks whether to save.
- **Choose calibrations** adds or removes any of them, or any other macro.

Nothing starts without asking, and nothing starts during a print.

## Switches

**Settings**, **Switches** turns the printer's options on and off, such as the purge line or bed leveling before a print. They are the switches Fluidd and Mainsail show, so a change in one is a change in all.

[![The switches page](<https://opencreatorcfw.github.io/assets/images/happyscreen/switches.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/switches.png>)
