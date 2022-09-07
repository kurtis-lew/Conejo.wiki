Most information regarding flashing a bootloader can be found from Joric's [nRFMicro wiki](https://github.com/joric/nrfmicro/wiki/Bootloader). This page will also cover the process of compiling a custom bootloader after forking the [Adafruit nRF52 Bootloader repository](https://github.com/adafruit/Adafruit_nRF52_Bootloader).

## Creating and compiling a custom bootloader

My fork of the Adafruit nRF52 Bootloader with the Conejo board definition located in `src/boards/conejo` can be found [here](https://github.com/kurtis-lew/Adafruit_nRF52_Bootloader/tree/Conejo/).

To define your own board, the following files are needed:
- [`board.h`](#boardh)
- [`board.mk`](#boardmk)
- [`pinconfig.c`](#pinconfigc)

### `board.h`

For the purposes of this guide, there are five main sections that comprise a `board.h` file.

- General Config
- LEDs
- Buttons
- BLE OTA
- USB

#### General Config

#### LEDs

#### Buttons

#### BLE OTA

#### USB


### `board.mk`

Contains a single variable, `MCU_SUB_VARIANT`, set to the SOC that you are working with. In the case of the Conejo, which uses the nRF52840 version of the MINEW MS88SF3, its `board.mk` looks like this:

```
MCU_SUB_VARIANT = nrf52840

```

Searching the existing boards in the Adafruit nRF52 Bootloader repository, valid values for `MCU_SUB_VARIANT` include:
- `nrf52`
- `nrf52833`
- `nrf52840`

### `pinconfig.c`

## Flashing the bootloader