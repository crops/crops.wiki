# Docker
* If you have issues starting up docker and it looks like this:
<br<
[[/images/sadDockerStart.JPG|align=center]]
<br>
Then it means that the VirtualBox VM can't even start up. Goto the Oracle VM VirtualBox Manager and look at the logs. You reach the logs by right clicking on the default virtual machine and picking logs.
<br>
[[/images/VBOX_mgr.JPG|align=center]]
<br>
[[/images/VBOX_logs.JPG|align=center]]
* If the Vbox logs say something like:

``` Failed to open/create the internal network 'HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter #2' (VERR_INTNET_FLT_IF_NOT_FOUND).
Failed to attach the network LUN (VERR_INTNET_FLT_IF_NOT_FOUND). ```

It strongly implies that you did <strong>NOT</strong> install the NDIS5 Driver

[[/images/DockerToolboxCropsChoices.JPG|align=center]]


* If there is no "default" machine in the Oracle VM VirtualBox Manager then it means that the Docker Quickstart Terminal's initial run failed to create one. Here are some handy tools to help understand what is happening:
 * To see what virtual machines are available:
<br>
``` $> docker-machine ls ```
<br>
``` NAME      ACTIVE   DRIVER       STATE     URL   SWARM   ERRORS ```
<br>
``` default   -        virtualbox   Stopped                 ```
 * To start up a virtual machine so that it can be used with docker
<br>
``` $> docker-machine start default 
(default) Starting VM...
Started machines may have new IP addresses. You may need to re-run the `docker-machine env` command. ```

* To enable the docker (as opposed to the docker-machine) commands to work, you need to set some environment variables that tell the docker commands how to contact the VM you are running the docker-engine on.  This is accomplished via:
``` $> docker-machine env default ```
<br>
``` export DOCKER_TLS_VERIFY="1" ```
<br>
``` export DOCKER_HOST="tcp://192.168.99.100:2376" ```
<br>
``` export DOCKER_CERT_PATH="/Users/username/.docker/machine/machines/default" ```
<br>
``` export DOCKER_MACHINE_NAME="default" ```
<br<
``` # Run this command to configure your shell: ```
<br>
``` # eval "$(docker-machine env default)" ```
<br>
The last line (in this case on a mac so I get ``` # eval "$(docker-machine env default)" ``` tells you what to run in the terminal you are using to enable the needed env variables. It even handles command.com terminals!
 * If you need to recreate your virtual machine or the virtual machine creation in the Docker Quickstart Terminal has failed you can do:
<br>
``` docker-machine create -d virtualbox default ```
<br>
and then you probably also need to do:
<br>
``` docker-machine regenerate-certs default ```
<br>
and then you will need to redo the ``` docker-machine env default ``` referenced above. This is a good way to see what the errors are if the virtual machine creation is causing you problems.  Also, there are alot of advanced options for the vm creation.
 
# Building
* If you the error "make: warning:  Clock skew detected.  Your build may be incomplete." then the clock on your docker machine is out of sync with your host. Fix as follows
~~~~
docker-machine ssh default "sudo date -u $(date -u +%m%d%H%M%Y)"
~~~~
You may see the same problem in your next session, so just run the same command again. For more details see this [article](http://stackoverflow.com/questions/24551592/how-to-make-sure-dockers-time-syncs-with-that-of-the-host)

# Network Connectivity

* If you experience network connectivity issues please execute the following commands from the Docker terminal and provide the output along with a description of your issue

1. Current host network settings

   ``` ipconfig ```

2. Enter the docker VM

   ```  docker-machine ssh default  ```

 2.1 Docker version

   ``` docker version ```

 2.2 Current VM network settings

   ``` ifconfig ```

 2.3 Current VM DNS server

   ``` cat /etc/resolv.conf ```

 2.4 Current iptables rules

   ``` sudo iptables-save ```