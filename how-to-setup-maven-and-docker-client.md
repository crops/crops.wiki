# How to setup ```maven``` and ```docker-client```

### Installation and configuration of maven
Like many things in the java world, [maven](http://maven.apache.org/download.cgi) is provided as a compressed archive. There are some [installation](http://maven.apache.org/install.html) instructions. For convenience, I install maven at the root ```C:/apache-maven-3.3.9/```. You will need to add an environment variable for either ```MAVEN_HOME``` or ```M2_HOME``` (I'm not clear which), to the path where you installed maven. You will also need to have a JDK installed, not just a JRE. On Windows, if you used the [Oracle JDK installer](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (recommended), you should set the ```JAVA_HOME``` environment variable to ```C:/Program Files/Java/jdk1.8.0_71``` or whatever your version is. If you want to run things from the command-line, which is recommended, you will want to add ```%JAVA_HOME%/bin;``` and ```%MAVEN_HOME%/bin;``` to your ```PATH``` environment variable.

![inlineimage](images/MavenEnvVars.png)

Next you will want to get past the Intel proxies. One of the powerful things about maven is that it will download jar file dependencies from [Maven Central](http://search.maven.org). However, it will ignore command-line or environment variable proxy settings. It wants you to set things up in your ```$HOME/.m2/settings.xml``` file. This file _is not_ created for you. If you do not create your own, the default file will be used (```$MAVEN_HOME/conf/settings.xml```). There are [instructions](https://maven.apache.org/guides/mini/guid-proxies.html) about how to configure your proxy settings. For the impatient, the following should work:

```
<settings>
  <proxies>
   <proxy>
      <id>jf-http-proxy</id>
      <active>true</active>
      <protocol>http</protocol>
      <host>proxy.jf.intel.com</host>
      <port>911</port>
      <nonProxyHosts>*.intel.com|127.0.0.1|localhost</nonProxyHosts>
    </proxy>
   <proxy>
      <id>jf-https-proxy</id>
      <active>true</active>
      <protocol>https</protocol>
      <host>proxy-chain.intel.com</host>
      <port>912</port>
      <nonProxyHosts>*.intel.com|127.0.0.1:*|localhost:*</nonProxyHosts>
    </proxy>
  </proxies>
</settings>
```
### Cloning docker-client source and running tests
The docker-client package was originally written by [spotify](https://developer.spotify.com/) and is publicly available on [GitHub](https://github.com/spotify/docker-client).
1. ```git clone https://github.com/spotify/docker-client.git```
2. ```cd docker-client```
3. ```mvn test```
This will let you know if your Docker Toolbox, maven, jdk, proxies, etc. are configured properly and give you and idea of what docker-client is capable of doing. Looking through the source of some of the tests or reading the README on Github gives us an idea of how to write our own code using docker-client. But first, let's generate a maven project.

> NOTE: These tests will close all running Docker containers. The following example was run out-of-order, with the crops-zephyr-0-7-2-src container already running.

### Generate and build your first project
Now that you have maven installed and your environment is setup properly, follow along with [Maven in 5 Minutes](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) to get going.

1. ```mkdir simple-maven-docker-client-project && cd simple-maven-docker-client-project```
2. ```mvn archetype:generate -DgroupId=org.yocto.crops -DartifactId=docker -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false```<br>
![inlineimage](images/MavenGenerate.png)
3. ```cd docker``` and look around at the default folder structure.
3. ```mvn package``` to compile and run tests.<br>
![inlineimage](images/FirstBuild.png)

### Adding docker-client and doing something interesting
Since maven is aware of dependencies through the POM file (```docker/pom.xml```), adding docker-client to the file is all that is needed for it to be fetched from Maven Central and added to your repository (```$HOME/.m2/repository```). The maven-archetype-quickstart plugin which generated the skeleton project has already added a dependecy on ```junit```:
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>org.yocto.crops</groupId>
  <artifactId>docker</artifactId>
  <packaging>jar</packaging>
  <version>1.0-SNAPSHOT</version>
  <name>docker</name>
  <url>http://maven.apache.org</url>
  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>3.8.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```
So all we need to do is add a dependency on docker-client:
```
        ...
	<dependency>
	  <groupId>com.spotify</groupId>
	  <artifactId>docker-client</artifactId>
	  <version>3.5.12</version>
	</dependency>
  </dependencies>
</project>
```

Now edit your App.java file (```docker/src/main/java/org/yocto/crops/App.java```) to look like the following:
```
package org.yocto.crops;

import java.util.List;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.spotify.docker.client.DefaultDockerClient;
import com.spotify.docker.client.DockerCertificateException;
import com.spotify.docker.client.DockerClient;
import com.spotify.docker.client.DockerClient.ExecCreateParam;
import com.spotify.docker.client.DockerException;
import com.spotify.docker.client.LogStream;
import com.spotify.docker.client.messages.Container;

/**
 * Hello world!
 *
 */
public class App 
{
	private static DockerClient docker;
	private static String container_id;
	private static String execId;
	private static final Logger log = LoggerFactory.getLogger(App.class);
	private static final String bin_dir = "/opt/zephyr-sdk/sysroots/i686-pokysdk-linux/usr/bin";
	private static final String arch_prefix = "arc-poky-elf";
	
	
    public static void main( String[] args )
    {
    	// Create a client based on DOCKER_HOST and DOCKER_CERT_PATH env vars
    	// This assumes you have run 'eval $(docker-machine env default)'
    	try {
			docker = DefaultDockerClient.fromEnv().build();
		} catch (DockerCertificateException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
    	try {
			List<Container> containers = docker.listContainers();
			for(Container container : containers) {
				for( String name : container.names())
				{
					if(name.contains("crops-zephyr-0-7-2-src"))
					{
						container_id = container.id();
						break;
					} else {
						container_id = null;
					}
				}
				if (container_id != null)
					break;
			}
		} catch (DockerException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
    	try {
			execId = docker.execCreate(container_id, new String[] {bin_dir + "/" + arch_prefix + "/" + arch_prefix + "-gdb", "--version"},
					ExecCreateParam.attachStdout(),
					ExecCreateParam.attachStderr());
		} catch (DockerException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
    	try {
			LogStream stream = docker.execStart(execId);
			String output = stream.readFully();
			System.out.println(output);
		} catch (DockerException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
    	try {
			System.out.println("Exited with exit code: " + docker.execInspect(execId).exitCode() + "\n");
		} catch (DockerException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
    }
}
```

### Executing your changes
1. ```mvn package```
2. ```java -cp target/docker-1.0-SNAPSHOT.jar org.yocto.crops.App```
![inlineimage](images/SecondBuild--Failure.png)
3. Double check that dependencies have been downloaded ```mvn clean dependency:copy-dependencies package```. Notice that we have ganged several mvn commands into one.
3. Run it again with ```java -cp target/docker-1.0-SNAPSHOT.jar org.yocto.crops.App```. It fails with the same error. This is because the classpath is not correct.
3. Instead run ```mvn exec:java -D exec.mainClass=org.yocto.crops.App``` (Notice the class name is in typical java dot notation):
![inlineimage](images/ThirdBuild--Success.png)

-----------------------------------

> TODO: Add tests

-----------------------------------

### Development in the Eclipse IDE environment
1. If you haven't already, download the [Eclipse Installer](https://www.eclipse.org/downloads/). The installer is highly recommended vs. a standard download since it has more behind the scenes to keep your system up to date and install new software.
2. Create a new, clean, Eclipse IDE for Java Developers. This will include Maven support (the m2e plugin). <br>
![inlineimage](images/EclipseIDEForJavaDevelopers.png)
![inlineimage](images/Installing-Java-Mars.png)
3. Launch your fresh new Eclipse IDE.<br>
![inlineimage](images/Launch-Mars-Eclipse.png)
4. Use the ```simple-maven-docker-client-project``` folder we created earlier for the workspace.<br>
![inlineimage](images/EclipseWorkspace.png)
5. Change to Workbench <br>
![inlineimage](images/EclipseWorkbench.png)
6. Import project (File > Import... > Other... > Maven > Existing Maven Projects) <br>
![inlineimage](images/FileImportOtherMavenExistingMavenProjects.png)
7. Next. Root Directory : Browse... <br>
![inlineimage](images/RootDirectoryBrowse.png)
8. Select Root Folder. Ok. <br>
![inlineimage](images/SelectRootFolderOk.png)
9. Finish. <br>
![inlineimage](images/Finish.png)
10. Open the docker folder. Double-click on pom.xml. Notice the group and artifact ID settings. <br>
![inlineimage](images/POM.png)
11. Click on Depenencies tab. Notice junit and docker-client dependencies (and versions). <br>
![inlineimage](images/Dependencies.png)
12. Open src/main/java/org.yocto.crops folder. Double-click App.java <br>
![inlineimage](images/AppJava.png)
13. Double-click next to line 42 to set a breakpoint. <br>
![inlineimage](images/SetBreakpointOnLine42.png)
14. Click "Debug" to compile, launch and halt at breakpoint. <br>
![inlineimage](images/DebugApp.png)
15. Accept the perspective context switch. <br>
![inlineimage](images/ConfirmPerspectiveSwitch.png)
16. Failure! The Docker environment variables from ```eval $(docker-machine env default)``` are not known to Eclipse. <br>
![inlineimage](images/DebugFailure--ContainersNotRunning.png)
17. Click the red square to stop debugging. Click the XX to terminate the debug session. Return to the Java perspective. <br>
![inlineimage](images/JavaPerspective.png)
18. In the Docker Quickstart Terminal, run ```docker-machine env default``` to find out what variables are needed: <br>
![inlineimage](images/DockerMachineEnvDefault.png)
19. In Eclipse, choose Run > Run Configurations ... > Environment tab and add variables: <br>
![inlineimage](images/RunRunConfigurationsEnvironmentVariables.png)
20. After you've added the variables and click run. Success! <br>
![inlineimage](images/RunSuccess.png)
21. Now, about that pesky SLF4J warning... install log4j!
22. We could add an Orbit repository to Eclipse. Help > Install New Software... > Add  with the following URL: http://download.eclipse.org/tools/orbit/downloads/drops/R20151118145958/repository/ 
: <br>
![inlineimage](images/AddOrbitRepository.png)
23. Type "log4j" into the filter box and select SLF4J-Log4J implementation and source (so we can debug into if needed): <br>
![inlineimage](images/SLF4J-Log4J-Impl.png)
24. But, the maveny way to do it is to add it to the dependencies in the POM file, since it is a jar not an eclipse plugin. We can use the [Orbit site](http://download.eclipse.org/tools/orbit/downloads/drops/R20151118145958/) to figure out the class name and version (search for "log4j"). But it's actually easier to search Maven Central (search.maven.org)<br>
![inlineimage](images/org-slf4j-log4j-pom-dependency.png)

(quick notes before I fall asleep)
You also need slf4j-log4j12 (the bindings)
You also need src/main/resources/log4j.properties AND log4j.xml
Without all of the above you will continue to get warnings or errors.

If it is all working, you get a [lot of output](debug.log).