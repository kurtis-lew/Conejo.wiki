Most information regarding flashing a bootloader can be found from Joric's [nRFMicro wiki](https://github.com/joric/nrfmicro/wiki/Bootloader). This page will also cover the process of compiling a custom bootloader after forking the [Adafruit nRF52 Bootloader repository](https://github.com/adafruit/Adafruit_nRF52_Bootloader).

## Creating and compiling a custom bootloader

My fork of the Adafruit nRF52 Bootloader with the Conejo board definition located in `src/boards/conejo` can be found [here](https://github.com/kurtis-lew/Adafruit_nRF52_Bootloader/tree/Conejo/).

To define your own board, the following files are needed:
- [`board.h`](#board-h)
- `board.mk`
- `pinconfig.c`

### `board.h`

### `board.mk`

### `pinconfig.c`

## Flashing the bootloader