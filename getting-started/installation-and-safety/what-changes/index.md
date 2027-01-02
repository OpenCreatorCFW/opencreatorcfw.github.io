# What changes on the printer

Almost everything goes on the writable `/usr/prog` and `/usr/data` partitions, next to the stock software. In FlashForge's own program folder only one file is replaced: the launcher `/usr/prog/PROGRAM/software/firmwareExe`. The stock one is kept as `/usr/data/opencreator/firmwareExe.stock`, and the installer's backup has another copy.

`/usr/prog` is under 1 GB, so every install also backs up and removes FlashForge's leftover update archives and all but the newest version folders in `/usr/prog/PROGRAM` (the stock startup runs the newest). Restore backup puts them back.

The new launcher is switched in by the very last install step. Until then the printer still boots FlashForge's firmware, so an install that stops halfway leaves a working stock printer. See [Boot and services](<https://opencreatorcfw.github.io/reference/architecture/boot-and-services/index.md>) for what the launcher starts, and [Printer-side layout](<https://opencreatorcfw.github.io/reference/architecture/printer-layout/index.md>) for where everything lives.

A few other files change too:

| What | Why | How it goes back |
| --- | --- | --- |
| `/usr/prog/logo.jpeg` | OpenCreator boot logo | Full rollback, or [by hand](<https://opencreatorcfw.github.io/getting-started/installation-and-safety/going-back-to-stock/index.md#restoring-the-stock-boot-logo>) |
| `/usr/prog/module/driver.sh` | The [early boot hook](<https://opencreatorcfw.github.io/reference/early-boot/index.md>) | Both rollbacks remove it |
| `/etc/passwd` and `/etc/profile.d/opencreator.sh` | The [root login](<https://opencreatorcfw.github.io/getting-started/installer/root-login/index.md>) and the [login banner](<https://opencreatorcfw.github.io/getting-started/installer/root-login/index.md#login-banner>) | Both rollbacks remove the banner hook; the login stays |

The installer also flashes OpenCreator's firmware onto the four MCU boards and updates the camera to FlashForge's camera firmware 1226. See [MCU firmware](<https://opencreatorcfw.github.io/reference/architecture/firmware-and-updates/index.md#mcu-firmware>).

For the complete component list and the differences between SoC and tunneled installs, see [What gets installed](<https://opencreatorcfw.github.io/getting-started/installer/what-gets-installed/index.md>). To undo these changes, use [Going back to stock](<https://opencreatorcfw.github.io/getting-started/installation-and-safety/going-back-to-stock/index.md>).
