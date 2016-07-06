

1. Download Legato Distribution Source Package from sierra wireless website: 
-	[Yocto Source](http://source.sierrawireless.com/resources/legato/legatolinuxdist/) (Around 30mins)
-	Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2
2.	Extract the downloaded Distribution source package:
-  ‘tar xvjf Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2’
3.	Disable Legato configuration to build Yocto
-	Run command: ‘cd yocto’
-	Run command: ‘export LEGATO_BUILD=0’
4.	Build Yocto images from source
- Run command: ‘ make image_bin’
- Workaround: Ignore step 4.5 if images build successfully in step #4
4.5   Some user may experience compile error while building. You could see build error like this: “not found ‘serf.h’”. If you are this case, below is the workaround to do that:
                - Go to directory: ‘cd meta-swi/common/recipes-devtools/’
                - create directory: ‘mkdir subversion’
                - Put attach file: subversion_1.8.9.bbappend, under directory subversion
                - The full path would be: yocto/meta-swi/common/recipes-devtools//subversion/subversion_1.8.9.bbappend
                - build Yocto images again: ‘make image_bin’
5.	Set environment under yocto directory, this will get command ‘bitbake’ run:
a.	.  ./poky/ oe-init-build-env
6.	Build Linux kernel with Bluetooth driver modules support
-	A. Go to directory: yocto/build_bin (‘cd …/build_bin’)
-	B. Configure kernel with default: 
o	Run command: ‘bitbake linux-yocto -c kernel_configme -f
-	C. Configure kernel to add BT driver module in Linux configuration
o	Run command:  ‘bitbake linux-yocto –c menuconfig’
o	Enter ‘Networking Support’
o	Enter  <M> Bluetooth subsystem support
o	<M> RFCOMM protocol support
o	 [*] RFCOMM TTY support
o	 <M> BNEP protocol support
o	[*]  Multicast filter support
o	[*] Protocol filter support
o	<M> HIDP protocol support 
o	Enter ‘Bluetooth device drivers -’
o	<M> HCI UART driver
o	[*] UART(H4) protocol support          
o	[*] BCSP protocol support
o	[*] Atheros AR300x serial support
o	[*] HCILL protocol support
o	[*] Three-wire UART(HS) protocol support
-	F. Exit and save Bluetooth Linux config
-	G.ReBuild kernel image: ‘bitbake –f  linux-yocto’
7.	Rebuild rootfs filesystem and images
a.	‘bitbake –c cleansstate mdm9x15-image-minimal’
b.	‘bitbake mdm9x15-image-minimal’
8.	Check new build CWE images: yocto_wp85.cwe
a.	Go to images directory:  cd build_bin/tmp/deploy/images/swi-mdm9x15
9.	Reflash new image with Bluetooth driver module support to the target board
a.	FDT command: ‘fdt yocto_wp85.cwe’
