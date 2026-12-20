# MTK G80 – Useful Things

A mini hub of tools and resources for the Samsung devices supported by
[LumiROM](https://github.com/LumiROM/LumiROM), all based on the MediaTek
Helio G80 (MT6769V): custom recoveries, kernels, Odin, ADB/Fastboot,
drivers and the small files you always end up needing.

## Supported devices

| Device | Models | Codename | Folder |
| --- | --- | --- | --- |
| Galaxy A32 | SM-A325F / SM-A325M | a32 | [devices/a32](devices/a32) |
| Galaxy A22 | SM-A225F | a22 | [devices/a22](devices/a22) |
| Galaxy M32 | SM-M325F | m32 | [devices/m32](devices/m32) |
| Galaxy F22 | SM-E225F | f22 | [devices/f22](devices/f22) |

## Common tools (all devices)

- [Samsung USB drivers](common/drivers)
- [Odin](common/odin) (Windows and Linux)
- [platform-tools / ADB](common/platform-tools)

## Per device

Each device folder contains its own recoveries, kernels and vbmeta.
**Only flash files from your own device folder** — recoveries, kernels
and vbmeta are not interchangeable between models, even though they
share the same SoC.

## Documentation

- [Flashing order and notes](docs/flashing.md)
- [How to capture logs](https://lumirom.qzz.io/logs/)

> Formerly `a32-useful-things`. GitHub redirects the old URL here.
