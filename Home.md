# The Arduino Pinball Controller


The APC is a controller for Williams pinball machines. It uses an Arduino Due and contains all the circuitry required to run a Williams pinball machine from System 6 to System 11c:

* Display interface for all corresponding display types
* 24 Solenoid drivers
* Lamp matrix drivers for 64 lamps
* Switch matrix drivers for 64 switches
* SD card interface (to store audio files, highscores and settings)
* Audio amplifier with two channels (to play music and sound effects simultaneously / can be changed to single channel stereo)
* Interface for auxiliary hardware (the pinout is compatible to the Sound Overlay Solenoid Board used in games like Whirlwind, but it is upgraded a bit to support all kinds of self made hardware)

To summarize the above it can be said that the APC does replace all CPU, power driver and sound related boards. That means you still need the power supply board and the interconnect boards used by several System 11 games.

To see the APC and the LED Expansion board in action take a look at my video:

The following picture shows the APC in a Black Knight with the LED Expansion board connected to the Auxiliary hardware interface.

![Arduino Pinball Controller](https://github.com/AmokSolderer/APC/blob/master/DOC/PICS/BKopen.JPG)

A short video with this setup can be found here

The LED expansion board is a self made board to control WS2812 based LED-Strips with the APC. In this case it's used just as an example. For more information about this board please refer to corresponding section in the WIKI.

Basically the aux hardware interface is an 8 bit bus with several enable signals which can be used for all kinds of additional hardware.

The APC can also be used in System11 machines like this Pinbot.

It has been tested with a Black Knight (System 7) and a Pinbot (System 11a), but I checked the connector pinouts and it should work with System 6 and System 9 also.

### Current Status (Jan 2019)
