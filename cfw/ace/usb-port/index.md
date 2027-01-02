# ACE 2 Pro on the USB port

Use the **left USB-A port** on the Creator 5 Pro and the **upper six-pin socket** on the ACE 2 Pro. The ACE uses its own power supply. This setup leaves the right-hand [VDS port](<https://opencreatorcfw.github.io/cfw/ace/vds-port/index.md>) free.

Choose the adapter that matches your Anycubic cable:

- **K3 USB-to-RS485 cable** — use the [ready-made multiACE adapter](<#ready-made-multiace-adapter>). No wiring required.
- **Passive 4-to-6-pin cable** — build the [DIY Waveshare adapter](<#diy-waveshare-adapter>). This is the setup tested on the Creator 5 Pro.

## Ready-made multiACE adapter

The [multiACE USB adapter](<https://postapocalyptic-diy.com/shop/>) connects USB-A to a Molex Micro-Fit 3.0 (2×2) connector. The [Anycubic ACE 2 Pro USB-to-RS485 signal cable](<https://store.anycubic.com/products/usb-to-rs485-signal-cable>) (K3) provides the conversion and is sold separately.

The [multiACE cable guide](<https://postapocalyptic-diy.com/ace-pro-1-2-cable-guide/>) specifies ACE 2 Pro firmware 1.1.31 or later.

With both devices off, plug the **four-pin end of the K3 cable** into the multiACE adapter. Align the latch with the catch as shown below.

Micro-Fit 3.0 · Contact sides · Latches up

Continue with [Connecting the ACE](<#connecting-the-ace>).

## DIY Waveshare adapter

### Parts

- [Waveshare USB TO RS485 (B)](<https://www.waveshare.com/usb-to-rs485-b.htm>) (CH343G)
- A [four-wire extension](<#four-wire-extension>) with a 2×2 plug and socket
- The [passive Anycubic 4-to-6-pin cable](<https://opencreatorcfw.github.io/cfw/ace/vds-port/index.md#anycubic-cable>)

[![Waveshare USB TO RS485 (B) with the USB plug on the left and GND, A+ and B− terminals on the right.](<https://opencreatorcfw.github.io/assets/images/ace/waveshare-b.png>)](<https://opencreatorcfw.github.io/assets/images/ace/waveshare-b.png>)

### Four-wire extension

Use a **four-wire Micro-Fit 3.0 extension** with a 2×2 plug and socket. Tested with the QWORK WD46465 (1 m, ACE Pro / Kobra 3).

[![Four-pin extension with the plug and ferrite bead on the left and the socket on the right.](<https://opencreatorcfw.github.io/assets/images/ace/four-pin-extension.png>)](<https://opencreatorcfw.github.io/assets/images/ace/four-pin-extension.png>)

The extension should be wired straight through, pin for pin.

Straight-through extension · Contact side · Latches up

### Cutting the extension

Disconnect both devices from power and unplug the converter. Cut **only the extension**, clear of the ferrite bead. Keep the **socket half** that accepts the Anycubic plug.

[![The QWORK extension cut into two halves with four wires exposed on each side.](<https://opencreatorcfw.github.io/assets/images/ace/cut-extension.jpg>)](<https://opencreatorcfw.github.io/assets/images/ace/cut-extension.jpg>)

### Wiring the adapter

Strip a short section of the socket cable’s outer jacket. Use a multimeter in continuity mode to label each wire by socket pin number. **Wire colours vary.**

Waveshare terminals · Socket contact side · Latch up

With the USB plug on the left, connect the screw terminals from top to bottom to **2 (GND), 3 (A+) and 4 (B−)**. Insulate the wire from **pin 1** separately. Plug the passive Anycubic cable directly into this socket, without the VDS crossover adapter.

[![Waveshare screw terminals with three wires attached. The fourth wire still needs insulation.](<https://opencreatorcfw.github.io/assets/images/ace/waveshare-terminals.jpg>)](<https://opencreatorcfw.github.io/assets/images/ace/waveshare-terminals.jpg>)

### Checking the complete cable

Unplug the green terminal block from the converter. Check continuity from each screw to the loose six-pin plug. Only **GND → 2**, **A+ → 4** and **B− → 5** should conduct. Pin 1 must be isolated. Positions 3 and 6 are empty.

Complete cable · ACE plug contact side · Latch up

After the continuity check, refit the Waveshare terminal block.

## Connecting the ACE

With both devices off, plug the USB-A end of your adapter into the printer’s **left USB port**. Insert the six-pin plug into the **upper** ACE socket with its latch on the **left**. Power on both devices.

[![Six-pin plug viewed from the contact side with its latch up.](<https://opencreatorcfw.github.io/assets/images/ace/anycubic-six-pin.jpg>)](<https://opencreatorcfw.github.io/assets/images/ace/anycubic-six-pin.jpg>) [![ACE 2 Pro host socket, contact side, latch recess on the left.](<https://opencreatorcfw.github.io/assets/images/ace/ace-socket.svg>)](<https://opencreatorcfw.github.io/assets/images/ace/ace-socket.svg>)

## Configuration

[Enable the ACE 2 Pro](<https://opencreatorcfw.github.io/cfw/ace/index.md#turning-it-on>) and set these options in the existing `[AFC_ACE2 ACE_1]` section of `ace/ace-2-pro.cfg`.

```
serial_port: auto
baud_rate: 230400
```

If automatic detection fails or several CH34x devices are connected, set [`serial_port`](<https://opencreatorcfw.github.io/cfw/ace/configuration/index.md#the-unit>) to the converter’s device path. Restart Klipper and run [`AFC_ACE_STATUS UNIT=ACE_1`](<https://opencreatorcfw.github.io/cfw/ace/commands/index.md>) to check the four slots.

## Tested setup

The socket wiring was checked by continuity and the Waveshare adapter communicated with an ACE 2 Pro on a Creator 5 Pro. The firmware versions for that USB test were not recorded.

These settings follow OpenCreator 0.2.3-211 ([opencreator-fs `ac8abe22` on branch `main`](<https://github.com/FlashForge-C5-Modding-Group/opencreator-fs/commit/ac8abe221b1bb48d631df1a8af35bad3624dc586>), [Kalico `2f1af8af7` on branch `something`](<https://github.com/FlashForge-C5-Modding-Group/kalico/commit/2f1af8af75d3b6c48a4331d8e199b9ac75222f37>)).
