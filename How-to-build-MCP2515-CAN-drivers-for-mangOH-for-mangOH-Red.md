1. Download Legato Distribution Source Package from Sierra Wireless website: 
    1. [Yocto Source](https://source.sierrawireless.com/resources/legato/downloads/) (Around 3 GB)
    1. Choose the latest tool-chain package
    1. The file name is in the form `Legato-Dist-Source-mdm9x15-SWI9X15Y_nn.nn.nn.nn.tar.bz2`
1. Extract the downloaded Distribution source package:
    1. Run command: `tar -xvjf Legato-Dist-Source-mdm9x15-SWI9X15Y_nn.nn.nn.nn.tar.bz2` replacing `nn` with the actual numeric values from the downloaded file.
1. Disable Legato configuration to build Yocto
    1. Run command: `cd yocto`
    1. Run command: `export LEGATO_BUILD=0`
1. Build Yocto images from source
    1. Run command: `make image_bin`
1. Set environment under yocto directory, this will get command `bitbake` run:
    1. Run Command: `. ./poky/oe-init-build-env`
1. Build Linux kernel with CAN driver modules support
    1. Go to directory: `yocto/build_bin` (`cd …/build_bin`)
    1. Configure kernel with default: 
        1. Run command: `bitbake linux-yocto -c kernel_configme -f`
    1. Configure kernel to add CAN driver module in Linux configuration
        1. Run command:  `bitbake linux-yocto -c menuconfig`
        1. Enter `Networking Support`
        1. Enter `<M> CAN subsystem support`
            * `--- CAN Bus subsystem support`
            * `<M>   Raw CAN Protocol (raw access with CAN-ID filtering)`
            * `<M>   Broadcast Manager CAN Protocol (with content filtering)`
            * `<M>   CAN Gateway/Router (with netlink configuration)`

         1. Enter `CAN Device Drivers`
            * `<M> Virtual Local CAN Interface (vcan)`
            * `<M> Platform CAN drivers with Netlink support`
            * `[*] CAN bit timing calculation`
            * `<M> Microchip MCP251X SPI CAN controllers`
          
    1. Exit and save CAN Linux config
    1. Apply patch file canbus_for_board-9615.patch to linux kernel source:
        * Get patch file from: https://raw.githubusercontent.com/mangOH/Demos/master/KillSwitch/kernel/canbus_for_board-9615_red.patch 
        * Goto your Yocto kernel directory on your linux machine: `cd yocto/build_bin/tmp/work/swi_mdm9x15-poky-linux-gnueabi/linux-yocto/3.14.29(change as per kernel version)/linux/`
        * `patch -p1 < /path/to/canbus_for_board-9615_red.patch`
    1. Rebuild kernel image: `bitbake -f linux-yocto`
1. Rebuild rootfs filesystem and images
    1. `bitbake -c cleansstate mdm9x15-image-minimal`
    1. `bitbake mdm9x15-image-minimal`
1. Check new build CWE images: yocto_wp85.cwe
    1. Go to images directory:  `cd build_bin/tmp/deploy/images/swi-mdm9x15`
1. Reflash new image with CAN driver module support to the target board
    1. FDT command: `fdt yocto_wp85.cwe`
1. To use on mangOH IoT slot, run `ssh root@192.168.2.2` and do the following commands (make sure you have have installed mangOH system from github.com/mangoh prior to this):
```sh
# Take IoT card out of reset
echo 2 > /sys/class/gpio/export
echo out  > /sys/class/gpio/gpio2/direction
echo 1  > /sys/class/gpio/gpio2/value

# Enable level shifter on the CAN IoT card
echo 13 > /sys/class/gpio/export
echo out  > /sys/class/gpio/gpio13/direction
echo 1  > /sys/class/gpio/gpio13/value

modprobe can
modprobe can-dev
modprobe can-raw
modprobe mcp251x
ip link set can0 type can bitrate 125000 triple-sampling on
ifconfig can0 up
```
Follow the steps listed for industrial automation on 'https://github.com/mangOH/Demos' if you want to replicate the demo for Innovation Summit 2016. This demo uses Open CAN on top of Socket CAN.