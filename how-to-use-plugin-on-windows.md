## eclipse-crops
### How to setup the "eclipse-crops" plugin on Windows

>**NOTE:** The following assumes you have already followed the [CROPS Windows Installation Instructions](http://crops.jf.intel.com:8888/todor/crops/wikis/EZ_Install_CROPS_Windows)

#### Install the Eclipse IDE
1. Download Eclipse Installer (Mars 4.5.1)
  * https://www.eclipse.org/downloads
2. Launch Eclipse Installer
  * _Perform any needed updates in Eclipse Installer_ (and restart the installer)
3. Choose **Eclipse IDE for C/C++ Developers**
  * Install in a convenient location for you, e.g. ```C:\Users\<username>\eclipse\mars\```

|  To launch Eclipse from an MSYS2 Terminal window:  |
|:---------------------------------------------------------|
| ```/c/Users/<username>/eclipse/mars/eclipse/eclipse.exe &``` |

>**NOTE:** If you want to test multiple versions of eclipse and plugin configurations, turn off "BUNDLE POOLS..." from the Eclipse Installer menu. Each installation will be contained in its own directory.

>If you want more control over the installation experience, choose "ADVANCED..." from the Eclipse Installer menu. This is especially useful if you find you need to set a proxy.

#### Uninstall the old eclipse-crops plugin if it is currently installed 
1. Goto Help->Installation Details
1. Click on CROPS Plug-in Feature Group
1. Click Uninstall.

![inlineimg](images/EclipsePluginUninstall.JPG)

>NOTE: Uninstalling the plugin should only be required if you changed the URI (e.g., from timo-fedora.jf.intel.com to crops.jf.intel.com). Otherwise, Eclipse should be smart enough to update the plugin in place.

#### Install the eclipse-crops plugin
1. Launch the Eclipse IDE (from the Installer Launch button or from the MSYS2 terminal or from Windows Explorer or the Start menu)
2. Choose ```/Users/<username>/crops-workspace``` for your workspace location
3. Help > Install New Software...
4. Type ```CROPS - http://crops.jf.intel.com/eclipse-plugin/latest``` in the box or use the Add... button.
5. Select Crops Plug-in > Crops Plug-in Feature Group <version number>
![inlineimg](images/EclipsePluginInstall.JPG)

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
1. Double check the values under Window > Preferences... > Crops Preferences
2. Double check the project properties by right clicking on the project folder icon and choosing Properties > C/C++ Builder > Settings
3. Make sure Docker is running
4. Check that the crops containers are running by typing ```docker ps```
4. Restart the **codi** container by typing ```docker restart <hash code for container>```
5. Restart the ***toolchain container*** by typing ```docker restart <hash code for container>```
6.  If the containers seem confused, you can always rerun the [zephyr-installer.sh](http://crops.jf.intel.com/zephyr-config/zephyr-installer.sh) from the Docker Quickstart Terminal.  If you answer N to the download new container questions (1 for CODI and 1 for the toolchain) the setup is VERY fast.

