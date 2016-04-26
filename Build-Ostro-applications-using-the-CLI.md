##  Build default Ostro OS image  ##

* Create a build directory under your $HOME directory  <br>
Example :<br><br>
<strong>```mkdir $HOME/ostro-workdir;cd $HOME/ostro-workdir``` </strong>

* Run bitbake.ostro with your required target <br>
Example :<br><br>
<strong>```bitbake.ostro ostro-image-noswupd```</strong>

* After the build completes the image can be found in $HOME/ostro-workdir/images<br>

##  Build a custom Ostro OS image  ##

* Create a build directory under your $HOME directory  <br>
Example :<br><br>
<strong>```mkdir $HOME/ostro-workdir;cd $HOME/ostro-workdir```</strong>

* Download layer metadata in $HOME/ostro-workdir/ostro-shared <br>
Example :<br><br>
<strong>```$HOME/ostro-workdir/ostro-shared/layers/my-layer```</strong>

* Add my-layer path to $HOME/ostro-workdir/ostro-shared/conf/ostro.layers <br>
Example :<br><br>
<strong>```OSTRO_LAYERS += "/ostro/ostro-shared/layers/my-layer"```</strong>

* Add required package to $HOME/ostro-workdir/ostro-shared/conf/ostro.conf <br>
Example :<br><br>
<strong>```IMAGE_INSTALL_append += "my_package_name"```</strong>

* Run bitbake.ostro with your required target <br>
Example :<br><br>
<strong>```bitbake.ostro ostro-image-noswupd```</strong>

* After the build completes the image can be found in $HOME/ostro-workdir/images <br>