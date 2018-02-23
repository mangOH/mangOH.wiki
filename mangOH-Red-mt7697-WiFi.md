# mangOH Red mt7697 WiFi using WPx5xx or WP76xx

## Build the MT7697 WiFi Firmware (this is on a Linux Host)
1. Browse to the table that shows the the MediaTek LinkIt SDK version 4.3.0 from the [download page](https://docs.labs.mediatek.com/resource/mt7687-mt7697/en/downloads) 
1. Download the "SDK for GCC/IAR" under "SDK for Public Users"
1. Extract the SDK: `7zr x -LinkIt_SDK_V4.3.0_public LinkIt_SDK_V4.3.0_public.7z`.  You may need to `sudo apt-get install p7zip-full` if you don't have `7z`.
1. `cd LinkIt_SDK_V4.3.0_public`
1. Clone the mangOH specific code for the mt7697: `git clone https://github.com/mangOH/MT7697_WiFi_BT_fw project/linkit7697_hdk/apps/MT7697_WiFi_BT_fw`
1. Apply an SDK patch for WiFi support: `patch -p1 < project/linkit7697_hdk/apps/MT7697_WiFi_BT_fw/mt7697wifi_for_SDK_4.3.0.patch`
1. Apply an SDK patch for the flash part present on newer mangOH Red boards: `patch -p1 < project/linkit7697_hdk/apps/MT7697_WiFi_BT_fw/mangOH_Red_NOR_flash_replacement_for_SDK_4.3.0.patch`
1. `./build.sh linkit7697_hdk MT7697_WiFi_BT_fw bl`

## Program the MT7697 on the mangOH Red (We are using a Windows machine for this)
1. Download "MT76x7 FlashTool (Public version)" from the [MediaTek MT7697 downloads page](https://docs.labs.mediatek.com/resource/mt7687-mt7697/en/downloads).  This document describes the use of the Windows version of the tool.
1. Create a new folder and extract the flash tool zip file into it.
1. Run `mt76x7-flash-tool.exe` from the newly created folder and observe that the program launches
1. Put the power jumper in the position closer to the battery connector so that power is applied when the CF3 USB port is connected
1. Set dip switches 1, 2, 3, 5, 6, 8 on SW401 to the up position and the remaining dip switches down
1. Connect the console USB port of the mangOH Red to the Windows PC
1. Launch a terminal emulator program like Tera Term or Putty and connect to the newly created COM port with baud rate 115200, 8 bits data and no parity and 1 bit stop.
1. Connect the CF3 USB port to the PC to apply power to the mangOH Red and observe that CCCCCCC... is visible in the terminal emulator.
1. Close the terminal emulator program or ensure that the port is disconnected (File > Disconnect in Tera Term).
1. Switch back to the mt7697 flash tool application and select the "Format Whole Flash" and "Download Scatter File" checkboxes.
1. Click the "Refresh" button by the COM port and select the same COM port that the output was observed under in the terminal emulator and select 921600 baud rate
1. Transfer the .bin and flash_download.ini files from `LinkIt_SDK_V4.3.0_public/out/linkit7697_hdk/MT7697_WiFi_BT_fw/` on the Linux computer to the Windows computer
1. In the MT76X7 flash tool, click the file browse button next to "Download Scatter File" and browse to and select the `flash_download.ini` file that was downloaded in the previous step.
1. Click the "Start" button and wait approximately 2 minutes for programming to complete.

## Flash the WP76xx Firmware
1. Set the mangOH Red dip switches 1, 3, 5, 8 in the up position and the remaining dip switches down
1. Power cycle the mangOH Red
1. Download the latest WP76 release from https://source.sierrawireless.com/resources/airprime/software/wp76xx/wp76xx-firmware-latest-release/ (Generic — GCF)
1. Observe output like the screenshot below
1. Run the .exe to install the firmware update

## Install WP76xx Toolchain
1. Download the 64-bit toolchain from [https://source.sierrawireless.com/resources/airprime/software/wp76xx/wp76xx-firmware-latest-release-components/](this page).  The version should correspond to the WP firmware release that was just installed above.
1. On the Linux computer, run `chmod a+x poky-swi-ext-glibc-x86_64-meta-toolchain-swi-ext-armv7a-neon-toolchain-swi-ext-2.2.2.sh`
1. On the Linux computer, run `sudo bash poky-swi-ext-glibc-x86_64-meta-toolchain-swi-ext-armv7a-neon-toolchain-swi-ext-2.2.2.sh`
1. Choose `/opt/swi/y22-ext_SWI9X07Y_02.13.02.00` as the target directory for the toolchain (modify as necessary to match the firmware version you have downloaded)
1. `cd /opt/swi`
1. `Run sudo ln -s y22-ext_SWI9X07Y_02.13.02.00 y22-ext` to create a y22-ext symlink to the newly installed toolchain
1. `export PATH=$PATH:/opt/swi/y22-ext/sysroots/x86_64-pokysdk-linux/usr/bin/arm-poky-linux-gnueabi`
1. `cd /opt/swi/y22-ext/sysroots/armv7a-neon-poky-linux-gnueabi/usr/src/kernel/`
1. `sudo chown -R $USER .`
1. `ARCH=arm CROSS_COMPILE=arm-poky-linux-gnueabi- make scripts`
1. `sudo chown -R root .`

### Notes
Notes
* The symlink is created in the last step so that the Legato build system will be able to find the toolchain
* The alternate installation location was specified for the toolchain so that it is clear which version of the toolchain is installed

## Install and Build Legato
All the following commands are executed on the Linux computer.
1. `cd ~`
1. `mkdir legato_workspace`
1. `cd legato_workspace`
1. `repo init -u git://github.com/legatoproject/manifest -m legato/releases/18.01.0.xml` (Adjust based on whatever the latest stable version of Legato is at the time)
1. `repo sync`
1. `cd ~`
1. `git clone https://github.com/mangOH/Legato_patches/`
1. `cd Legato_patches`
1. Run `./apply_legato_patches.sh ~/legato_workspace/legato 18.01.0` to apply the Legato patches provided by the mangOH team to the Legato workspace fetched previously.  Make sure to adjust the previous command if the Legato version you received differs from 18.01.0.  Also make sure that there is a correspondingly named folder inside the Legato_patches folder.
1. `cd ~/legato_workspace/legato`
1. Run `make wp76xx` to build Legato and the associated tools

## Fetch, Build and Install the mangOH Code
1. `cd ~/legato_workspsace/legato`
1. Run `source bin/configlegatoenv` to modify the environment of your shell to put the Legato tools in your `$PATH` variable
1. `cd ~`
1. `git clone --recursive git://github.com/mangOH/mangOH`
1. `cd mangOH`
1. Run `make red_wp76xx` to build the system for wp76xx on mangOH Red
1. Connect the CF3 USB connector of the mangOH Red to the Linux computer
1. Run `update mangOH_Red_9x07.wp76xx.update 192.168.2.2` to apply the update file to the WP module

## Manually Deploy WiFi Scripts
1. `cd ~/mangOH/linux_kernel_modules/mt7697wifi/scripts`
1. `scp mtwifi root@192.168.2.2:/etc/init.d/mtwifi`
1. `scp interfaces root@192.168.2.2:/etc/network/interfaces`

## Setup the UART
1. Run `microcom /dev/ttyAT`
1. Run the AT command `at!mapuart=17,1` to configure UART1 for use with mt7697 WiFi
1. Press ctrl-x to exit
1. Power cycle the mangOH Red

## Make the WiFi init script executable
1. chmod +x /etc/init.d/mtwifi

## Configure WiFi SSID on the units
1. config set dataConnectionService:/wifi/SSID <SSID of your WiFi> string
1. config set dataConnectionService:/wifi/passphrase <password>  string
1. config set dataConnectionService:/wifi/interface wlan1 string
1. config set dataConnectionService:/wifi/wpaSupplicantDriver wext string
1. config set dataConnectionService:/wifi/secProtocol 3 int