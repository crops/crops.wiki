##  1 . Install Docker  ##
* Windows users must use the [Docker Toolbox for CROPS](http://crops.minchev.co.uk/docker-toolbox/DockerToolbox-CROPS.exe) installer.  
<strong>```**DO NOT USE THE STANDARD DOCKER TOOLBOX INSTALLER OR YOU WILL BE BITTEN BY THE NDIS5 BUG! **```</strong>.Bug details can be found [here](https://github.com/docker/toolbox/pull/439)
<br><br>
These are the choices you need to have selected when you do the DockerToolbox Installation.  If you do not have an NDIS5 checkbox, it means that you are running the <strong>wrong</strong> installer!.
<br>

[[/images/DockerToolboxCropsChoices.JPG|align=center]]

* Mac users can download the standard [Docker Toolbox](https://www.docker.com/products/docker-toolbox) installer package for Mac OS X.
 
## 2 . Run Zephyr Installer ##
Now you need to run the Zephyr installer from the Docker Quickstart Terminal. From within the Docker Quickstart Terminal do:
<br><br>
```$>curl -O -s https://raw.githubusercontent.com/todorez/crops/master/installers/zephyr-installer.sh && source ./zephyr-installer.sh```
<br><br>
If you already have the correct images, you can answer "No" to the download questions. **If you are unsure, answer "Yes" to all questions.** This will set up your docker in a known CROPS compliant configuration. The containers should look like, though the ids will be different:
<br><br>
``` $>docker ps -a```
<br><br>
[[/images/DockerContainersRunning.JPG|align=center]]
<br><br>

## 3 . Build Zephyr applications using the CLI or Eclipse ##

* [Build Zephyr applications with Eclipse](Building-Zephyr-applications-with-Eclipse)
* [Build Zephyr applications with the CLI](Build-Zephyr-applications-using-the-CLI)


## Troubleshooting ##

If you experience any issues, please refer to the troubleshooting page below. If you the problem is not covered in the documentation and you still cannot resolve it, please open an [issue on github](https://github.com/todorez/crops/issues).

* [CROPS troubleshooting](CROPS-troubleshooting)