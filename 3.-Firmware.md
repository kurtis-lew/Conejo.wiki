Most information regarding flashing a bootloader can be found from Joric's [nRFMicro wiki](https://github.com/joric/nrfmicro/wiki/Bootloader). This page will also cover the process of compiling a custom bootloader after forking the [Adafruit nRF52 Bootloader repository](https://github.com/adafruit/Adafruit_nRF52_Bootloader).

# Creating and compiling a custom bootloader

My fork of the Adafruit nRF52 Bootloader with the Conejo board definition located in `src/boards/conejo` can be found [here](https://github.com/kurtis-lew/Adafruit_nRF52_Bootloader/tree/Conejo/).

To define your own board, the following files are needed:
- [`board.h`](#boardh)
- [`board.mk`](#boardmk)
- [`pinconfig.c`](#pinconfigc)

## `board.h`

For the purposes of this guide, there are five main sections that comprise a `board.h` file.

- General Config
- LEDs
- Buttons
- BLE OTA
- USB

### General Config

**`src/boards/conejo/board.h` - lines 25-32**

```
#ifndef _CONEJO
#define _CONEJO

#define _PINNUM(port, pin)    ((port)*32 + (pin))

#define UICR_REGOUT0_VALUE UICR_REGOUT0_VOUT_3V3
#define ENABLE_DCDC_0 1
#define ENABLE_DCDC_1 1
```

### LEDs

### Buttons

**`src/boards/conejo/board.h` - lines 39-45**

```
/*------------------------------------------------------------------*/
/* BUTTON
 *------------------------------------------------------------------*/
#define BUTTONS_NUMBER    2
#define BUTTON_1          _PINNUM(0, 18)    // unusable: RESET
#define BUTTON_2          _PINNUM(0, 3)     // no connection
#define BUTTON_PULL       NRF_GPIO_PIN_PULLUP
```

As defined in `src/boards/board.h`, there must be at least two software-defined buttons: one for `DFU` and one for `FRST`. In practice, `BUTTON_1` is the button of greater importance, as it is used to reset split keyboard halves for pairing or debugging, or double-tapped to make the keyboard enter DFU mode. `BUTTON_2` is often assigned to a spare pin that is pulled up to logic high. 

### BLE OTA

**`src/boards/conejo/board.h` - lines 47-51**

```
//--------------------------------------------------------------------+
// BLE OTA
//--------------------------------------------------------------------+
#define BLEDIS_MANUFACTURER  "Kurtis Lew"
#define BLEDIS_MODEL         "Conejo"
```

Set `BLEDIS_MANUFACTURER` to your own name or the name of the entity that creating the keyboard.
Set `BLEDIS_MODEL` to the name of your keyboard.

### USB

**`src/boards/conejo/board.h` - lines 53-66**

```
//--------------------------------------------------------------------+
// USB
//--------------------------------------------------------------------+
#define USB_DESC_VID           0x239A
#define USB_DESC_UF2_PID       0x00B3
#define USB_DESC_CDC_ONLY_PID  0x00B3

#define UF2_PRODUCT_NAME  "Conejo"
#define UF2_VOLUME_LABEL  "CONEJO"
#define UF2_BOARD_ID      "nRF52840-conejo"
#define UF2_INDEX_URL     "https://github.com/kurtis-lew/Conejo"

#endif // _CONEJO_H

```



## `board.mk`

`board.mk` contains a single variable, `MCU_SUB_VARIANT`, set to the SOC you are working with. In the case of the Conejo, which uses the nRF52840 version of the MINEW MS88SF3, its `board.mk` looks like this:

**`src/boards/conejo/board.mk`**
```
MCU_SUB_VARIANT = nrf52840

```

Searching the existing boards in the Adafruit nRF52 Bootloader repository, valid values for `MCU_SUB_VARIANT` include:
- `nrf52`
- `nrf52833`
- `nrf52840`

## `pinconfig.c`

**`src/boards/conejo/pinconfig.c`**
```
#include "boards.h"
#include "uf2/configkeys.h"

__attribute__((used, section(".bootloaderConfig")))
const uint32_t bootloaderConfig[] =
{
  /* CF2 START */
  CFG_MAGIC0, CFG_MAGIC1,                       // magic
  5, 100,                                       // used entries, total entries

  204, 0x100000,                                // FLASH_BYTES = 0x100000
  205, 0x40000,                                 // RAM_BYTES = 0x40000
  208, (USB_DESC_VID << 16) | USB_DESC_UF2_PID, // BOOTLOADER_BOARD_ID = USB VID+PID, used for verification when updating bootloader via uf2
  209, 0xada52840,                              // UF2_FAMILY = 0xada52840
  210, 0x20,                                    // PINS_PORT_SIZE = PA_32

  0, 0, 0, 0, 0, 0, 0, 0
  /* CF2 END */
};
```

# Compiling the bootloader



# Flashing the bootloader
