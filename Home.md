# The Arduino Pinball Controller
![APC 2.0](https://github.com/AmokSolderer/APC/blob/master/DOC/PICS/APC.JPG)
## Overview

The APC is a controller for Williams pinball machines. It uses an Arduino Due and contains all the circuitry required to run a Williams pinball machine from System 6 to System 11c (and the compatible Data East machines):

* Display interface for all corresponding display types
* 24 Solenoid drivers
* Lamp matrix drivers for 64 lamps
* Switch matrix drivers for 64 switches + 8 non matrix switches
* SD card interface (to store audio files, highscores and settings)
* Audio amplifier with two channels (to play music and sound effects simultaneously / can be changed to single channel stereo)
* Hardware extensions interface (the pinout is compatible to the Sound Overlay Solenoid Board used in games like Whirlwind, but it is upgraded a bit to support all kind of self made hardware)

To summarize the above it can be said that the APC does replace all CPU, power driver and sound related boards. That means you still need the power supply board and the interconnect boards used by several System 11 games.

To see the APC in action take a look at my video:

BK game video

The following picture shows the APC in a Black Knight with the LED Expansion board connected to the hardware extensions interface.

![Arduino Pinball Controller](https://github.com/AmokSolderer/APC/blob/master/DOC/PICS/BKopen.JPG)

A short video with this setup can be found here

LED video

The LED expansion board is a self made board to control WS2812 based LED-Strips with the APC. In this case it's used just as an example. For more information about this board please refer to corresponding section in the WIKI.

Link hardware section

Basically the hardware extensions interface is an 8 bit bus with several enable signals which can be used for all kinds of additional hardware.

## Current Status (Jan 2019)

### Hardware

The APC revision you see in the pictures and videos is 2.0 which had issues with the reset circuit and was therefore reworked to 2.1. Even though this works flawlessly for more than a year now, I am about to built one board of APC revision 2.2.

The changes are minor:
* Lamp driver changed to cut down the parts list by one IC and a resistor network
* Layout change to improve the EMI robustness of the data bus
* Layout change of the audio amplifier to avoid the loudspeaker connector being next to the amplifier IC (which can be awkward if you want to mount a heatsink)

I have tested the APC in a Black Knight (System 7) and a Pinbot (System 11a), but I checked the connector pinouts and it should work with System 6, System 9 and the compatible Data East machines also.

In the Pinbot I had to cut some cable ties and open up the wiring harness a bit in order to make the cable connectors reach their corresponding counterparts on the board. This is necessary as the APC is much smaller than the original circuit boards and the location of the connectors differs from System6 to System11.

Pic Pinbot

### Software

The software consists of two parts: the operating system APC.ino which controls the hardware and offers an application interface (API) for the game specific software to use. For an overview of the available API variables and commands please take a look at the
[APC software reference](https://github.com/AmokSolderer/APC/blob/master/DOC/Software/APC_SW_reference.pdf).

I have written game codes for my Black Knight and Pinbot. They are still not final, but good enough to have fun with and to use as a reference when writing own code. As a startup guide how to start writing game code I have written a short tutorial in the [wiki](https://github.com/AmokSolderer/APC/wiki) section.

However apart from writing new game code and generating sound samples the following software improvements are pending:
* Implementation of a better error handler
* Support for more displays 

