# Feature status

## What the newer path aims to support

| Full custom firmware area | Goal | Status |
| --- | --- | --- |
| Base software | Maintain Creator 5 stock behavior in a community-developed Klipper host and MCU stack. | Finished |
| Installation and updates | Provide a tested CFW installation. | Finished |
| Tool selection | Configure T0 to T3 pickup, docking, and safety in host-side modules and macros. | Finished |
| Filament control | Integrate AFC standalone for toolchanger filament mapping, loading, and runout handling. | Finished |
| ACE Pro | Use an ACE Pro as another filament system, each slot feeding its own head, with auto feed and auto load. | Finished |
| ACE Pro multiplexing | Feed several ACE slots into one head and swap between them. | Testing |
| Web and touchscreen | Allow for switching filaments on the web. | Partial |
| Raspberry Pi host | Use USB gadget mode to tunnel Klipper communication from a Raspberry Pi running the Klipper host to the printer. | Finished |
| Extend stock features | Better VFA testing, stallguard and other similar improvements to software | Partial |

These are goals, and not all of them are finished. The ACE Pro works with auto feed and auto load, and its [multiplexing](<https://opencreatorcfw.github.io/cfw/ace/multiplexing/index.md>) is in testing. The Raspberry Pi tunnel is described in [OpenCreator for SBC](<https://opencreatorcfw.github.io/cfw/rpi-klipper/index.md>).

Gadget mode Klipper / RPI Klipper is very close to what AnyCubic's modding scene calls [Tunneled Vanilla Klipper](<https://github.com/Kobra-S1/vanilla-klipper-swu/blob/main/tunneled-klipper.md>) and a lot of initial inspiration was taken to go this route over direct MCU soldering, as it may not be possible on this board, as there has been no direct way (yet) to solder and allow USB passthrough for the MCUs.

For the component-by-component list, including partial and untested features, see [OpenCreator CFW Full Feature Set](<https://opencreatorcfw.github.io/cfw/cfwfeatures/index.md>). The main stack and its update behavior are introduced in [OpenCreator CFW](<https://opencreatorcfw.github.io/cfw/index.md>).
