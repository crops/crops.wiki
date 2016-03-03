## Initialize Zephyr source and build hello world application ##
After the installer completes, it will provide suggestions about initializing you environment for Zephyr builds and building a sample hello_world application.  

* Initialize Zephyr environment for CLI use<br>
Example :<br><br>
<strong>```/c/Users/username/.crops/ceed/ceed -i 192.168.99.100 -d crops-zephyr-0.7.2-src  -g "git clone --branch v1.0.0 /zephyr-src /crops/zephyr-project/"```</strong>.

* You can now build Zephyr applications from the CLI<br>
Example:<br><br>
<strong>```/c/Users/username/.crops/make.zephyr BOARD=arduino_101 -C /crops/zephyr-project/samples/nanokernel//apps/hello_world/"```</strong>

* To build any of the other samples provided with the Zephyr source, please refer to the Zephyr source tree, which can be found at:<br><br>
*C:\Users\user_name\crops-workspace\zephyr-source\*