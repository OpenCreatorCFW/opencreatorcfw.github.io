# Everyday use and recovery

## Updates that keep your changes

Your configs are plain Klipper files you're free to edit. An update merges into them with a three-way merge instead of overwriting them: your edits and your calibration (`SAVE_CONFIG`) stay. When an update and your edit touch the same lines, your file is left alone and the update waits beside it as `<file>.conflict` for you to merge. The same update also brings Kalico and the MCU firmware along, so they never fall out of step with the configs. See [Making the configs yours](<https://opencreatorcfw.github.io/cfw/configs-guide/index.md>).

## Switches instead of editing macros

Purge, the purge line, bed leveling, bed soak, clog detection, door notifications, quiet mode and more are switches in Fluidd's **Fans & Outputs** (or Mainsail's **Miscellaneous**). They keep their setting across restarts, and a slicer can override them for one print. See [How to toggle features](<https://opencreatorcfw.github.io/cfw/toggle-features/index.md>).

## Recovery when it won't boot

OpenCreator starts from a file FlashForge updates don't overwrite, so a broken `app_startup.sh` doesn't mean opening the printer. A `runRecovery.sh` on a USB stick runs before anything else. See [Early boot and recovery stick](<https://opencreatorcfw.github.io/reference/early-boot/index.md>).

## Plugins

Add-ons with their own Klipper modules, macros and Moonraker components install with one command, `oc-plugin`, and update through Moonraker like everything else. See [Plugins](<https://opencreatorcfw.github.io/reference/plugins/index.md>).

## From the printer to a Raspberry Pi and back

Move Klipper to a Raspberry Pi for more power, or back to the printer when you want to. Link the two, and the Pi keeps the printer's own config and calibrations up to date, so going back doesn't mean calibrating again. See [Link the SBC and the printer](<https://opencreatorcfw.github.io/cfw/rpi-klipper/link/index.md>).

## Easy support

A button on the touchscreen, or one command, packs the recent logs, your configs (with passwords, tokens and URLs removed) and system details into `support.zip`. Send that and we can see what happened. See [Getting help](<https://opencreatorcfw.github.io/cfw/support/index.md#getting-help>).

## Full installer

Instead of picking afterwards, or not being able to pick at all, our installer environment will allow you to pick what you like, before it even installs, and if your printer breaks but can still access USB drives, you can use our installer to fix any problems, over SSH.

The installation choices and recovery options are covered in the [OpenCreator Installer](<https://opencreatorcfw.github.io/getting-started/installer/index.md>) guide. For the main firmware and hardware differences, return to [The difference with OpenCreator](<https://opencreatorcfw.github.io/cfw/different/index.md>).
