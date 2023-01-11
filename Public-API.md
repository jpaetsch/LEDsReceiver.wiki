Welcome to the LEDsReceiver API!  These API routes are set up on the ESP32 board which is acting as a webserver and control the attached LED lightstrip.

* "/" - root will provide a link to this documentation
* "/getStatus" - get the current status of the web server
* "/turnOff" - turn off the LEDs entirely
* "/setPattern" - set a pattern, different patterns require specific parameters which will be parsed on the client side
