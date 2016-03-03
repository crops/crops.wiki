## eclipse-crops
### How to setup the "eclipse-crops" plugin on Mac

>**NOTE:** The following assumes you have already run the Zephyr installer: **https://github.com/todorez/crops/blob/master/installers/zephyr-installer.sh**. It also assumes you have installed **ceed**, the default location used by the plugin is ```/Users/<username>/.crops/ceed/ceed```

#### Install the Eclipse IDE
1. Download Eclipse Installer (Mars 4.5.1)
  * https://www.eclipse.org/downloads
2. Launch Eclipse Installer
  * _Perform any needed updates in Eclipse Installer_ (and restart the installer)
3. Choose **Eclipse IDE for C/C++ Developers**
  * Install in a convenient location for you, e.g. ```~/eclipse/mars/```

|  To launch Eclipse from a Terminal window:  |
|:---------------------------------------------------------|
| ```~/eclipse/mars/Eclipse.app/Contents/MacOS/eclipse &``` |

>**NOTE:** If you want to test multiple versions of eclipse and plugin configurations, turn off "BUNDLE POOLS..." from the Eclipse Installer menu. Each installation will be contained in its own directory.

>If you want more control over the installation experience, choose "ADVANCED..." from the Eclipse Installer menu

#### Install the eclipse-crops plugin
1. Launch the Eclipse IDE (from the Installer Launch button or from the Terminal or from Finder)
2. Choose ```~/crops-workspace``` for your workspace location
3. Help > Install New Software...
4. Type ```crops-mac-1.65 - http://crops.minchev.co.uk/eclipse-plugin/0.1.65.201602141611-mac/	
``` in the box or use the Add... button.
5. Select Crops Plug-in > Crops Plug-in Feature Group <version number>
6. Accept the packages that will be installed
7. Accept the license agreement
8. Click ok when asked about unsigned content.
9. Restart Eclipse if asked to do so.

>**NOTE:** You will need to be on the Intel network to connect to the eclipse-crops update site

#### Creating your first project with the eclipse-crops plugin
1. If this is your first time running the Eclipse IDE, click on Workbench when the welcome screen appears.
2. You should be in the C/C++ perspective by default, if not choose it from the Perspectives menu (icon).
3. Create a new project by selecting File > New... > C Project
4. Type in a name for the project, e.g. "hello"
5. Select Zephyr Hello World C Project (microkernel) from the available templates.
6. Click Finish to accept the defaults
7. After a few moments, a new Project folder with the name you chose in step 4 will appear in the workspace.
8. Right click on the project folder and select Build Project or click on the "hammer" build project icon.
9. After a few moments, a folder named "outdir" should appear in the Project Explorer, containing the build of your project.
10. The output of the build (from the toolchain in the container) can be reviewed by choosing the Console view.

#### Troubleshooting
1. Double check the values under Eclipse > Preferences... > Crops Preferences
2. Double check the project properties by right clicking on the project folder icon and choosing Properties > C/C++ Builder > Settings
3. Make sure Docker is running
4. Check that the crops containers are running by typing ```docker ps -a```
4. Restart the **codi** container by typing ```docker restart _<hash code for container>_```
5. Restart the ***toolchain container*** by typing ```docker restart _<hash code for container>_```
6. Check that the ```/crops/mac``` folder exists in the VM by typing ```docker-machine ssh default``` in the Docker Quick Start Terminal, and then typing ```ls /crops``` at the prompt.
  * If the directory is empty, you might need to ```sudo rm -rf /crops``` and then ```sudo ln -s /Users/<username>/crops /crops```

>**NOTE:** It seems that Docker will sometimes forget the symbolic link to the ```/crops``` folder when the docker daemon or the VM are restarted. It will then default to being a regular folder inside the VM rather than the symbolic link it needs to be.
