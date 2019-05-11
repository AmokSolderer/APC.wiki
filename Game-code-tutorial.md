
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


     ----  EDIT   -----

### 1.4 Summary
For those of you who lost track, here is my Pinbot.ino with all the parts as described above.

    // Rules for the Pinbot pinball machine

    const unsigned int PB_SolTimes[24] = {30,30,30,50,30,200,30,30,500,500,999,999,999,999,500,500,50,500,50,50,50,50,0,0}; // Activation times for solenoids

    struct SettingTopic PB_setList[4] = {{"DROP TG TIME  ",HandleNumSetting,0,3,10},
       {"RESTOREDEFAULT",RestoreDefaults,0,0,0},
       {"  EXIT SETTNGS",ExitSettings,0,0,0},
       {0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0}};

    const byte PB_defaults[64] = {5,0,0,0,0,0,0,0,	// game default settings
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0,
				      0,0,0,0,0,0,0,0};

    const struct GameDef PB_GameDefinition = {
	  PB_setList,				// GameSettingsList
	  (byte*)PB_defaults,			// GameDefaultsPointer
	  "PB_SET.APC",				// GameSettingsFileName
	  "PBSCORES.APC",			// HighScoresFileName
	  PB_AttractMode,			// AttractMode
	  PB_SolTimes};				// Default activation times of solenoids

    void PB_init() {
	  GameDefinition = PB_GameDefinition;}  // read the game specific settings and highscores

    void PB_AttractMode() {
	  DispRow1 = DisplayUpper;
  	  DispRow2 = DisplayLower;
	  WriteUpper("THE APC PINBOT");
    }  

And now I go to my Pinbot and test it.  

After complaining about missing files for highscores and game settings, my Pinbot just displays „THE APC PINBOT“ and that was it - no lamps, no testmode and nothing else. Time to add some functionality.
## 2 The Test Mode
Most things in the APC software work with pointers. You can see a first example in the PB_AttractMode above:

	DispRow1 = DisplayUpper;
  	DispRow2 = DisplayLower;

The DispRow pointers tell the display driver that the segments to display are located in the DisplayUpper and DisplayLower byte arrays. As an alphanumeric character consists of 14 segments (or LEDs) plus a dot and a comma, we need 2 bytes for each character. Hence you could directly write into the DisplayUpper array, but you would need to know which segments have to be illuminated for a certain character. To ease this, the WriteUpper routine can be fed with an ASCII string and fills DisplayUpper with the corresponding values based on the character patterns references by the DispPattern1 pointer.  
I know it sounds confusing, so for the moment it‘s enough to know that after you set the DispRow pointers as shown above you can use the WriteUpper and WriteLower routines to write some text to the displays. For more information please refer to the APC Software Reference.
### 2.1 Adding a switch handler
At the moment my Pinbot is stuck in the Attract Mode. To enter the Test Mode from here I need to define the advance button switch to enter the testmode when the UP / DOWN switch is pressed (System11 standard).  
Again it starts with a pointer, in this case it‘s Switch_Pressed which points to a routine to be called when a switch is pressed. Note that this is done only once even when the switch is held down. You can query the state of all switches at any time, as they are all represented by the Switch array, but the routine is called only once. The same is done with the Switch_Released routine when the switch is released.  
That means I have to create a routine to handle the switches in Attract Mode (PB_AttractModeSW) and change the pointer to the switch handler accordingly. I don‘t want any reaction to released switches, so I choose a system dummy process as a target for the released pointer and add the following lines to to PB_AttractMode().

    Switch_Pressed = PB_AttractModeSW;
    Switch_Released = DummyProcess;

The switch handler PB_AttractModeSW is now called when a switch is pressed with the number of the switch as an argument. My first implementation looks like this

    void PB_AttractModeSW(byte Select) {
	switch(Select) {
	case 3:							// credit button
	  // enter game
	  break;
	case 72:
	  Switch_Pressed = DummyProcess;
	  LampPattern = NoLamps;                          	// Turn off all lamps
	  ReleaseAllSolenoids();
	  if (digitalRead(UpDown)) {
	    WriteUpper("  TEST  MODE  ");
	    WriteLower("              ");
	    AppByte = 0;
	    ActivateTimer(1000, 0, PB_Testmode);}
	  else {
	    Settings_Enter();}
	  break;
	}}

The credit button (Switch 3) is not needed at the moment, I just put it there to show how the game ist started later. You may wonder what is meant with switch 72, as the switch matrix just contains 64. This is due to the APC is handling the special solenoid triggers as well as the Memory Protect and the Advance switch as numbers 65 to 72. A table of these special switches can be found in the APC software reference.  
However, the Up/Down switch is handled differently. It doesn‘t generate a switch event that leads to the switch handler being called, instead you have to query it‘s state with a digitalRead command. In the attract mode the state of Up/Down is used to determine whether the settings or the test mode is being entered. To enter the test mode Up/Down has to be pressed down. This means that the switch is conducting and the Arduino pin is pulled down, which leads to a TRUE state of digitalRead(UpDown).  
When test mode is being entered, all lamps are turned off by setting the LampPattern pointer to NoLamps. Furthermore the mode is indicated in the upper display row and the test mode handler is called. This is not done immediately, because the „TEST MODE“ text would be overwritten without even appearing. Instead a timer is activated which calls PB_Testmode after 1000ms with 0 as an argument. To prevent any intermediate switch events from interfering, the switches are being disabled by setting the Switch_Pressed pointer to the DummyProcess.  
### 2.2 Test mode basics
Of course there are various ways to program a testmode. I‘ve chosen a structure which is mainly a switch handler with an additional functionality for the initial call. I realized that with two nested switch statements, the outer one distinguishes the different tests while the inner one processes the switches. The basic structure becomes clear in the following first part of the testmode which mainly consists of the display test.

    void PB_Testmode(byte Select) {
      Switch_Pressed = PB_Testmode;
      switch(AppByte) {                                          // which testmode?
      case 0:                                                    // display test
        switch(Select) {                                         // switch events
        case 0:                                                  // init (not triggered by switch)
          *(DisplayLower) = 0;                                   // clear credit display
          *(DisplayLower+16) = 0;
          *(DisplayUpper) = 0;
          *(DisplayUpper+16) = 0;
          WriteUpper("DISPLAY TEST  ");
          WriteLower("              ");
          AppByte2 = 0;
          break;
        case 3:                                                  // credit button
          WriteUpper("0000000000000000");
          WriteLower("0000000000000000");
          AppByte2 = ActivateTimer(1000, 32, PB_DisplayCycle);
          break;
        case 72:                                                 // advance button
          if (AppByte2) {
            KillTimer(AppByte2);
            AppByte2 = 0;}
          else {
            AppByte++;}
          PB_Testmode(0);}
          break;
        case 1:                                                  // switch edges test
          switch(Select) {                                       // switch events

As I‘ve disabled the switches when calling the testmode in the Attract Mode, I have to enable them now for being able to process any buttons during the testmode. By pointing Switch_Pressed to the PB_Testmode I ensure that this routine is called every time a switch is pressed. Basically my PB_Testmode is a switch handler and the byte it gets as an argument when being called contains the number of the switch which has caused the call (byte Select). To process this switch correctly I first have to determine which test is currently running - the outer switch statement uses the AppByte variable to distinguish the tests. Before calling the testmode from the attract mode I‘ve set AppByte to zero which ensures that my testmode starts with the display test. Inside of this outer switch statement there is a second one which processes the switch which caused the call. However there is one exception to a normal switch handler, the switch(Select) features a case 0 even though there is no switch 0. I use this case to show the test name currently being processed. That means when PB_Testmode is first called I set AppByte as well as the calling argument to 0. The first indicates the display test and the second one just clears the credit display and shows „DISPLAY TEST“ in the upper display. After that only the switches 3 (ctredit button) and 72 (advance button) can cause any action.  
The credit button starts the actual test and therefore fills the display with the first character to be shown (all 0s) and then calls a timer to proceed. I‘m going to explain PB_Display_Cycle later, for the moment it is only important that the number of the timer handling the display test is stored in AppByte2.  
The advance button (switch 72) has two functions - when the display is currently cycled, it stops the cycling and shows the „DISPLAY TEST“ message again. When it is pressed again afterwards the tesmode proceeds to the next test. Since AppByte2 contains the number of the timer doing the cycling, it is suited to distinguish between both cases. If AppByte2 is not zero, the display is currently being cycled and the advance button is supposed to stop that. Therefore the timer doing the cycling is being stopped (killed) and AppByte2 is set to 0 to indicate that we‘re not in the cycling phase any more. After that PB_Testmode is being called again which then displays „DISPLAY TEST“.  
If the advance button is pressed again, AppByte2 is zero and the testmode will proceed to the next test. That means it increases AppByte2 by one and calls itself again which will then lead into the switch test.
### 2.3 Display Test 
After I have explained the basic structure of the testmode PB_Testmode, which stays more or less the same for every test, it is time to address the various test routines.  
Let‘s start with the display test. The purpose of this test is to display all numbers and characters one after another showing each one for half a second.  
Hence, the display is filled with 0s (the first character to be shown) when the display test is selected in the main testmode program. After that a timer is activated which calls the PB_DisplayCycle routine after one second. 

    void PB_DisplayCycle(byte CharNo) {                  // Display cycle test
      if (!digitalRead(UpDown)) {                        // cycle only if Up/Down switch is not pressed
        if (CharNo == 116) {                             // if the last character is reached
          CharNo = 32;}                                  // start from the beginning
        else {
          if (CharNo == 50) {                            // reached the gap between numbers and characters?
      	    CharNo = 66;}
      else {
        CharNo = CharNo+2;}}                             // otherwise show next character
    for (i=0; i<16; i++) {                               // use for all alpha digits
      if ((i==0) || (i==8)) {
        DisplayUpper[2*i] = LeftCredit[CharNo];
        DisplayUpper[2*i+1] = LeftCredit[CharNo+1];
        DisplayLower[2*i] = RightCredit[CharNo];
        DisplayLower[2*i+1] = RightCredit[CharNo+1];}
      else {
        DisplayUpper[2*i] = DispPattern1[CharNo];
        DisplayUpper[2*i+1] = DispPattern1[CharNo+1];
        DisplayLower[2*i] = DispPattern2[CharNo];
        DisplayLower[2*i+1] = DispPattern2[CharNo+1];}}}
    AppByte2 = ActivateTimer(500, CharNo, PB_DisplayCycle);}   // restart timer

The routine is called with the position of the current character in the display pattern array. Please refer to the APC software reference for details, but so much for the moment: the character position equals the ASCII number minus 32 with the result multiplied by two. The first character I want to show is zero (ASCII code 48), therefore my first call of PB_DisplayCycle has been done with (48 – 32) * 2 = 32 as the argument which becomes CharNo inside of the routine.  
The routine first queries the state of the Up/Down button. If it is pressed CharNo is left unchanged, otherwise it is increased by two with two exceptions. If CharNo is 116 the cycling has reached the character ‚Z‘ and resets to 32 (‚0‘) and if CharNo equals 50 (‚9‘) we have reached the gap between numbers and alphabetic characters in the ASCII table where punctuation marks and similar stuff is present which I don‘t want to show. Hence I move from 50 (‚9‘) to 66 (‚A‘).  
The last thing to do is write the display pattern into the display memory. Note that the display rows 0 and 8 belong to the credit display if your machine has one (and Pinbot has). As their segments are differently addressed than other numerical displays, they need different pattern LeftCredit and RightCredit.  
After that a timer with 500ms run time is called to start over again with the next character.  

Since this routine calls itself again and again by a timer, it can be regarded as an own process which runs independently from the rest. To be able to stop this process, the number of the timer doing the cycling is stored in the AppByte2 variable. That means the switch handler just has to kill the corresponding timer to cancel this process.

### 2.4 Switch Test
The switch test doesn‘t need a subroutine to work but just consists of the switch handler.


    case 1:                                            // switch edges test
      switch(Select) {                                 // switch events
	case 0:                                            // init (not triggered by switch)
	  AppByte2 = 0;
	  WriteUpper(" SWITCHEDGES  ");
	  WriteLower("              ");
	  break;
	case 72:                                           // advance button
	  if (AppByte2) {
	    AppByte2 = 0;}
	  else {
	    AppByte++;}
	  PB_Testmode(0);
	  break;
	case 3:	                                           // credit button
	  if (!AppByte2) {
	    WriteUpper(" LATESTEDGES  ");
	    AppByte2 = 1;
	    break;}
	default:                                           // all other switches
	  ConvertToBCD(Select);                            // convert the switch number to BCD
	  for (i=1; i<24; i++) {                           // move all characters in the lower display row 4 chars to the left
	  DisplayLower[i] = DisplayLower[i+8];}
	  *(DisplayLower+28) = DispPattern2[32 + 2 * ByteBuffer2]; // and insert the two result digits to the right of the row
	  *(DisplayLower+29) = DispPattern2[33 + 2 * ByteBuffer2];
	  *(DisplayLower+30) = DispPattern2[32 + 2 * ByteBuffer];
	  *(DisplayLower+31) = DispPattern2[33 + 2 * ByteBuffer];}
	break;

There are three special cases. As in the display test, case 0 just shows the name of the current test and waits for the credit button (case 3) to enter the test or the advance button (case 72) to proceed to the next test.  
Once the switch edges test has been entered, only the advance button can go back to the menu, all other switches are just displayed as part of the test. For this, the subroutine ConvertToBCD is called with the number of the pressed switch as an argument. The result is stored in two global variables: ByteBuffer contains the unit position and ByteBuffer2 the decades. Afterwards the content of the lower display is shifted to the left by four positions and the display patterns for the corresponding numbers are inserted.  
AppByte2 is used as an indicator whether the test is active (AppByte2 = 1) or the ‚SWITCH EDGES‘ message is shown (AppByte2 = 0). Based on this the credit button is either used to enter the test or is treated as a normal switch with it‘s number being displayed on activation.  

### 2.5 Solenoid Test
The solenoid test is very similar to the display test, it also has a dedicated subroutine which is called from the test, fires a coil and uses a timer to proceed to the next solenoid after some waiting time has passed.

    void PB_FireSolenoids(byte Solenoid) {                	// cycle all solenoids
	if (AppBool) {					        // if C bank solenoid
	  ActivateSolenoid(700, 14);		                // activate the relay
	  ActivateTimer(100, Solenoid, PB_ActivateC_Bank);	// and delay the solenoid
	  *(DisplayLower+30) = DispPattern2[('C'-32)*2];	// show the C
	  *(DisplayLower+31) = DispPattern2[('C'-32)*2+1];
	  if (!digitalRead(UpDown)) {
	    AppBool = false;
	    Solenoid++;}}
	else {						        // if A bank solenoid
	  ConvertToBCD(Solenoid);                               // convert the actual solenoid number
	  *(DisplayLower+26) = DispPattern2[32 + 2 * ByteBuffer2]; // and show it
	  *(DisplayLower+27) = DispPattern2[33 + 2 * ByteBuffer2];
	  *(DisplayLower+28) = DispPattern2[32 + 2 * ByteBuffer];
	  *(DisplayLower+29) = DispPattern2[33 + 2 * ByteBuffer];
	  ActivateSolenoid(0, Solenoid);                        // activate the solenoid
	  if (Solenoid < 9) {
	    *(DisplayLower+30) = DispPattern2[('A'-32)*2];	// show the A
	    *(DisplayLower+31) = DispPattern2[('A'-32)*2+1];
	    if (!digitalRead(UpDown)) {
	      AppBool = true;}}
	  else {
	    *(DisplayLower+30) = DispPattern2[(' '-32)*2];	// delete the C
	    *(DisplayLower+31) = DispPattern2[(' '-32)*2+1];
	    if (!digitalRead(UpDown)) {
	      Solenoid++;                                       // increase the solenoid counter
	      if (Solenoid == 22) {                             // maximum reached?
	        Solenoid = 1;}}}}                               // then start again
	AppByte2 = ActivateTimer(1000, Solenoid, PB_FireSolenoids);}   // come back in one second

The command to use a coil is ActivateSolenoid(Duration, SolenoidNumber). If Duration is set to zero, the default time for the chosen solenoid is used as specified in the PB_SolTimes array.  
However, there is one thing that makes it a bit more complicated with System11 machines. They feature an A and a C bank for the lowest 8 solenoid numbers. Technically this is done with a relay (A/C relay) which determines whether the A or C part of a solenoid driver is active. The PB_FireSolenoids subroutine uses the AppBool variable to switch between both cases. If AppBool is true, the A/C relay is activated for 700ms (solenoid number 14) and then a timer is used to activate the solenoid driver after 100ms which is enough time for the A/C relay to settle. Then PB_ActivateC_Bank is used to activate the C bank solenoids (or flashers) since is uses the default times stored in the PB_C_BankTimes array.  
In the display solenoid number and bank are shown for the lowest 8 solenoid numbers, above number 8 the bank character is not shown.

### 2.6 Single Lamp Test 
The single lamp test also resembles the display and solenoid tests. Note that in this case there is no special command to turn a lamp on and off, instead *LampPattern points to an array of 65 bool variables (normally Lamp[65]) and each of these bools represents one lamp. Hence you can use Lamp[4] = true to turn lamp 4 on and vice versa. In a test function which turn on every lamp for one second one after another while showing the lamp number in the display, this looks as follows:

    void PB_ShowLamp(byte CurrentLamp) {                  // cycle all solenoids
      if (!digitalRead(UpDown)) {
        ConvertToBCD(CurrentLamp);                        // convert the actual solenoid number
        *(DisplayLower+28) = DispPattern2[32 + 2 * ByteBuffer2]; // and show it
        *(DisplayLower+29) = DispPattern2[33 + 2 * ByteBuffer2];
        *(DisplayLower+30) = DispPattern2[32 + 2 * ByteBuffer];
        *(DisplayLower+31) = DispPattern2[33 + 2 * ByteBuffer];
        Lamp[CurrentLamp] = true;                         // turn on lamp
        if (CurrentLamp > 1) {                            // and turn off the previous one
          Lamp[CurrentLamp-1] = false;}
        else {
          Lamp[LampMax] = false;}
        CurrentLamp++;                                    // increase the lamp counter
        if (CurrentLamp == LampMax+1) {                   // maximum reached?
          CurrentLamp = 1;}}                              // then start again
      AppByte2 = ActivateTimer(1000, CurrentLamp, PB_ShowLamp);} // come back in one second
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
