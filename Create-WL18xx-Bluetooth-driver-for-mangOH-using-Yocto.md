This Wiki lists the steps for building the WL18xx Bluetooth driver for Yocto linux 

1. Download Legato Distribution Source Package from sierra wireless website: 
-	[Yocto Source] (Around 30-60 mins)
        The file name is Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2

2.	Extract the downloaded Distribution source package:
`-      Run command: ‘_tar xvjf Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2__’`

3.	Disable Legato configuration to build Yocto
-	Run command: ‘_cd yocto_’
-	Run command: ‘_export LEGATO_BUILD=0_’

4.	Build Yocto images from source
-       Run command: ‘ _make image_bin_’
-       Workaround: Ignore step 4.5 if images build successfully in step #4

4.5   Some user may experience compile error while building. You could see build error like this: “not found ‘serf.h’”. If you are this case, below is the workaround to do that:
                - Go to directory: ‘cd meta-swi/common/recipes-devtools/’
                - create directory: ‘mkdir subversion’
                - Put attach file: subversion_1.8.9.bbappend, under directory subversion
                - The full path would be: yocto/meta-swi/common/recipes-devtools//subversion/subversion_1.8.9.bbappend
                - build Yocto images again: ‘make image_bin’

5.	Set environment under yocto directory, this will get command ‘bitbake’ run:
a.	Run Command: '_.  ./poky/oe-init-build-env_'

6.	Build Linux kernel with Bluetooth driver modules support
-	A. Go to directory:_ yocto/build_bin_ (‘cd …/build_bin’)
-	B. Configure kernel with default: 
	Run command: ‘_bitbake linux-yocto -c kernel_configme -f_'
-	C. Configure kernel to add BT driver module in Linux configuration
a.      Run command:  ‘_bitbake linux-yocto –c menuconfig_’
        Enter ‘Networking Support’
        Enter  <M> Bluetooth subsystem support
        <M> RFCOMM protocol support
        [*] RFCOMM TTY support
        <M> BNEP protocol support
        [*]  Multicast filter support
        [*] Protocol filter support
        <M> HIDP protocol support 
	Enter ‘Bluetooth device drivers -’
	<M> HCI UART driver
	[*] UART(H4) protocol support          
	[*] BCSP protocol support
	[*] Atheros AR300x serial support
	[*] HCILL protocol support
	[*] Three-wire UART(HS) protocol support
       Exit and save Bluetooth Linux config

6.a   ReBuild kernel image: ‘bitbake –f  linux-yocto’

7.	Rebuild rootfs filesystem and images
a.	‘_bitbake –c cleansstate mdm9x15-image-minimal_’
b.	‘_bitbake mdm9x15-image-minimal_’

8.	Check new build CWE images: yocto_wp85.cwe
a.	Go to images directory:  cd build_bin/tmp/deploy/images/swi-mdm9x15

9.	Reflash new image with Bluetooth driver module support to the target board
a.	FDT command: ‘fdt yocto_wp85.cwe’

10.     Download bluetoothUtil app from github.com/mangOH as this will load the driver.

This should complete the driver installation.

