Welcome to the Conejo wiki! 

This is the home for general information and instructions for fabricating, assembling, and flashing ZMK onto the Conejo keyboard, an OSH split, columnar-staggered, 54-key keyboard powered by the ZMK Firmware Project.

# Features

- [Powered by ZMK!](https://github.com/zmkfirmware/zmk)
- 4x6 columnar stagger key matrix with a 1x2 + 1.5u thumb cluster
- MX-style hotswap sockets
- Always-active USB-C charging
- MAX17048 Fuel Gauge
- RGB Underglow **(UNTESTED)**
- Hip and Hop, the electric bunnies

# Comparison to other offerings

With its onboard MS88SF3 nRF52840 modules in each half, the Conejo is a _board_, rather than a _shield_ that gets its microcontroller from a pro-micro-style interconnect. For more information on these terms, see the ZMK documentation [here](https://zmk.dev/docs/faq#what-is-a-board).

Therefore, since all power management, battery life measurement, and other peripherals like RGB are like the [nice!nano](https://nicekeyboards.com/nice-nano), the [nRFMicro](https://github.com/joric/nrfmicro/wiki)



# References

## Hardware Design
- [ZMK Hardware Design Guide - **ebastler**](https://github.com/ebastler/zmk-designguide)
- [The Myth of Three Capacitor Values - **Eric Bogatin, Larry Smith, and Steve Sandler - Signal Integrity Journal**](https://www.signalintegrityjournal.com/articles/1589-the-myth-of-three-capacitor-values)

## Bootloader/Firmware
- [nRFMicro Wiki - **Joric**](https://github.com/joric/nrfmicro/wiki)
- [nRF52 Bootloader - **Adafruit**](https://github.com/adafruit/Adafruit_nRF52_Bootloader)
- [Programming Microcontrollers using OpenOCD on a Raspberry Pi - **Adafruit**](https://learn.adafruit.com/programming-microcontrollers-using-openocd-on-raspberry-pi)


