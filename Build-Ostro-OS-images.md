##  1 . Install Docker  ##
* Windows users can download the standard [Docker Toolbox](https://www.docker.com/products/docker-toolbox) installer package for Windows.
<br><br>
These are the choices you need to have selected when you do the DockerToolbox installation on Windows.  
<br>

[[/images/DockerToolboxCropsChoices.JPG|align=center]]

* Mac users can download the standard [Docker Toolbox](https://www.docker.com/products/docker-toolbox) installer package for Mac OS X.
 
## 2 . Run Ostro Installer ##
Now you need to run the Ostro installer from the Docker Quickstart Terminal. From within the Docker Quickstart Terminal do:
<br><br>
```$>curl -kOs https://raw.githubusercontent.com/crops/crops/master/installers/ostro-installer.sh && source ./ostro-installer.sh```
<br><br>
If you already have the correct images, you can answer "No" to the download questions. **If you are unsure, answer "Yes" to all questions.** This will set up your docker in a known CROPS compliant configuration. 

## 3 . Build Ostro applications using the CLI##

* [Build Zephyr applications with the CLI](Build-Ostro-applications-using-the-CLI)

## Troubleshooting ##

If you experience any issues, please refer to the troubleshooting page below. If you the problem is not covered in the documentation and you still cannot resolve it, please open an [issue on github](https://github.com/crops/crops/issues).

* [CROPS troubleshooting](CROPS-troubleshooting)