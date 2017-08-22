Programming the mt7697 in the mangOH Red
========================================

The mangOH Red integrates a MediaTek mt7697 chip which is based around an ARM
Cortex M4. MediaTek provides an SDK for this chip which includes a
[FreeRTOS](https://freertos.org) operating system. The SDK supports building
software for the mt7697 under Linux. If you are a Windows or Mac user, you can
run the SDK under a virtual machine. This page doesn't describe the basics of
Linux or virtual machines.


Get the SDK for the mt7697
--------------------------
1. Browse to the Downloads page from the
   [MediaTek MT7687/MT7697 Resources Page](https://docs.labs.mediatek.com/resource/mt7687-mt7697/en).
1. Download the "SDK for GCC/IAR" under "SDK for Public Users"
1. Extract the downloaded file. The file is in 7zip format, so you may need to
   install the appropriate package (such as p7zip-full under Debian or Ubuntu).
   
Build the mangOH Red WiFi/Bluetooth firmware for the mt7697
-----------------------------------------------------------
1. `cd` to the SDK directory
1. `cd project/linkit7697_hdk/apps`
1. Run `git clone https://github.com/mangOH/MT7697_WiFi_BT_fw.git`
1. `cd` back to the root of the SDK directory
1. Run `./build.sh linkit7697_hdk MT7697_WiFi_BT_fw bl`
   
The firmware should now be built.  The output is stored under `out/linkit7697_hdk/MT7697_WiFi_BT_fw`

Flash the firmware for the mt7697 on the mangOH Red
---------------------------------------------------
1. The firmware for the mt7697 is flashed using the "MT76x7 FlashTool (Public
   version)" which is available on the Downloads page of the MediaTek mt76x7
   Resources website.
1. Run the mt76x7 flash tool and ensure that the "Format Whole Flash" and
   "Download Scatter File" check boxes are checked.
1. Set dip switches 1, 2, 3, 6, 8 in the on position and turn the others off.
1. Place the power jumper on the mangOH Red in the position farther away from
   the battery connector so that the mangOH Red draws power from the CONSOLE USB
   connector.
1. Connect the CONSOLE USB port to the computer running the mt76x7 flash tool.
1. Press the "Refresh" button in the mt76x7 flash tool and then select the
   serial port corresponding to the CONSOLE USB connection.
1. The Baud rate dropdown should be set to 921600.
1. Optional: To confirm that the mt7697 has been properly set into programming
   mode, connect a terminal emulator like TeraTerm, Putty, minicom, etc to the
   serial port at baud rate 115200 and observe that a sequence of "C" characters
   is being output by the device.
1. Press the Start button on the mt76x7 flash tool and wait for the success
   message. Programming takes around 45 seconds.

Observe log messages from the mt7697
------------------------------------
1. Set the mangOH Red dip switches 1, 3, 6, 8 in the on position and the rest
   off. Note that 2 is off now which is different from the flashing procedure.
1. Connect a terminal program (putty, teraterm, minicom, etc) to the serial port
   at 115200 baud rate.
1. Press the reset button on the mangOH Red.
1. Observe that there are messages printed to the console from the mt7697.

At this point, the mt7697 has been programmed with the reference firmware
provided for using the WiFi and Bluetooth on the mangOH Red. The WiFi and
Bluetooth functionality is currently under heavy development, so it may not be
usable from Linux yet.
