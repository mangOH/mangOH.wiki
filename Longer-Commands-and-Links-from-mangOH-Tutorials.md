## **Installing Legato and mangOH:**
```
$ sudo apt-get install build-essential \
                       python python-jinja2 python-pkg-resources cmake \
                       git subversion libsdl-dev \
                       diffstat texinfo gawk chrpath wget cpio \
                       vim zsh bash ninja-build screen sshpass \
                       bc python-git unzip libxml2-utils gcovr \
                       libcurl4-gnutls-dev zlib1g-dev libbz2-dev \
                       bsdiff libssl-dev autoconf automake
```

[https://source.sierrawireless.com/resources/legato/downloads/](https://source.sierrawireless.com/resources/legato/downloads/)

```
$ sudo apt-get install phablet-tools
$ repo init -u git://github.com/legatoproject/manifest -m legato/releases/16.10.2.xml
$ . bin/configlegatoenv
$ git clone --recursive git://github.com/mangOH/mangOH_from_github
$ make --include-dir=$LEGATO_ROOT wp85
$ app install mangOH_Green.wp85.update 192.168.2.2
```

## **Installing or Updating mangOH Firmware:**

`$ swiflash -m WP85XX -i WPx5xx_Release-13.1_GENERIC.spk`


## **Building Apps:**

[http://legato.io/legato-docs/latest/basicAppsCreate.html](http://legato.io/legato-docs/latest/basicAppsCreate.html)
```
$ mkapp -t wp85 helloWorld.adef
$ app install helloWorld.wp85.update 192.168.2.2
```
https://github.com/mangOH/mangOH/tree/master/samples/tutorials/mangOH_Red


## **Building Drivers:**

[https://github.com/mangOH/mangOH/wiki/Bluetooth-WL18xx-driver-for-mangOH](https://github.com/mangOH/mangOH/wiki/Bluetooth-WL18xx-driver-for-mangOH)

```
$ tar -xvjf Legato-Dist-Source-mdm9x15-SWI9X15Y_07.10.04.00.tar.bz2
$ . ./poky/oe-init-build-env
$ bitbake linux-yocto -c kernel_configme -f
$ bitbake linux-yocto -c menuconfig
$ bitbake -f linux-yocto
$ bitbake -c cleansstate mdm9x15-image-minimal
$ bitbake mdm9x15-image-minimal
$ cd build_bin/tmp/deploy/images/swi-mdm9x15
```
[https://github.com/mangOH/Demos/tree/master/BluetoothUtil](https://github.com/mangOH/Demos/tree/master/BluetoothUtil)


## **Connecting to Wireless Network:**
```
$ wifi client start
$ wifi client scan
$ wifi client setsecurityproto <ref> <protocal>
$ wifi client setpassphrase <ref> <password>
$ wifi client connect <ref>
$ /sbin/udhcpc -R -b -i wlan0
$ wifi client disconnect
$ wifi client stop
```