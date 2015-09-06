Welcome to the PebbleRocksBoulder wiki!
hackster write up

Project Description
===================

Hack Dads came to Pebble Rocks Boulder with the intention of making a fully functional Pebble Smart Strap that runs without the need for an external power supply. We have acheived this goal with the Hack Dads Pebble Altimeter Smart Strap. The Hack Dads Pebble Altimeter Smart Strap uses a small microprocessor and altimeter sensor to feed elevation data to a Pebble Time watchface. The watchface processes this data and creates an informational view that shows current altitude with accent or decent status. By flicking your wrist a real time graph can be viewed. The Hack Dads Pebble Altimeter Smart Strap creates a complete example of how a low power smart strap can be acheived using a few external components. 

Our project consists of two main parts:
	1. Hack Dads Pebble Altimeter Watchface
	2. Hack Dads Pebble Altimeter Smart Strap


Hack Dads Pebble Altimeter Watchface
<TODO>

Hack Dads Pebble Altimeter Smart Strap

Hardware

The hardware for the Hack Dads Pebble Altimeter Smart Strap consists of only two main components.
	1. Teensy 3 Series microcontroller that uses the Freescale Kinetis K20 Family of microcontrollers
	2. Sparkfun Altimeter sensor that uses a Freescale MPL3115A2 precision altitude sensor

Connection Diagram
<TODO> Fritzing diagram for system

Smart Strap Firmware

The firmware for the Hack Dads Pebble Altimeter Smart Strap was created using Teensyduino add on for the Arduino IDE. Two external libraries were used in conjuction with the Teensy libraries.
	* MPL3115A2 library from Sparkfun
	* PebbleSerial library from Pebble

At the request of the Hack Dads Pebble Altimeter Watchface the teensy sends an I2C message to the altimeter sensor, reads back the data, and then sends the requested data through the smart strap connection to be handled by the watchface as necessary. The watchface currently queiries the smart strap for data once per second.

Current Consumption

Reducing the current consumption of the Teensy is an integral part of allowing the smart strap to only run using the Pebble Time. The overall current consumption of the smart strap needs to be below the 20mA at 3.3 Volts that the Pebble Time can source. To achieve this power goal the Teensy needs to be converted to run at 3.3V by cutting the VBUS to VIN trace. This decouples the 5V USB input from the VIN rail that feeds the 3.3V regulator. We then power the board directly from 3.3V Pin. With this modification the Teensy will run at about 25mA at the full clock speed. To further reduced the current consumption we lower the system clock to 24MHz. This brings the current consumption down to the 14mA range without using any of the advanced low power features that the K20 provides. Further reduction of current consumption can be achieved with sleep and hibernate modes, 1.4mA and 900uA respectively.

 
