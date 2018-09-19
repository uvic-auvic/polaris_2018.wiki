Serial manager is a node which exists in the monitor package.

## Purpose

This node is responsible for finding all of devices that are attached to the submarine. Currently as of comment 113 it is only able to discover serial devices. It does this by running `ls /dev/tyyUSB*` and `ls /dev/ttyACM*`. For info, `/dev/ttyACM*` are typically Arduinos .

## Configurations

## Shortcomings