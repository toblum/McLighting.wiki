The integration into Homeassistant is enabled by default. You could enable/disable the functionality by (un-)commenting the "`#define ENABLE_HOMEASSISTANT`" in "definitions.h". It uses the [ArduinoJSON](https://arduinojson.org/) library, so you have to install it also via "Library Manager", when you want to use the integration.

## MQTT topics
When you have Homeassistant integration enabled, there are three additional topics available:
* home/**HOSTNAME**_ha/state/in
* home/**HOSTNAME**_ha/state/out
* home/**HOSTNAME**_ha/speed
Where **HOSTNAME** is the current hostname set in definitions.h.

### in-topic format
The in-topic consumes JSON formatted data with the following structure:

```javascript
{
	"brightness": 196,  
	"color": {  
		"r": 255,
		"g": 100,
		"b": 10
	},
	"color_temp": 24,
	"effect": "Rainbow",
	"state": "ON"
}
```

### in-topic parameters
* brightness: Value 0 - 255
* color: Structure with Red (r), Green (g) and Blue (b) values 0 - 255
* color_temp: Color temperature in [mireds](https://en.wikipedia.org/wiki/Mired)
* effect: Name of the effect like defined in [WS2812FX](https://github.com/toblum/McLighting/blob/master/clients/HomeAssistant/light.yaml) - case sensitive.
* state: "ON" or "OFF"

### out-topic format
Contains the current mode as JSON. 

Example:

```javascript
{
	"state": "OFF",
	"color": {
		"r": 255,
		"g": 86,
		"b": 0
	},
	"brightness": 100,
	"effect": "Static"
}
```

### speed-topic format
Speed as value from 0 to 255.

## Homeassistant config
You can find a sample config [here](https://github.com/toblum/McLighting/blob/master/clients/HomeAssistant/light.yaml).