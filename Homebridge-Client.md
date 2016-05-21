## Homebridge client

The light can easily be integrated in Apple homekit via the open [Homebrige](https://github.com/nfarina/homebridge) project. I'mm using this on a raspberry pi.

Installation steps:
* Install and configure homebridge using the [installation manual](https://github.com/nfarina/homebridge/wiki/Running-HomeBridge-on-a-Raspberry-Pi).
* Install the [homebridge-better-http-rgb](https://www.npmjs.com/package/homebridge-better-http-rgb) plugin.
* Configure the plugin using the [sample configuration file](../blob/master/clients/homebridge/config.json).
* I'm using this app: [Eve](https://itunes.apple.com/de/app/elgato-eve/id917695792)

[![Demo video Apple Homekit integration](https://j.gifs.com/gJP2o6.gif)](https://youtu.be/4JnGXZaPnrw)