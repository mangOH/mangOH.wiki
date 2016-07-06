This Wiki lists the steps for building the WL18xx Bluetooth driver for Yocto linux 

1. Download Legato Distribution Source Package from sierra wireless website: 
        [Yocto Source] (Around 30-60 mins)
        The file name is Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2

2.	Extract the downloaded Distribution source package:
        Run command: ‘_tar xvjf Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2__’`

3.	Disable Legato configuration to build Yocto
	a. Run command: ‘_cd yocto_’
        b. Run command: ‘_export LEGATO_BUILD=0_’
