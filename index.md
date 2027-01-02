[![OpenCreator logo](<https://opencreatorcfw.github.io/assets/logo.svg>)](<https://opencreatorcfw.github.io/assets/logo.svg>)

[**Beta 3** is out: see what's new](<https://opencreatorcfw.github.io/beta-3/index.md>)

# Your Creator 5, unlocked.

OpenCreator is modern, open-source Klipper firmware for the FlashForge Creator 5 and Creator 5 Pro.

A touchscreen that runs its own apps, prints that survive a power cut, full control from your browser and AI print monitoring, all on the hardware you already own.

[Get started](<https://opencreatorcfw.github.io/getting-started/index.md>) [Latest release](<https://github.com/FlashForge-C5-Modding-Group/OpenCreator/releases/latest>) [Discord](<https://discord.gg/RsdkqDtfww>)

[![HappyScreen on the printer's touchscreen during a print](<https://opencreatorcfw.github.io/assets/images/happyscreen/home-printing.png>)](<https://opencreatorcfw.github.io/happyscreen/index.md> "HappyScreen, the touchscreen")

**4 of 4**Boards on open firmware, built from source

**54–59%**Less motor ripple, on the printer we tested

**0**FlashForge apps or cloud services running

**13**Languages on the touchscreen

## A modern printer, without buying a new one

The Creator 5 came out in 2026, and the hardware is there. FlashForge's software just leaves features out. OpenCreator adds them.

- **A touchscreen that's nice to use**

  ---

  [HappyScreen](<https://opencreatorcfw.github.io/happyscreen/index.md>) has previews of your prints, light and dark mode, smooth scrolling and a home page you arrange yourself.

  [![HappyScreen's control page with coloured tiles](<https://opencreatorcfw.github.io/assets/images/happyscreen/control.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/control.png>)
- **Everything from your browser**

  ---

  Fluidd or Mainsail on any phone or computer at home: camera, files, macros, timelapses and every setting. No app and no account.
- **AI that watches your print**

  ---

  [Creator 5 AI](<https://opencreatorcfw.github.io/reference/plugins/catalog/index.md>) looks for failures and can pause the print. It runs on the printer itself, not in a cloud. An optional plugin.
- **Faster tool changes**

  ---

  As little as 3 seconds, where stock takes about 6. [Watch it](<https://opencreatorcfw.github.io/cfw/different/index.md#up-to-2x-faster-toolchanges>)

  **OpenCreator****3 s****Stock****6 s**
- **Quieter, smoother motors**

  ---

  The mainboard cancels each motor's own ripple as it moves. The printer [calibrates it by itself](<https://opencreatorcfw.github.io/reference/motor-noise/index.md>) in about 5 minutes.
- **Updates that keep your settings**

  ---

  Update from the web page. New configs are merged into yours, and what you changed [stays changed](<https://opencreatorcfw.github.io/cfw/configs-guide/updates/index.md>), down to the firmware on every board.
- **OrcaSlicer knows what's loaded**

  ---

  Stock only syncs filament with Flash Studio, and without brands. Here you set each tool's material, colour and brand, any brand, and they sync to OrcaSlicer like with an AMS. If you have an [ACE Pro](<https://opencreatorcfw.github.io/cfw/ace/index.md>), it works too.

  [![HappyScreen's filament page with a spool for each of the four heads](<https://opencreatorcfw.github.io/assets/images/happyscreen/filament-heads.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/filament-heads.png>)
- **Tuned on the printer**

  ---

  Input shaper with its graphs, MPC heater tuning and offsets for a single nozzle, [without a PC](<https://opencreatorcfw.github.io/reference/printer-features/calibration/index.md>).
- **Plugins**

  ---

  Remote access, notifications, Spoolman and more from a [catalog](<https://opencreatorcfw.github.io/reference/plugins/catalog/index.md>), each with one command. Or write your own.
- **Open, with people behind it**

  ---

  [Every repository](<https://opencreatorcfw.github.io/reference/project-layout/index.md>) is on GitHub, and developers and owners talk on [Discord](<https://discord.gg/RsdkqDtfww>).
- **Your own apps on the touchscreen**

  ---

  Games, tools, whatever you can write: HappyScreen runs it on its own pages. Write it once in [Lua or Python](<https://opencreatorcfw.github.io/happyscreen/plugins/index.md#write-once-run-everywhere>), and the same files run on a Creator 5, a Raspberry Pi and more. For full speed there are [native C and C++ apps](<https://opencreatorcfw.github.io/happyscreen/plugins/index.md#native>), on the same pages.

  [![A Benchy in front of a sunset, painted in a Python app on the touchscreen](<https://opencreatorcfw.github.io/assets/images/happyscreen/plugin-paint.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/plugin-paint.png>)
- **Prints survive a power cut**

  ---

  When the power is back, the bed is kept hot and the printer asks whether to [go on with the print](<https://opencreatorcfw.github.io/reference/printer-features/power-loss-recovery/index.md>).

## Pick your edition

- **[OpenCreator CFW](<https://opencreatorcfw.github.io/cfw/index.md>)**

  ---

  Replaces FlashForge's software with Kalico, Moonraker and a web UI on the printer's own computer. The full feature set.
- **[OpenCreator for SBC](<https://opencreatorcfw.github.io/cfw/rpi-klipper/index.md>)**

  ---

  The same stack on a Raspberry Pi or other SBC, for more speed and room than the printer's MIPS board.
- **[OpenCreator Legacy](<https://opencreatorcfw.github.io/legacy/index.md>)**

  ---

  Keeps the stock experience and adds comforts like a better camera. A slight change that really doesn't do much.

> [!WARNING]
>
> **Beta software**
>
> OpenCreator CFW is a beta: expect the odd bug, and know how to go back to stock. What you've seen in reviews, videos or anywhere outside this wiki may be out of date or different. The installer can [restore your backup or roll back to stock](<https://opencreatorcfw.github.io/getting-started/installer/restore-and-rollback/index.md>), and a [recovery stick](<https://opencreatorcfw.github.io/reference/early-boot/index.md#recovery-stick>) runs a script of yours at boot even when startup is broken.

Not sure which one? [Is OpenCreator CFW for you?](<https://opencreatorcfw.github.io/getting-started/is-cfw-for-you/index.md>) walks through what you gain and what you give up. The [feature list](<https://opencreatorcfw.github.io/cfw/cfwfeatures/index.md>) and [status and roadmap](<https://opencreatorcfw.github.io/project/status-and-roadmap/index.md>) show what's finished and what's still in testing.

## On the printer

[![OpenCreator boot logo on the Creator 5 screen](<https://opencreatorcfw.github.io/assets/images/oc-boot-logo.jpg>)](<https://opencreatorcfw.github.io/assets/images/oc-boot-logo.jpg> "Boot logo") [![HappyScreen's file list with a preview of each print](<https://opencreatorcfw.github.io/assets/images/happyscreen/files.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/files.png> "HappyScreen files") [![HappyScreen during a print, with progress, temperatures and a pause button](<https://opencreatorcfw.github.io/assets/images/happyscreen/printing.png>)](<https://opencreatorcfw.github.io/assets/images/happyscreen/printing.png> "HappyScreen printing")

> [!CAUTION]
>
> **Warranty and responsibility**
>
> OpenCreator's team and contributors take no responsibility for damage, wear or anything else that happens to your printer. If you brick or break it, that's on you, and installing mods may void your warranty. Be careful!
