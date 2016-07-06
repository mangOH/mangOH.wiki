 This Wiki lists the steps for building the WL18xx Bluetooth driver for Yocto linux 

1. . Download Legato Distribution Source Package from sierra wireless website: 
        [Yocto Source] (Around 30-60 mins)
        The file name is Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2

2.	Extract the downloaded Distribution source package:
        Run command: ‘_tar xvjf Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2__’`

3.	Disable Legato configuration to build Yocto
	a. Run command: ‘_cd yocto_’
        b. Run command: ‘_export LEGATO_BUILD=0_’

4.     Build Yocto images from source
       a.  Run command: ‘ _make image_bin_’
       b.  Workaround: Ignore step 4.5 if images build successfully in step #4

4.5   Some user may experience compile error while building. You could see build error like this: “not found ‘serf.h’”. If you are this case, below is the workaround to do that:
                 a. Go to directory: ‘cd meta-swi/common/recipes-devtools/’
                b. create directory: ‘mkdir subversion’
                c. Put attach file: subversion_1.8.9.bbappend, under directory subversion
                d. The full path would be: yocto/meta-swi/common/recipes-devtools//subversion/subversion_1.8.9.bbappend
                build Yocto images again: ‘make image_bin’
5.  Set environment under yocto directory, this will get command ‘bitbake’ run:
a.	Run Command: '_.  ./poky/oe-init-build-env_'



