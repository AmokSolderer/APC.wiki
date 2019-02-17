The assembly of this board should be done in steps, as this makes it much easier to find faulty soldering points. I have prepared pictures of the location of the components of each step on the top and bottom side of the board as well as in the schematics main page. When a sub-block is marked for assembly in the main page please refer to the [APC schematics](https://github.com/AmokSolderer/APC/blob/master/DOC/Hardware/APC_schematics.pdf) to see the schematic of this sub-block.

For the assembly it makes quite a difference whether you have a professionally manufactures board with conducting vias or a self etched board. The latter requires to solder vias and component pins on every side they are connected. This is not only cumbersome (for example when connectors pins have connections on the top layer) but also prone to mistakes when you miss a top level connection because it is hidden by an IC.

In some cases a self etched board even requires the assembly of certain components even though they are not required for the current step yet, but they are needed as vias. I have pointed out these situation in my description of the corresponding assembly steps.

# Preparation

If you have a self etched board you have to drill a lot of holes first. I have generated a [drilling map](https://github.com/AmokSolderer/APC/blob/master/DOC/Hardware/Layout/APC-PTH-drl_map.pdf) to help you choose the right drill for every hole (of course the 0.81mm holes can be drilled with 0.8mm). After that you should prepare all vias first. There are 18 of them which can easily be found as they're the only 0.6mm drilling points in the drilling map. However one of them can be skipped as it just connects a ground plate on the bottom side with no connection to any pins.

Those who have a professionally manufactured board can skip the preparation and proceed to step 1.

# Step 1

Step 1 covers the assembly of the socket for the Arduino Due, as well as the SD card connector, the audio block and the power connector:

[Top level schematic of step 1](https://github.com/AmokSolderer/APC/blob/master/DOC/Hardware/Assembly/APC_schem_step1.pdf)

[Bottom layer components of step 1](https://github.com/AmokSolderer/APC/blob/master/DOC/Hardware/Assembly/APC-bot_step1.pdf)

[Top layer components of step 1](https://github.com/AmokSolderer/APC/blob/master/DOC/Hardware/Assembly/APC-top_step1.pdf)

The only reason I included the audio block into step 1 is that it includes a lot of small SMD components on the top layer which are easier to solder as long as the power connector is not assembled yet.

There is a special test software to check the progress during the assembly process.

