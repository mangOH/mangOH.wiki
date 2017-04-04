1. Download Legato Distribution Source Package from sierra wireless website: 
    1. [Yocto Source](http://source.sierrawireless.com/resources/legato/legatolinuxdist/) (Around 3 GB)
    1. The file name is `Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2`
1. Extract the downloaded Distribution source package:
    1. Run command: `tar -xvjf Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2`
1. Disable Legato configuration to build Yocto
    1. Run command: `cd yocto`
    1. Run command: `export LEGATO_BUILD=0`
1. Build Yocto images from source
    1. Run command: `make image_bin`
    1. If you get the error `not found 'serf.h'`, then follow the steps below, otherwise skip to the next step.
        1. Go to directory: `cd meta-swi/common/recipes-devtools/`
        1. create directory: `mkdir subversion`
        1. Put attach file: `subversion_1.8.9.bbappend`, under directory `subversion`
        1. The full path would be: `yocto/meta-swi/common/recipes-devtools/subversion/subversion_1.8.9.bbappend`
        1. build Yocto images again: `make image_bin`
1. Set environment under yocto directory, this will get command `bitbake` run:
    1. Run Command: `. ./poky/oe-init-build-env`
1. Build Linux kernel with Bluetooth driver modules support
    1. Go to directory: `yocto/build_bin` (`cd …/build_bin`)
    1. Configure kernel with default: 
        1. Run command: `bitbake linux-yocto -c kernel_configme -f`
    1. Configure kernel to add BT driver module in Linux configuration
        1. Run command:  `bitbake linux-yocto -c menuconfig`
        1. Enter `Networking Support`
        1. Enter `<M> Bluetooth subsystem support`
            * `<M> RFCOMM protocol support`
            * `[*] RFCOMM TTY support`
            * `<M> BNEP protocol support`
            * `[*]  Multicast filter support`
            * `[*] Protocol filter support`
            * `<M> HIDP protocol support`
        1. Enter `Bluetooth device drivers`
            * `<M> HCI UART driver`
            * `[*] UART(H4) protocol support`
            * `[*] BCSP protocol support`
            * `[*] Atheros AR300x serial support`
            * `[*] HCILL protocol support`
            * `[*] Threewire UART(HS) protocol support`
    1. Exit and save Bluetooth Linux config
    1. Rebuild kernel image: `bitbake -f  linux-yocto`
1. Rebuild rootfs filesystem and images
    1. `bitbake -c cleansstate mdm9x15-image-minimal`
    1. `bitbake mdm9x15-image-minimal`
1. Check new build CWE images: yocto_wp85.cwe
    1. Go to images directory:  `cd build_bin/tmp/deploy/images/swi-mdm9x15`
1. Reflash new image with Bluetooth driver module support to the target board
    1. FDT command: `fdt yocto_wp85.cwe`
1. Download `bluetoothUtil` app from https://github.com/mangOH/Demos/tree/master/BluetoothUtil as this will load the driver.

 This should complete the driver installation.
   
