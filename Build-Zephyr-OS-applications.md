## 1 . Install or Update Docker ##
### Windows ###
* Windows users can download the standard [Docker Toolbox](https://www.docker.com/products/docker-toolbox) installer package for Windows.
* You must use version 1.11.0 or later.
* If updating from an older version you must first uninstall Virtual Box and Docker
* If running from behind a corporate firewall, the installer will appear to hang after starting it. Just wait a few minutes and the introductory dialog will appear. You will experience a similar delay between clicking "Next" and seeing the following dialog appear
* When the "Additional Tasks" dialog appears select the options as shown below

[[/images/DockerToolboxCropsChoices.JPG|align=center]]
* If your network connection appears to be down after installation completes, you must reboot.
* If you are behind a corporate firewall you must configure environment to use proxy server. We recommend using a proxy routing tool such as [Proxifier](https://www.proxifier.com) as manual configuration is difficult
    * Using Proxifier
        * In Profile -> Proxy Server add your https proxy server
        * In Profile -> Proxification Rules add the following rules
            * Name = "Docker Local", Target Hosts = 192.168.*, Action = Direct
            * Name = "Docker Remote", Applications = "docker.exe; VBoxHeadless.exe", Action = ProxyHTTPS
    * Manual configuration
        * Follow instructions at http://toedter.com/2015/05/11/docker-on-windows-behind-a-firewall and adapt for MinGW shell (non trivial)
        * In MinGW shell set https_proxy and make sure no_proxy contains 192.168.99.100

### Mac ###
* Mac users can download the standard [Docker Toolbox](https://www.docker.com/products/docker-toolbox) installer package for Mac OS X.

## 2 . Run Zephyr Installer ##
Now you need to run the Zephyr installer from the Docker Quickstart Terminal. From within the Docker Quickstart Terminal do:
<br><br>
```$>curl -kOs https://raw.githubusercontent.com/todorez/crops/master/installers/zephyr-installer.sh && source ./zephyr-installer.sh```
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

## 4 . Flash/Debug Zephyr applications using the CLI or Eclipse ##

* [Flash/Debug Zephyr applications with the CLI](Debug-or-Flash-Zephyr-applications-using-the-CLI)

## Troubleshooting ##

If you experience any issues, please refer to the troubleshooting page below. If you the problem is not covered in the documentation and you still cannot resolve it, please open an [issue on github](https://github.com/todorez/crops/issues).

* [CROPS troubleshooting](CROPS-troubleshooting)
