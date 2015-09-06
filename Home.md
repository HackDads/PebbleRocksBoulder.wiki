# Project Description

[Hack Dads](https://github.com/HackDads) came to [Pebble Rocks Boulder](http://pebblerocksboulder.com/event-details/) with the intention of making a fully functional [Pebble Smartstrap](http://developer.getpebble.com/guides/hardware/) that runs without the need for an external power supply. We have achieved this goal with the [Hack Dads Pebble Altimeter Smartstrap](https://www.hackster.io/team-hack-dads/pebble-altimeter-smart-strap). The Hack Dads Pebble Altimeter Smartstrap uses a small microprocessor and altimeter sensor to feed elevation data to a [Pebble Time watchface](https://github.com/HackDads/Pebble-Altimeter-Watchface). The watchface processes this data and creates an informational view that shows current altitude with ascent or decent status. By flicking your wrist, a real-time graph can be viewed. The Hack Dads Pebble Altimeter Smartstrap creates a complete example of how a low-power smartstrap can be achieved using just a few external components. 

Our project consists of two main parts:

1. [Hack Dads Pebble Altimeter Watchface](#hack-dads-pebble-altimeter-watchface)
1. [Hack Dads Pebble Altimeter Smartstrap](#hack-dads-pebble-altimeter-smartstrap)

![](https://github.com/HackDads/PebbleRocksBoulder/wiki/images/smartstrap.jpg)

## Hack Dads Pebble Altimeter Watchface

The [Hack Dads Pebble Altimeter Watchface](https://github.com/HackDads/Pebble-Altimeter-Watchface) allows our smartstrap users to track their current altitude and relative change over time.
In addition to the time and altitude (in feet), we display an indication of current altitude as compared to prior via color-coded arrows:

![](https://github.com/HackDads/PebbleRocksBoulder/wiki/images/up.png) ![](https://github.com/HackDads/PebbleRocksBoulder/wiki/images/stable.png) ![](https://github.com/HackDads/PebbleRocksBoulder/wiki/images/down.png)

If the user taps or shakes the watch, they can view a real-time, animated graph of their altitude over the last number of `SAMPLES` (currently 10):

![](https://github.com/HackDads/PebbleRocksBoulder/wiki/images/graph.png)

We chose to make a watchface, rather than watchapp, so that the user can continually view the Altimeter while still being able to move between [Timeline](http://developer.getpebble.com/guides/timeline/) Pins.  The app uses the [`Smartstraps` API](http://developer.getpebble.com/guides/hardware/talking-to-smartstraps/) to retrive the current altitude from the Teensy each second.  We used the [Pebble Graphics framework](http://developer.getpebble.com/docs/c/Graphics/) to animate the arrows and altitude graph. We also use [`AppTimer`s](http://developer.getpebble.com/docs/c/Foundation/Timer/) to trigger the altitude data read, hide the graph window, and enable the splash screen.

[Download ***Hack Dads Altimeter Watchface*** from the Pebble Appstore](https://apps.getpebble.com/applications/55ea94ef2ad21a16b40000a1)

### Source

The complete GPL3-licensed Hack Dads Pebble Altimeter Watchface source can be found in [on GitHub](https://github.com/HackDads/Pebble-Altimeter-Watchface).


## Hack Dads Pebble Altimeter Smartstrap

### Hardware

The hardware for the [Hack Dads Pebble Altimeter Smartstrap](https://github.com/HackDads/Pebble-Altimeter-Strap) consists of just two main components:

1. [Teensy 3](https://www.pjrc.com/teensy/) Series microcontroller that uses the Freescale Kinetis K20 Family of microcontrollers
1. [Sparkfun Altimeter](https://www.sparkfun.com/products/11084) sensor that uses a Freescale MPL3115A2 precision altitude sensor

![](https://github.com/HackDads/PebbleRocksBoulder/wiki/images/closeup.jpg)

### Connection Diagram

![](https://github.com/HackDads/PebbleRocksBoulder/wiki/images/bread-board-annotated.png)

### Smartstrap Firmware

The firmware for the Hack Dads Pebble Altimeter Smartstrap was created using the [Teensyduino add on](https://www.pjrc.com/teensy/td_download.html) for the Arduino IDE. Two external libraries were used in conjuction with the Teensy libraries.

* [MPL3115A2 library from Sparkfun](https://github.com/sparkfun/MPL3115A2_Breakout/tree/V_H1.1_L1.2.0/Libraries/Arduino)
* [PebbleSerial library from Pebble](https://github.com/pebble/ArduinoPebbleSerial)

At the request of the Hack Dads Pebble Altimeter Watchface, the Teensy sends an I2C message to the altimeter sensor, reads back the data, and then sends the requested data through the smartstrap connection to be handled by the watchface as necessary. The watchface currently queries the smartstrap for data once per second.

### Current Consumption

Reducing the current consumption of the Teensy is an integral part of allowing the smartstrap to run using only the Pebble Time for power. The overall current consumption of the smartstrap needs to be below the 20mA at 3.3 volts that the Pebble Time can source. To achieve this power goal the Teensy needs to be converted to run at 3.3V by [cutting the VBUS to VIN trace](https://www.pjrc.com/teensy/3volt.html). This decouples the 5V USB input from the VIN rail that feeds the 3.3V regulator. We then power the board directly from 3.3V pin. With this modification, the Teensy will run at about 25mA at the full clock speed. To further reduce the current consumption, we lower the system clock to 24MHz. This brings the current consumption down to the 16mA range without using any of the advanced low power features that the K20 provides. Further reduction of current consumption can be achieved with sleep and hibernate modes (1.4mA and 900uA respectively).

![](https://github.com/HackDads/PebbleRocksBoulder/wiki/images/meter.jpg)

### Source

The complete OSHW Hack Dads Pebble Altimeter Smartstrap source can be found in [on GitHub](https://github.com/HackDads/Pebble-Altimeter-Strap).