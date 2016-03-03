## eSDK/Devtool options to support initially
* add - similar to adding a file to a project, get auto recipe. Need recipe editor
* modify - see add
* build - execute devtool build.
* build-image - execute devtool build-image
* deploy-target -  interesting. Need to experiment to see correct way to have Eclipse and devtool (which deploys over the network via ssh) to interact well. Probably as simple as telling eclipse to connect to the remote gdbserver on the target by ip address.

## Mac issues
Yosemity (10.10.x) and has a bug in it's "force click" drive so that anytime you put the cursor into an Eclipse text box you may see a modal dialog that says "LookupViewService quit unexpectedly". If this happens enough to be annoying, the workaround is to go to SystemPreferences->Trackpad->Point&Click-> and uncheck the "Look up and data detectors"
 