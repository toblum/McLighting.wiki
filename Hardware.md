## The Hardware
- A NodeMCU development board, based on the ESP8266 ESP-12E, (that you can get for under $5 from eBay). A standalone ESP8266 or a Adafruit Huzzah should work too.
- A WS2811 or WS2812 led strip that you can get in many sizes and forms. I'm using a ring of 12 leds. When you use more than about 15-20 leds you may have to use a dedicated 5V power source.
- Power via USB

## Wiring

Assembly when using only a limited number of LEDs: 
![Wiring schema](https://raw.githubusercontent.com/toblum/McLighting/master/documentation/pics/McLighting-NodeMCU_Board.png)

Alternative assembly with level shifter (something like [this](https://www.adafruit.com/product/757)) for more LEDs:
![Wiring schema](https://github.com/toblum/McLighting/blob/41caa84ab4ffbb5a2e145fe04ad553f1e51cfa98/documentation/pics/McLighting-NodeMCU_Board_Levelshifter.png)

Be careful when Assembling. The LED strips are quite sensitive concerning power supply. See https://learn.adafruit.com/adafruit-neopixel-uberguide for more information.

Parts via:
- https://github.com/squix78/esp8266-fritzing-parts
- https://github.com/adafruit/Fritzing-Library/