## Wiring

Connect your button between the pin you configured in [definitions.h](https://github.com/toblum/McLighting/blob/1380fe8cacb50acdb814db4b769fa40114c18c20/Arduino/McLighting/definitions.h#L5) and ground.


## Configuration

Uncomment the [following line](https://github.com/toblum/McLighting/blob/6f156290724ea1171131cdfd2ae324cef4a7e75a/Arduino/McLighting/definitions.h#L11), to enable button control:

    // #define ENABLE_BUTTON  // If defined, enable button handling code.

To select which mode should be started on the different key presses, set the following definitions:

    #define BTN_MODE_SHORT "STA| 1|  0|245|196|255|255|255"   // Static white
    #define BTN_MODE_MEDIUM "STA| 1| 48|245|196|255|102|  0"  // Fire flicker
    #define BTN_MODE_LONG "STA| 1| 46|253|196|255|102|  0"    // Fireworks random

The format is (separated by pipes):
* STA: Static value
* Mode: McLighting mode as defined [here](https://github.com/toblum/McLighting/blob/6f156290724ea1171131cdfd2ae324cef4a7e75a/Arduino/McLighting/definitions.h#L44). Set to 1 if you want to set a WS2812FX mode.
* WS2812FX mode: The mode of the WS2812FX animation (see the number in the McLighting web frontend)
* Speed: From 0 to 255
* Brightness: From 0 to 255
* Red: Color value from 0 to 255
* Green: Color value from 0 to 255
* Blue: Color value from 0 to 255

It's the same format like it's used to save the state in EEPROM. You could also set a mode and copy the value from serial log.