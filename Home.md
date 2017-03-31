Welcome to the esp8266-programmer wiki!

Design goals:

* General purpose solder-less programmer board for esp8266 based modules, e.g., ESP-12F
* Test rig for post-programming tests / burn-ins etc
* Powered by USB (programming / testing) as well as 3.7V / 3.2V batteries (testing).
* SIL female connectors to GPIO pins for connecting devices (sensors etc) for testing purposes

Ideas for components:

Pogo Pins mounted horizontally to hold the device in-situ (Might need a 3D printed jig to help with accurate positioning for assembly).

USB Transceiver: http://uk.rs-online.com/web/p/usb-transceivers/8290526/ (Might be something interesting possible with this device as it has GPIO... Perhaps devise a way to get it to control the reset and flash pins of the ESP?). It's one of the cheapest around too (apart from the CH340 and knock-offs of FTDI devices). But the CH requires quite a few external components and a crystal oscillator).

Micro USB connector: http://uk.rs-online.com/web/p/micro-usb-connectors/7142334/
