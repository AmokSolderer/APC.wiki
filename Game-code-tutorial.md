
***
# How to create my own game code?

Let‘s assume you just built your own APC board and put it in your pinball machine. You have probably tested the adapted BaseCode.ino as described in the [main WIKI](https://github.com/AmokSolderer/APC/wiki) and now you‘re keen to write your own stuff. This document will use the generation of a new Rollergames code sheet as an example to explain how to do so. Please use the [APC software reference](https://github.com/AmokSolderer/APC/blob/master/DOC/Software/APC_SW_reference.pdf) to get an overview about the available commands and variables.

## 1 Adding a new codesheet
First of all copy your modified BaseCode.ino and rename it to a new .ino file in the APC folder. In my case I create the file Rollergames.ino in the APC folder where APC.ino, BlackKnight.ino and so on are already present. Then change all BC_ prefixes to those of your own game or you will get compilation errors. For the Rollergames, I change them all to RG_.
### 1.1 The GameDefinition structure
After changing all the prefixes, my GameDefinition structure looks like this:

    struct GameDef RG_GameDefinition = {
        RG_setList,                           // GameSettingsList
        (byte*)RG_defaults,                   // GameDefaultsPointer
        "RG_SET.BIN",                         // GameSettingsFileName
        "RG_SCORE.BIN",                       // HighScoresFileName
        RG_AttractMode,                       // AttractMode
        RG_SolTimes};                         // Default activation times of solenoids

Every game has its own highscore and settings file to be stored on the SD card. The two filenames  tell the system which names to use. They can be chosen freely as long as they don‘t exceed 8 characters. The other variables have to be defined as follows.
### 1.2 Changing the settings menu
RG_setList has to be a list of SettingTopic structures. They determine how the game settings menu of my Rollergames machine will look like and how these settings will be handled. As an example there is a 'God Mode' defined in the Base Code settings (whatever this might be, but it can't harm to have one). I leave it as it is, which makes my settings list look like this:

    struct SettingTopic RG_setList[5] = {{"  GOD   MODE  ",HandleBoolSetting,0,0,0}, // defines the game specific settings
		{" RESET  HIGH  ",RG_ResetHighScores,0,0,0},
		{"RESTOREDEFAULT",RestoreDefaults,0,0,0},
		{"  EXIT SETTNGS",ExitSettings,0,0,0},
		{"",NULL,0,0,0}};

As you can only turn this mode on or off, we define it as a boolean setting (for more details on settings refer to the SelSetting command in the APC_Software_Reference). 
The „Restore Defaults“ and „Exit Settings“ topics are probably self explaining and the last one filled with zeros is necessary to indicate the end of the list.  
Now that we have defined the game settings menu we also need the corresponding setting values. The APC software uses an array of 64 byte to store those values:

    byte game_settings[64];		// game settings to be stored on the SD

When a SD card is detected during startup and a file with the name specified above is found (RG_SET.BIN) then its content is read into the game_setting array. If a file could not be found the pointer on position 2 of the game definition (RG_defaults) is used to read the default values. These values are also used if you choose Restore Default in the game settings menu.  
As I want to have to non-god mode as default, I can leaves the array as it is: 

    const byte RG_defaults[64] = {0,0,0,0,0,0,0,0,		// game default settings
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0};

The default values have to be in the same order as the elements in PB_setList.  
If you want to know more about the settings system, please refer to the APC_setList in APC.ino, since the SettingTopic structure is also used for the system settings. That means you can find all the stuff mentioned above again in the APC.ino file with some real content and APC_ as the prefix. 
The next topic of my game definition tells the system how to enter the game code. Since a normal game starts with the attract mode, the corresponding pointer is named RG_AttractMode. For starters just uncomment the RG_AttractMode copied from the Base Code and change it to this:  

    void RG_AttractMode() {
	  DispRow1 = DisplayUpper;
	  DispRow2 = DisplayLower;
	  WriteUpper("MY NEW GAME     ");}

The last topic of my new game definition is the RG_SolTimes. This is quite important as it tells the system what is the default turn on time for each solenoid in milliseconds.  
To understand the importance of this just remember that we have different kinds of solenoids in a pinball machine and that motors, magnets and flashers are also handled by the solenoid drivers. Strictly spoken this solenoid times should be set before you even activate your solenoids for the first time because otherwise you won‘t be able to test them properly. However for the beginning you can fill all values with 30 which is not enough to really activate a motor or a magnet but at least you won‘t have any burnt coils because of the turn on times being too long.  
For my Rollergames I choose 100ms for all flashers, 999ms for motors and relays. For solenoids 30ms is a good value to start and if you want more power try it with 50ms.
### 1.3 Adding a new game
Now that we have completed the game definition, we have to make the system use it. There is a subroutine named RG_init for this where RG_GameDefinition is selected.

    void RG_init() {
	ACselectRelay =  RG_ACselectRelay;	// assign the number of the A/C select relay
	GameDefinition = RG_GameDefinition;}	// read the game specific settings and highscores

Finally the new game code must be implemented into the APC.ino program. For this you have to locate the „Active Game“ menu entry in the APC_setList. 

    {" ACTIVE GAME ",HandleTextSetting,&TxTGameSelect[0][0],0,4},

The handler indicates a text setting with the different text entries being in TXTGameSelect. Increase the last number by one, as this is the number of available settings and we're about to add one. The 4 from above means that I have 5 game entries (the system starts counting with 0). After that I change TXTGameSelect to

    char TxTGameSelect[5][17] = {{" BASE  CODE     "},{" BLACK KNIGHT   "},{"    PINBOT      "},{"  USB  CONTROL  "},{"  ROLLERGAMES   "}};

which means that from now on Rollergames will be listed in my „Active Game“ selection  menu and the variable APC_setting[ActiveGame] will become 4 when Pinbot is selected.  

The last step is to locate Init_System2 in APC.ino where the initialization routine of the selected game is called after the system has started. With my Pinbot included the switch statement of my selected game looks like this:

	void Init_System2(byte State) {
	switch(APC_settings[ActiveGame]) {	// init calls for all valid games
	case 0:
		BC_init();
		break;
	case 1:
		BK_init();
		break;
	case 2:
		PB_init();
		break;
	case 3:
		USB_init();
		break;
	case 4:
		RG_init();
		break;
	default:
		WriteUpper("NO GAMESELECTD  ");
		while (true) {}
	}

If you start this, your pinball will first complain about missing files for highscores and game settings. After that it should show „MY FIRST GAME“ in the displays and that was it. Now it's time  to add some functionality.

## 2 Basic game functions

Until now we just have shown some text in the displays, so it's time to add some functionality.

### 2.1 Lamps

In order to use lamps we have to set the LampPattern pointer to an array which stores the state of all lamps. The array consists of lamp columns with each one storing the state of 8 lamps. That means we need 8 columns to store the state of all 64 lamps. If you don't want to do something fancy, you don't have to care about this, just be sure to add

    LampPattern = LampColumns;		// point to the standard lamp array

to your code. This will make your system use the standard lamp array which is used by all lamp related commands.

Turning on a lamp is quite simple. Just get the number of the lamp you want to turn on from your pinball's manual and use

    TurnOnLamp(LampNumber);

to do so. The corresponding command to turn it off is

    TurnOffLamp(LampNumber);

If you want to make a lamp blink use

    AddBlinkLamp(LampNumber, Period in ms);

To stop the blinking use

    RemoveBlinkLamp(LampNumber);

Note that all lamps having the same blinking period are blinking synchronously.

With all the above added, our programm should look like this:

    void RG_AttractMode() {                          // Attract Mode
	DispRow1 = DisplayUpper;
	DispRow2 = DisplayLower;
	WriteUpper("MY NEW GAME     ");
	LampPattern = LampColumns;                   // point to the standard lamp array
	TurnOnLamp(53);
	AddBlinkLamp(54, 250);}

In this example lamp 53 is turned on permanently while lamp 54 is blinking with a period of 250ms (4 times per second)

### 2.2 Switches

The APC offers two ways to use switches. First you can use

    QuerySwitch(SwitchNumber);

to get the current status of a switch. A return value of 'true' means that the switch is activated.

The second way is to use a switch handler, which is a program that is called when a switch is activated or released. For now we want to handle only switches being activated.

    Switch_Pressed = RG_TestSW;
    Switch_Released = DummyProcess;

If a switch is activated (pressed) the routine RG_TestSW will be called with the switch number as the argument. As we don't want to handle released switches, we just set the Switch_Released pointer to the DummyProcess, which does exactly nothing.

*********** EDIT ************

## 3 The Attract Mode
Until now I just used the attract mode to show a message and enter the testmode. This is of course a bit lame since a normal attract mode features some fancy lightshow and displays status and highscore messages.
### 3.1 ShowLampPatterns
The ShowLampPatterns command provides an easy way to show complex lamp animations. To use it I create an array of LampPat structures, they consist of a 16bit duration value which determines how long a pattern is shown in ms and the corresponding lamp pattern array which has a bool value for every lamp status. A simple example could look like this:

    const struct LampPat PB_AttractPat1[4] = {{300,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0},
    {300,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0},
    {300,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1},
    {0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0}};

This displays the first third of all lamps for 300ms, then the second third and so on. The duration of the last pattern has to be zero to indicate the end (the lamp states of the last entry is ignored.  

To show it, the global variable PatPointer must point to PB_AttractPat1 and FlowRepeat specifies the number of repetitions to be shown. Hence, if I add

	PatPointer = PB_AttractPat1;
	FlowRepeat = 100;
	ShowLampPatterns(0);

to my attract mode, I get 100 cycles of the sequence above.  
ShowLampPatterns stores the number of the timer it currently uses in the ByteBuffer3 variable. That means I have to kill this timer if I want to stop this process before the 100 cycles have been completed.  
If, on the other hand, the cycles have been completed, ShowLampPatterns will call the process to which LampReturn is pointing. This can be used to show the next lamp pattern cycle.

### 3.2 Attract mode display cycling
Usually the basic stuff being displayed during attract mode is the name of the machine, the points of the last game (if there was any) and the highscores.

    void PB_AttractDisplayCycle(byte Event) {
      PB_CheckForLockedBalls(0);
      switch (Event) {
        case 0:
          WriteUpper2("THE APC       ");
          ActivateTimer(50, 1, ScrollUpper);
          ActivateTimer(900, 1, PB_AttractScroll);
          WriteLower2("              ");
          ActivateTimer(1400, 1, ScrollLower);
          if (NoPlayers) {                                     // was there a previous game?
            Event++;}                                          // proceed to case 1 next time
          else {                                               // no previous games since power on
            Event = 2;}                                        // skip case 1
          break;
        case 1:                                                // show points of previous game
          WriteUpper2("              ");                       // erase display
          WriteLower2("              ");
          for (i=1; i<=NoPlayers; i++) {                       // display the points of all active players
            ShowNumber(8*i-1, Points[i]);}
          ActivateTimer(50, 1, ScrollUpper);
          ActivateTimer(900, 1, ScrollLower);
          Event++;
          break;
        case 2:                                                // Show highscores
          WriteUpper2("1>     2>     ");
          WriteLower2("              ");
          for (i=0; i<3; i++) {
            *(DisplayUpper2+8+2*i) = DispPattern1[(HallOfFame.Initials[i]-32)*2];
            *(DisplayUpper2+8+2*i+1) = DispPattern1[(HallOfFame.Initials[i]-32)*2+1];
            *(DisplayUpper2+24+2*i) = DispPattern1[(HallOfFame.Initials[3+i]-32)*2];
            *(DisplayUpper2+24+2*i+1) = DispPattern1[(HallOfFame.Initials[3+i]-32)*2+1];}
          ShowNumber(23, HallOfFame.Scores[0]);
          ShowNumber(31, HallOfFame.Scores[1]);
          ActivateTimer(50, 1, ScrollUpper);
          ActivateTimer(900, 1, ScrollLower2);
          Event++;
          break;
        case 3:
          WriteUpper2("3>     4>     ");
          WriteLower2("              ");
           for (i=0; i<3; i++) {
            *(DisplayUpper2+8+2*i) = DispPattern1[(HallOfFame.Initials[6+i]-32)*2];
            *(DisplayUpper2+8+2*i+1) = DispPattern1[(HallOfFame.Initials[6+i]-32)*2+1];
            *(DisplayUpper2+24+2*i) = DispPattern1[(HallOfFame.Initials[9+i]-32)*2];
            *(DisplayUpper2+24+2*i+1) = DispPattern1[(HallOfFame.Initials[9+i]-32)*2+1];}
          ShowNumber(23, HallOfFame.Scores[2]);
          ShowNumber(31, HallOfFame.Scores[3]);
          ActivateTimer(50, 1, ScrollUpper);
          ActivateTimer(900, 1, ScrollLower2);
          Event = 0;}
        ActivateTimer(4000, Event, PB_AttractDisplayCycle);}

    void PB_AttractScroll(byte Dummy) {
      WriteUpper2("PINBOT        ");
      AddScrollUpper(1);}

In order to start the display cycling, the The PB_AttractDisplayCycle subroutine has to be called once from the attract mode. After that it can be regarded as an own and independent process which calls itself all 4s to update the displays.  
As the timer number is not stored this time, the only way to stop this process is to call KillAllTimers() which kills all timers and therefore stops all processes. Normally this is not the most elegant way of process handling, but as the attract mode has quite some processes running, it makes sense to stop everything and start from scratch when leaving it.


***
