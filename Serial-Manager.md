Serial manager is a node which exists in the monitor package.

## Purpose

This node is responsible for finding all of devices that are attached to the submarine. Currently as of comment 113 it is only able to discover serial devices. It does this by running `ls /dev/tyyUSB*` and `ls /dev/ttyACM*`. For info, `/dev/ttyACM*` are typically Arduinos .

## Configurations

Devices that the Serial Monitor are looking for can be added to `devices.json`. Every device on the in `devices.json` must be found unless it has the property of ignore and that is set to true like this `"ignore" : true`. Devices will be retried as many times as told to in json. Once all tries are out, and a connection still not established then Serial Monitor will terminate ROS.

It is common during debugging to have to comment out other peripherals that are not available. It is recommended to turn there ignore to true. Thus Serial Monitor will not terminate ROS when it is unable to find them. 

### Adding a new device

The best way to add a new device is to copy, paste and modify an existing device. Changes to `devices.cpp` can be made to add new features for detection.

## Shortcomings

Currently Serial Monitor does not find and resolve camera's. In the near future we need camera recognition so that when two or more camera's are plugged in we can grantee we know which one is front. Robosub 2018 was actually always randomly choosing which one was front. That led to some epic mistakes. 