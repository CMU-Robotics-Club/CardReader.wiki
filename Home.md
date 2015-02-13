# Hardware

* [PS/2 RFID Reader](http://www.adafruit.com/products/923)

* [Tracks 1 & 2 PS/2 Magnetic Reader](http://www.adafruit.com/products/854)

* [Adafruit NeoPixel LED Shield 40 Pixel](http://www.adafruit.com/product/1430)

* Arduino Mega

* Arduino Ethernet Shield

* [5V 10A Power Supply](http://www.adafruit.com/products/658) 


# Software

The LEDs flash once the project is done initializing(~3 seconds).  When a User swipes their card both the magnetic ID and RFID are read by their respective readers.  The RFID reader is situated beneath the magnetic reader as shown in the picture below:

![image](https://cloud.githubusercontent.com/assets/595943/6191955/8c7cb978-b37b-11e4-89ae-4741e5937e60.png)

Next, using the magnetic API endpoint the project attempts to determine which User the magnetic corresponds to.  If no User is found the LEDs turn red.  If a User is found, the User's RFID endpoint is called(privileged operation) and in case of a success the LEDs turn green.  In the case of a (network) error the LEDs turn yellow.  If this occurs an officer should be alerted and the device possibly restarted.


To compile the code you must have the [ArduinoRC library](https://github.com/CMU-Robotics-Club/arduinorc), [Arduino PS/2 Keyboard library](http://playground.arduino.cc/Main/PS2Keyboard), and [Adafruit NeoPixel Library](https://github.com/adafruit/Adafruit_NeoPixel) installed.

This project cannot use the Arduino PS/2 Keyboard library because this library uses 1 static interrupt buffer regardless of how many Keyboard instances on creates.  Since the magnetic and RFID information are sent at the same time, a custom PS/2 solution had to be made.

The device is netreg'd for CMU's network under the RC account as `cardreader`.  