ROSBAG Notes

Author: Cole Macdonald
Tests Ran: Sunday March 18th, 2018
Written: Sunday March 25th, 2018


Summary of Results
 - Range of frames per second recorded was (5.66, 12.1) decreasing with number of topics recorded
 	- 1 video topic and 1 string topic resulted in a frame rate of ~ 10-11 when provided a good input feed
 	- video quality was good at anything higher than 6.5 fps

 - Good video as described above required ~ 10 mb/s of video and ~ 0.9 mb/image

 - ROSBAGS can be compressed automatically and (de)compressed on demand
 - Can play compressed BAGS but expect video quality to degrade
 - Two modes of compression available:
 	- bz2 (default)
 		- compresses to ~ 55% of the original
 		- poor play quality
 	- lz4
 		- compresses to ~ 90% of the original
 		- good play quality

 - HOW CAN THIS BE USED BY AUVIC:
 	- rosbags show a lot of promise for use in debugging the system outside of the pool
 		- record important topics (that are hard to simulate) for later playback
 	- as one of the main concerns for us is video quality we should work to limit the amount of topics recorded into a single bagfile
 		- limit to sensors (or the abstraction level above sensors) in order to get the most accurate simulation of the system

 - It is possible to use launch files to initiate the play of bagfiles
 	- if we have multiple bag files they can be launched together to ensure more consistent timing


Using ROSBAGS

 - To record a ROSBAG use the following command syntax:
 		rosbag record <topic1> <topic2> ...

 		- to record directly to a compressed file add option -bz2 or -lz4 

 - To replay a ROSBAG, compressed or not
 		rosbag play <name_of_bagfile>

For further information on using rosbags with the command line, visit: www.wiki.ros.org/rosbag/Commandline