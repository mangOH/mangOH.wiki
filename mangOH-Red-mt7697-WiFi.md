# mangOH Red mt7697 WiFi using WPx5xx, WP76xx or WP77xx

## Follow the mangOH Red Getting Started Guide
Follow the steps listed in the [mangOH Red Getting Started Guide](https://mangoh.io/mangoh-red-resources-getting-started).  You can use either the Windows or Linux version of the guide.  Once you have completed all of the steps in the guide, continue to the sections below.

## Build the MT7697 WiFi Firmware (this is on a Linux Host)
If you are using the mangOH VM, you can skip this entire section because the MT7697 SDK is already installed in the VM in `/home/mangoh/MediaTek_LinkIt_SDK_V4.3.0_public`.  The version installed in the VM has already been patched and built.

1. Browse to the table that shows the the MediaTek LinkIt SDK version **4.3.0** from the [download page](https://docs.labs.mediatek.com/resource/mt7687-mt7697/en/downloads) 
1. Download the "SDK for GCC/IAR" under "SDK for Public Users"
1. Extract the SDK: `7zr x -LinkIt_SDK_V4.3.0_public LinkIt_SDK_V4.3.0_public.7z`.  You may need to `sudo apt-get install p7zip-full` if you don't have `7z`.
1. `cd LinkIt_SDK_V4.3.0_public`
1. Clone the mangOH specific code for the mt7697: `git clone https://github.com/mangOH/MT7697_WiFi_BT_fw project/linkit7697_hdk/apps/MT7697_WiFi_BT_fw`
1. Apply an SDK patch for WiFi support: `patch -p1 < project/linkit7697_hdk/apps/MT7697_WiFi_BT_fw/mt7697wifi_for_SDK_4.3.0.patch`
1. Apply an SDK patch for the flash part present on newer mangOH Red boards: `patch -p1 < project/linkit7697_hdk/apps/MT7697_WiFi_BT_fw/mangOH_Red_NOR_flash_replacement_for_SDK_4.3.0.patch`
1. `./build.sh linkit7697_hdk MT7697_WiFi_BT_fw bl`

## Program the MT7697 on the mangOH Red
1. Download "MT76x7 FlashTool (Public version)" from the [MediaTek MT7697 downloads page](https://docs.labs.mediatek.com/resource/mt7687-mt7697/en/downloads).  There are both Windows and Linux versions of this tool.  If you are using the mangOH VM, the Linux version of this tool is already installed in `/home/mangOH/mt76x7-flash-tool-64_1.0.5`, so you can skip the installation instructions.
1. Create a new folder and extract the flash tool zip file into it.
1. Modify `config/flash-id-white-list.xml` to add this entry within the `<list></list>` element: `<item jedec_id="0xC2281600" name="MX25R3235F" total_size="0x400000"/>`.  Adding this line is necessary to allow the tool to program the flash on mangOH Red DV6 boards.
1. If you are using the Linux version, you will need to run `source env-setup.sh` from the tool's directory before attempting to run it in the same terminal.
1. Run `mt76x7-flash-tool` from the newly created folder and observe that the program launches
1. Put the power jumper in the position closer to the battery connector so that power is applied when the CF3 USB port is connected
1. Set dip switches 1, 2, 3, 5, 6, 8 on SW401 to the up position and the remaining dip switches down
1. Connect the console USB port of the mangOH Red to the computer running the flash tool.
1. If you are using the mangOH VM, you need to map the USB device providing the UART into the VM.  This is done in VirtualBox by selecting *Devices > USB > FTDI FT230X Basic UART[1000]*
1. Launch a terminal emulator program like Tera Term or Putty (Windows) or minicom (Linux) and connect to the newly created COM port with baud rate 115200, 8 bits data and no parity and 1 bit stop.
1. Connect the CF3 USB port to the PC to apply power to the mangOH Red and observe that CCCCCCC... is visible in the terminal emulator.
1. Close the terminal emulator program or ensure that the port is disconnected (File > Disconnect in Tera Term).
1. Switch back to the mt7697 flash tool application and select the "Format Whole Flash" and "Download Scatter File" checkboxes.
1. Click the "Refresh" button by the COM port and select the same COM port that the output was observed under in the terminal emulator and select 921600 baud rate
1. Transfer the .bin and flash_download.ini files from `LinkIt_SDK_V4.3.0_public/out/linkit7697_hdk/MT7697_WiFi_BT_fw/` on the Linux computer to the Windows computer
1. In the MT76X7 flash tool, click the file browse button next to "Download Scatter File" and browse to and select the `flash_download.ini` file that was downloaded in the previous step.
1. Click the "Start" button and wait approximately 2 minutes for programming to complete.

## Patch Legato
There are a couple of patches to the Legato application framework that need to be applied in order enable support for multiple WiFi interfaces in the Legato wifi service.  If you're using the mangOH VM, these patches are already applied to your Legato working copy.  In the VM, the patches are in `/home/mangoh/Legato_Patches`.

1. `cd ~`
1. `git clone https://github.com/mangOH/Legato_patches/`
1. `cd Legato_patches`
1. Run `./apply_legato_patches.sh ~/legato_workspace/legato YY.MM.N` to apply the Legato patches provided by the mangOH team to the Legato workspace fetched previously.  Adjust the previous command to apply the patches relevant to the version of Legato that you are patching (e.g. 18.07.0).  Also make sure that there is a correspondingly named folder inside the Legato_patches folder.

## Rebuild your mangOH system to incorporate the WiFi patches
1. `cd ~/mangOH`
1. Run `make red_wpxxxx` to build for your module.  Currently supported options are `wp85`, `wp750x`, `wp76xx` and `wp77xx`.
1. Run `pushd ~/legato_framework/legato`
1. Run `source bin/configlegatoenv` to modify the environment of your shell to put the Legato tools in your `$PATH` variable
1. Run `popd`
1. Connect the CF3 USB connector of the mangOH Red to the Linux computer
1. Run `update build/update_files/red/mangOH.wpxxxx.update 192.168.2.2` to apply the update file to the WP module.  Again, this command will need to be modified slightly depending on which module you are building for.

## Manually Deploy WiFi Scripts
1. `cd ~/mangOH/linux_kernel_modules/mt7697wifi/scripts`
1. `scp mtwifi root@192.168.2.2:/etc/init.d/mtwifi`
1. `scp interfaces root@192.168.2.2:/etc/network/interfaces`

## Make the WiFi init script executable
1. chmod +x /etc/init.d/mtwifi

## Setup the UART
Run these commands on the target
1. Run `microcom /dev/ttyAT`
1. Run the AT command `at!mapuart=17,1` to configure UART1 for use with mt7697 WiFi
1. Press ctrl-x to exit
1. Power cycle the mangOH Red

## Configure WiFi SSID on the units
1. config set dataConnectionService:/wifi/SSID "SSID of your WiFi" string
1. config set dataConnectionService:/wifi/passphrase "password"  string
1. config set dataConnectionService:/wifi/interface wlan1 string
1. config set dataConnectionService:/wifi/wpaSupplicantDriver wext string
1. config set dataConnectionService:/wifi/secProtocol 3 int