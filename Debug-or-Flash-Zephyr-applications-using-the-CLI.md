**These instructions apply to [Arduino 101](https://www.arduino.cc/en/Main/ArduinoBoard101) boards. The debugging and flashing procedures will be identical on other hardware, however it is likely that you will need to connect your JTAG debugger and serial cable in a different way.**

####  1 . Connect JTAG and your serial cable by following the instructions on the [Zephyr website](https://www.zephyrproject.org/doc/board/arduino_101.html#connecting-jtag-to-arduino-101)  ####
 

####  2 . Open Device Manager and note the COM port exported by your serial cable ####

[[/images/device_manager.JPG|align=center]]

####  3 . Download [putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html), launch it and configure the COM port captured from the previous step as shown below. Click "Open" ####
<br>
[[/images/putty.JPG|align=center]]
<br>

####  4 . Download [Zadig](http://zadig.akeo.ie/) and launch it ####

####  5 . Install libusbk drivers to all Flyswatter interfaces ####
 
[[/images/zadig1.JPG|align=center]]
<br>
<br>

[[/images/zadig2.JPG|align=center]]

Download the zflash tool for Windows

Flash image


Debug image
