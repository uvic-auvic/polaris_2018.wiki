Start in your local copy of Polaris, which is pulled from Github. ./ Will be user to reference your local copy of the repo.

The ROS folder is where all of the source and build files are located

1. Always run `source ./env.sh` . This modifies system to path for compiling and allows ROS commands that absolute path to function. In order to avoid sourcing this file every time you can modify you `~/.bashrc` to have the file sourced automatically

2. Run `catkin_make ./` , this will start the build process. Make sure that you have all the required external libraries. In the future we will implement a script to install these automatically.

3. Run `roslaunch ./local.launch` this will boot an instance of ROS. You can visit localhost:12345 on your computer to see an instance of the GUI.

