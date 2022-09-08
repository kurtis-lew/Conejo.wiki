Welcome to the Conejo wiki! 

This is the home for general information and instructions for fabricating, assembling, and flashing ZMK onto the Conejo keyboard, an OSH split, columnar-staggered, 54-key keyboard powered by the ZMK Firmware Project.

***

**Disclaimer: This guide is under review and may contain errors or missing information regarding build techniques or flashing dependencies. If you have any outstanding concerns, feel free to contact me directly at `kurtis.a.lew@gmail.com`.**

# Features

- [Powered by ZMK!](https://github.com/zmkfirmware/zmk)
- 4x6 columnar stagger key matrix with a 1x2 + 1.5u thumb cluster
- MX-style hotswap sockets
- Always-active USB-C charging
- [MAX17048 Fuel Gauge](https://www.maximintegrated.com/en/products/power/battery-management/MAX17048.html)
- TC2030-based SWD flashing
- RGB Underglow **(UNTESTED)**
- Hip and Hop, the electric bunnies

# Comparison to other offerings

With its onboard MS88SF3 nRF52840 modules in each half, the Conejo is a _board_, rather than a _shield_ that gets its microcontroller from a pro-micro-style interconnect. For more information on these terms, see the ZMK documentation [here](https://zmk.dev/docs/faq#what-is-a-board).

Therefore, since all power path management, battery life measurement, external VCC control, and other peripherals are integrated onto the same PCB, it is more valuable to compare the Conejo's features to other boards like the [nice!nano](https://nicekeyboards.com/nice-nano), the [nRFMicro](https://github.com/joric/nrfmicro/wiki), or the [Mikoto](https://github.com/zhiayang/mikoto) to name a few. The nRFMicro wiki's [Alternatives page](https://github.com/joric/nrfmicro/wiki/Alternatives) does an excellent job of comparing the latter three options; they're quite common for use in Iris Rev. 2.7s (pre-onboard ATmega32u4), Lily58s, and Cornes that run ZMK.

Where the Conejo stands out, however, is its always-on charging circuit, pictured below.

![image](https://user-images.githubusercontent.com/27038994/188544346-2a93f081-3326-4917-a4b5-f732e2b6a872.png)

As the image states, when the voltage between the gate and the source of the N-channel MOSFET is set high from the USB being plugged in, the [BQ24075 charging IC](https://www.ti.com/lit/gpn/bq24075)'s `SYSOFF` pin is set low. This means that the battery can always stay connected to the charging IC while preserving the ability to use `SW1` turn on and off the keyboard when it is not charging. ***I'd like to give a huge thanks to [@ebastler](https://github.com/ebastler) for letting me reference this particular schematic snippet when designing the Conejo***. It is a very simple, but much-needed quality-of-life upgrade for using a battery-powered, ZMK keyboard.

Instead of estimating battery life by measuring `VDDH` on the nRF52840, the Conejo uses a [MAX17048 Fuel Gauge](https://www.maximintegrated.com/en/products/power/battery-management/MAX17048.html) IC. This allows for direct battery-percentage measurements, even while charging, compared to the `VDDH`-measuring solutions that always give a 100%-battery reading when the keyboard is plugged in.

Although the Conejo was designed to be wireless-first, RGB-lovers may rejoice with the included 3-pin header located at the bottom of the board. _At the time of writing this wiki, the MOSI line for controlling the RGB has been untested, although external VCC control via the P/N-channel MOSFET pair is completely functional_.

# References

## Hardware Design
- [ZMK Hardware Design Guide - **ebastler**](https://github.com/ebastler/zmk-designguide)
- [The Myth of Three Capacitor Values - **Eric Bogatin, Larry Smith, and Steve Sandler - Signal Integrity Journal**](https://www.signalintegrityjournal.com/articles/1589-the-myth-of-three-capacitor-values)
- [PCB Grounding Techniques for Plated PCB Mounting Holes - **Zachariah Peterson - Altium Ltd.**](https://resources.altium.com/p/pcb-grounding-techniques-for-plated-pcb-mounting-holes)
- [nice!nano Schematic - **Nice Technologies LLC**](https://nicekeyboards.com/docs/nice-nano/pinout-schematic/#schematic)
- [nRFMicro Wiki (Components) - **Joric**](https://github.com/joric/nrfmicro/wiki/Components)
- [MS88SF3 nRF52840 Datasheet - **MINEW**](https://www.minew.com/wp-content/uploads/2021/05/MS88SF3_V1.1-nRF52840-Datasheet.pdf)

## Bootloader
- [nRFMicro Wiki (Bootloader) - **Joric**](https://github.com/joric/nrfmicro/wiki/Bootloader)
- [nRF52 Bootloader - **Adafruit**](https://github.com/adafruit/Adafruit_nRF52_Bootloader)
- [Programming Microcontrollers using OpenOCD on a Raspberry Pi - **Adafruit**](https://learn.adafruit.com/programming-microcontrollers-using-openocd-on-raspberry-pi)

## ZMK Firmware
- [ZMK Documentation](https://zmk.dev/docs)
- [ZMK Discord](https://zmk.dev/community/discord/invite)


