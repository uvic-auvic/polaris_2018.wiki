Make sure to also check out ROS tutorials at http://wiki.ros.org/ROS/Tutorials.

# Launchfiles

# Packages

|package|Purpose|
|---|---|
|Monitor| To monitor the computer system: such as devices attached, resource usage and OS errors|
|[Navigation](https://github.com/uvic-auvic/polaris/wiki/Navigation)|Processes what the motors should do while considering vehicle dynamics|
|Peripherals|Implementation of low hardware control|
|DSP|Code to allow digital signal processing|
|Webgui|Host a server that displays the GUI|
|Vision|Focuses on recognizing pre-chosen objects|
|AI|The decision maker of the submarine|

# Nodes

| Node |  Package | Purpose |
|---|---|---|
|[Serial Manager](https://github.com/uvic-auvic/polaris/wiki/Serial-Manager) | Monitor | To find the location of devices on serial ports and make that information available via service call|
|Hydrophones|Peripherals|Enumerates hardware settings and low level calls to the hydrophone hardware|
|Motor Controller|Peripherals|Enumerates hardware settings and low level calls to the motor controller hardware|
|Power Board|Peripherals|Enumerates hardware settings and low level calls to the motor controller hardware|
|Control System|[Navigation](https://github.com/uvic-auvic/polaris/wiki/Navigation)|Tracks the motion of the submarine vs the desired motion, performs feedback and passes corrections onto other systems|
|RPM Controller|[Navigation](https://github.com/uvic-auvic/polaris/wiki/Navigation)|Allows setting of the RPM of individual thrusters |
|Thrust Mapper|[Navigation](https://github.com/uvic-auvic/polaris/wiki/Navigation)|Translates the desired motion from the control system into thruster commands|
|Server| WebGUI|Hosts the html pages that are used to display the webgui. Most dynamic functionality implemented in javascript|
