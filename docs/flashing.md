# Flashing order and notes

Typical order when installing a custom recovery / ROM on these devices:

1. Unlock the bootloader.
2. Flash the disabled vbmeta for **your** device (`devices/<model>/vbmeta`).
3. Flash a custom recovery for **your** device (`devices/<model>/recoveries`).
4. Boot into recovery and flash the ROM.

> Only flash files from your own device folder. Recoveries, kernels and
> vbmeta are not interchangeable between models, even though they share
> the same SoC.

If something goes wrong, capture logs before asking for help:
<https://lumirom.qzz.io/logs/>
