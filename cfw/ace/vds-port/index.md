# ACE 2 Pro on the VDS port

On the Creator 5 Pro, the socket under the right-hand spool holders can run an ACE 2 Pro over RS-485. Use a short adapter between the printer and the passive Anycubic 4-to-6-pin cable.

> [!WARNING]
>
> **The Anycubic plug fits the printer but the pinout differs**
>
> Plugging it straight in puts ground on a data line. Unplug both units from power before connecting them. Check continuity with the cable disconnected at both ends.

The ACE uses its own power supply. The adapter carries only GND, A+ and B−.

## Device sockets

Use the **upper** ACE socket. **Open** means leave the wire disconnected.

[![Creator 5 Pro socket, contact side, latch up. Top row open and ground. Bottom row A+ and B−.](<https://opencreatorcfw.github.io/assets/images/ace/vds-port.svg>)](<https://opencreatorcfw.github.io/assets/images/ace/vds-port.svg>) [![Upper ACE 2 Pro socket, contact side, latch left. Top row A+ and open. Middle row B− and ground. The bottom row is unused.](<https://opencreatorcfw.github.io/assets/images/ace/ace-socket.svg>)](<https://opencreatorcfw.github.io/assets/images/ace/ace-socket.svg>)

## Anycubic cable

Use the passive 4-to-6-pin cable shown under [Kobra S1 Max in Anycubic’s guide](<https://wiki.anycubic.com/en/fdm-3d-printer/ace-2-pro/compatibility-guide-for-other-models#kobra-s1-max>).

[![Passive Anycubic 4-to-6-pin signal cable with both ends visible.](<https://opencreatorcfw.github.io/assets/images/ace/anycubic-passive-cable.png>)](<https://opencreatorcfw.github.io/assets/images/ace/anycubic-passive-cable.png>)

[![Original Anycubic cable. Four-pin plug on the left and six-pin plug on the right, contact sides facing you, latches up.](<https://opencreatorcfw.github.io/assets/images/ace/anycubic-plugs.jpg>)](<https://opencreatorcfw.github.io/assets/images/ace/anycubic-plugs.jpg>)

[![Six-pin ACE plug, contact side, latch up. Both cavities on the right are empty.](<https://opencreatorcfw.github.io/assets/images/ace/anycubic-six-pin.jpg>)](<https://opencreatorcfw.github.io/assets/images/ace/anycubic-six-pin.jpg>)

Signal names are inferred from the ACE 2 Pro socket. VCC is unconfirmed.

Passive cable · Contact side · Latches up

## DIY adapter

### Choosing the extension

Use a **4-pin Micro-Fit 3.0 extension** with a 2×2 plug and socket. Tested with the QWORK WD46465 (1 m, ACE Pro / Kobra 3).

[![Four-pin extension with the plug and ferrite bead on the left and the socket on the right.](<https://opencreatorcfw.github.io/assets/images/ace/four-pin-extension.png>)](<https://opencreatorcfw.github.io/assets/images/ace/four-pin-extension.png>)

The extension should be wired straight through, pin for pin.

Straight-through extension · Contact side · Latches up

### Cutting and labelling the wires

The adapter needs three crossover connections from plug to socket (3 → 2, 1 → 4, 2 → 3). Cut **only the extension**.

1. Disconnect both ends and cut between the connectors, clear of the ferrite bead.
2. Remove a short section of each outer jacket and strip the four wires on each half.

[![The QWORK extension cut into two halves with four wires exposed on each side.](<https://opencreatorcfw.github.io/assets/images/ace/cut-extension.jpg>)](<https://opencreatorcfw.github.io/assets/images/ace/cut-extension.jpg>)

Use a multimeter in continuity mode to match each wire to its pin. Label each end by pin number. **Wire colours vary.**

### Joining the wires

Slide the heat-shrink tubing on first. From the plug to the socket, join **3 → 2** (GND), **1 → 4** (B−) and **2 → 3** (A+). **Cap plug pin 4 and socket pin 1 separately.** Insulate each splice and fit a larger sleeve over the joint for strain relief.

Crossover adapter · Contact side · Latches up

### Checking the complete cable

Connect the Anycubic cable to the adapter with both devices disconnected. From the printer plug to the ACE plug, only **3 → 2** (GND), **1 → 5** (B−) and **2 → 4** (A+) should have continuity. Check for shorts and make sure both **Open** contacts are isolated.

Complete cable · Contact side · Latches up

## Configuration

The [FlashForge VDS dryer](<https://opencreatorcfw.github.io/reference/printer-features/other-features/index.md#filament-dryer-vds>) uses the same port. Leave its include disabled, then [turn on the ACE 2 Pro](<https://opencreatorcfw.github.io/cfw/ace/index.md#turning-it-on>) and restart Klipper.

With `serial_port: auto`, as shipped, Klipper looks on USB first. If the ACE 2 Pro isn't there, it asks for one on this port. `AFC.log` then says `ACE2 autodetect: /dev/ttyS3 (VDS port)`.

- **Nothing found:** set [`serial_port`](<https://opencreatorcfw.github.io/cfw/ace/configuration/index.md#the-unit>) to `/dev/ttyS3` in `ace/ace-2-pro.cfg`. Older versions of Klipper always need this.
- **The port isn't asked** while the VDS dryer is turned on, or when Klipper runs on an SBC.
- **With another ACE 2 Pro on USB,** this one is numbered after it: `ace_index: 2`. See [Several ACEs](<https://opencreatorcfw.github.io/cfw/ace/several/index.md>).

## Tested setup

Tested on a Creator 5 Pro running OpenCreator 0.2.3-211 ([opencreator-fs `ac8abe22` on branch `main`](<https://github.com/FlashForge-C5-Modding-Group/opencreator-fs/commit/ac8abe221b1bb48d631df1a8af35bad3624dc586>), [Kalico `2f1af8af7` on branch `something`](<https://github.com/FlashForge-C5-Modding-Group/kalico/commit/2f1af8af75d3b6c48a4331d8e199b9ac75222f37>)) with ACE 2 Pro firmware V1.1.31.

At 230400 baud, the ACE responded to discovery and returned 10 status replies with valid checksums. Moonraker reported temperature and humidity after a restart. This test covered communication only.
