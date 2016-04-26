##  Build default Ostro OS image  ##
After the installer completes, it will provide suggestions about initializing you environment for Zephyr builds and building a sample hello_world application.  

* Create a build directory under your $HOME directory  <br>
Example :<br><br>
<strong>```mkdir $HOME/ostro-workdir;cd $HOME/ostro-workdir```</strong>.

make a workdir- 

* Run bitbake.ostro with your required target <br>
Example :<br><br>
<strong>```bitbake.ostro ostro-image-noswupd```</strong>.

* You can now build Zephyr applications from the CLI<br>
Example:<br><br>
<strong>```/c/Users/username/.crops/make.zephyr BOARD=arduino_101 -C /crops/zephyr-project/samples/nanokernel/apps/hello_world/"```</strong>

* To build any of the other samples provided with the Zephyr source, please refer to the Zephyr source tree, which can be found at:<br><br>
*C:\Users\user_name\crops-workspace\zephyr-source\*

##  Build a custom Ostro OS image  ##

* Create a new Zephyr application in **C:\Users\user_name\crops-workspace\** by following the instructions in [Zephyr Application Development Primer](https://www.zephyrproject.org/doc/application/apps_structure.html#create-directory-structure)<br><br>
Example:<br>
<strong>```C:\Users\user_name\crops-workspace\my_app```</strong>

* Build the application<br><br>
Example:<br>
<strong>```/c/Users/username/.crops/make.zephyr BOARD=arduino_101 -C /crops/my_app"```</strong>

* Clean the application<br><br>
Example:<br>
<strong>```/c/Users/username/.crops/make.zephyr pristine BOARD=arduino_101 -C /crops/my_app"```</strong>