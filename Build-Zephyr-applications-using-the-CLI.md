##  Initialize Zephyr source and build sample "hello world" application  ##
After the installer completes, it will provide suggestions about initializing you environment for Zephyr builds and building a sample hello_world application.  

* Initialize Zephyr environment for CLI use<br>
Example :<br><br>
<strong>```/c/Users/username/.crops/ceed/ceed -i 192.168.99.100 -d crops-zephyr-0.7.2-src  -g "git clone --branch v1.0.0 /zephyr-src /crops/zephyr-project/"```</strong>.

* You can now build Zephyr applications from the CLI<br>
Example:<br><br>
<strong>```/c/Users/username/.crops/make.zephyr BOARD=arduino_101 -C /crops/zephyr-project/samples/nanokernel/apps/hello_world/"```</strong>

* To build any of the other samples provided with the Zephyr source, please refer to the Zephyr source tree, which can be found at:<br><br>
*C:\Users\user_name\crops-workspace\zephyr-source\*

##  Create and build a new Zephyr application  ##

* Create a new Zephyr application in **C:\Users\user_name\crops-workspace\** by following the instructions in [Zephyr Application Development Primer](https://www.zephyrproject.org/doc/application/apps_structure.html#create-directory-structure)<br><br>
Example:<br>
<strong>```C:\Users\user_name\crops-workspace\my_app```</strong>

* Build the application<br><br>
Example:<br>
<strong>```/c/Users/username/.crops/make.zephyr BOARD=arduino_101 -C /crops/my_app"```</strong>

* Clean the application<br><br>
Example:<br>
<strong>```/c/Users/username/.crops/make.zephyr pristine BOARD=arduino_101 -C /crops/my_app"```</strong>