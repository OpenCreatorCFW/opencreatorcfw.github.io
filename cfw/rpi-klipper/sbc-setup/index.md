# Set up the SBC

Check the [hardware requirements and caveats](<https://opencreatorcfw.github.io/cfw/rpi-klipper/index.md#requirements>), and install OpenCreator's Tunneled mode [on the printer](<https://opencreatorcfw.github.io/cfw/rpi-klipper/printer-setup/index.md>) first.

## Installation

1. Plug in the SBC through the Gadget Mode port (USB-C on RPi 4/5, power micro USB for Zero 2 W).
2. Install the software:

As your normal user (not root):

```
curl -fsSL https://raw.githubusercontent.com/FlashForge-C5-Modding-Group/opencreator-tunnel/main/pi/install.sh | sh
```

This installs, in order: the tunnel repository, Fluidd, Moonraker, Kalico, the printer config, the [OpenCreator Updater](<#opencreator-updater>), [plugins](<https://opencreatorcfw.github.io/cfw/rpi-klipper/touchscreen/index.md#plugins>) and the USB gadget service. An existing `printer.cfg` is left alone. On a first install, reboot afterwards so the USB gadget comes up.

1. Set up Klipper (or Kalico), Moonraker, and Fluidd/Mainsail (Fluidd recommended).
2. Clone [opencreator-tunnel](<https://github.com/FlashForge-C5-Modding-Group/opencreator-tunnel>).
3. Run `sudo sh pi/setup-gadget.sh` to install the gadget service if on RPi 3B+, 4, 5 or Zero 2 W. On another SBC, set up a gadget tunnel based on that service.
4. Copy the configs from `pi/config` into `~/printer_data/config`.
5. For [plugins](<https://opencreatorcfw.github.io/cfw/rpi-klipper/touchscreen/index.md#plugins>), run `sh pi/plugin-manager/install.sh` as your normal user.
6. Reboot, then restart the firmware for Klipper. It should connect if you did the printer first.

## What happens by itself

A few minutes after both are on, the SBC and the printer [link by themselves](<https://opencreatorcfw.github.io/cfw/rpi-klipper/link/index.md>) over the USB cable. Then:

- the printer's screen shows the SBC, and its camera is in the web page;
- an update of the SBC updates the printer too;
- `switchscreen` changes the printer's screen, and `switchhost` moves Klipper back to the printer.

If the printer ran OpenCreator in SoC mode before, run `OC_CONFIG_SYNC FROM=PRINTER` once to bring its calibrations over.

## OpenCreator Updater

An "opencreator-updater" entry in Fluidd's update manager. One click pulls the latest config and Klipper, and merges config changes into yours without overwriting values you customized. A change that conflicts with yours is written next to the file as `<file>.conflict` for you to look at, never into the live config.

> [!TIP]
>
> **Fluidd says \\"No git repo detected\\" for opencreator-updater**
>
> Run the repair script as your normal user:
>
> ```
> sh ~/opencreator-tunnel/pi/opencreator-updater/repair.sh
> ```
>
> It works wherever the repository is, starts git in a copied folder that has none, syncs to the official `main` branch (local edits are stashed, not deleted), fixes the `moonraker.conf` section and restarts Moonraker.

Once the two are [linked](<https://opencreatorcfw.github.io/cfw/rpi-klipper/link/index.md#updating-both>), this updates the printer as well. Until then it's a separate step; see [Updating the printer side](<https://opencreatorcfw.github.io/cfw/rpi-klipper/printer-setup/index.md#updating-the-printer-side>).

## OpenCreator Fluidd theme

An extra-dark Fluidd theme with the OpenCreator logo and orange accents is installed into `~/printer_data/config/.fluidd-theme/`. It is made for Fluidd's dark mode. To go back to stock Fluidd, delete or rename `.fluidd-theme/custom.css` and reload the page.

For configuration merge behavior and resolving a `.conflict` file, see [How updates treat your changes](<https://opencreatorcfw.github.io/cfw/configs-guide/updates/index.md#how-updates-treat-your-changes>).
