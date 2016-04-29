##  Initialize Zephyr Environment ##
You must initialize the Zephyr environment at the start of each session.
* Run Docker QuickStart Terminal 
* Run zephyr installer to set environment variables. No need to download CODI and CEED if you have already run installer
~~~~
source zephyr_installer.sh. 
~~~~
* If you have not done so already, check out Zephyr source code
~~~
$CEED_EXE -d $ZEPHYR_CONTAINER  -g "git clone --branch v1.0.0 /zephyr-src /crops/zephyr-project/"
~~~
* Source code is checked out to /crops in container and will appear in $HOMEPATH/crops-workspace on the Windows host. This bind mount is set by zephyr-installer.sh and is currently hardcoded.
* You can now build Zephyr applications from the CLI

##  Build sample "hello world" application  ##
* Build sample as follows
~~~~
$HOMEPATH/.crops/make.zephyr BOARD=arduino_101 -C /crops/zephyr-project/samples/nanokernel/apps/hello_world
~~~~
* Binary can be found in $HOMEPATH/crops-workspace/zephyr-project/samples/nanokernel/apps/hello_world/outdir/zephyr.bin
* Other samples provided with the Zephyr source can be built in a similar way

##  Create and build a new Zephyr application  ##
* Create a new Zephyr application in **$HOMEPATH/crops-workspace** by following the instructions in [Zephyr Application Development Primer](https://www.zephyrproject.org/doc/application/apps_structure.html#create-directory-structure)
* Build the application
~~~~
$HOMEPATH/.crops/make.zephyr BOARD=arduino_101 -C /crops/my_app
~~~~
* Clean the application
~~~~
$HOMEPATH/.crops/make.zephyr pristine BOARD=arduino_101 -C /crops/my_app
~~~~

