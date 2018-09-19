Start in your local copy of Polaris, which is pulled from Github. ./ Will be user to reference your local copy of the repo.

The ROS folder is where all of the source and build files are located

***** Step 1 should be to always source env.sh . This modifies system to path for compiling and allows ROS commands to opperate properly. In order to avoid sourcing this file every time you can modify you .bashrc to have the file sourced automatically*****

./ros/src contains a list of packages that are part of the ROS. The packages in here are almost exclusively built by us. When external packages are needed we prefer to install the package on the OS and have ROS reference it.

