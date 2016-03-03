```
#!/bin/bash
git clone http://git.yoctoproject.org/git/eclipse-poky
cd ./eclipse-poky
git ls-remote
# The hidden ref we want is:
#	f802f36803b07ae3c131473f74148faed86dc35e	refs/todor/mars-crops
git pull origin refs/todor/mars-crops:refs/heads/mars-crops
git checkout mars-crops
scripts/setup.sh
# Use the full path to the eclipse that was just setup
# We need to use local git (-l) since there is no public branch
# eclipse-poky branch = mars-crops
# poky branch (for documentation) = master
# tag for this build = r0
ECLIPSE_HOME=`readlink -f eclipse` scripts/build.sh -l mars-crops master r0
```