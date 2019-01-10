# The Arduino Pinball Controller


The APC is a controller for Williams pinball machines. It contains all the circuitry required to run a Williams pinball machine from System 6 to System 11c:

* Display interface for all corresponding display types
* 24 Solenoid drivers
* Lamp matrix drivers for 64 lamps
* Switch matrix drivers for 64 switches
* SD card interface (to store audio files, highscores and settings)
* Audio amplifier with two channels (to play music and sound effects simultaneously / can be changed to single channel stereo)
* Interface for auxiliary hardware

 Hence the APC can replace all CPU, power driver and sound related boards. However, you still need the power supply board and the interconnect boards used by several System 11 games.

![Arduino Pinball Controller](https://github.com/AmokSolderer/APC/blob/master/DOC/PICS/BKopen.JPG)
It uses an Arduino Due 

It has been tested with System 7 and System 11 machines, but it should work with System 6 and System 9 also.