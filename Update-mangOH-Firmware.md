# Updating the firmware on a mangOH

There are a few different ways to update the firmware of a mangOH board.

## Platform Independent
This approach has the advantage of working using a Linux or Windows PC to perform the update.  The disadvantage of this method is that it requires the user to login to the device via ssh or console and this is a bit inconvenient and may not even be possible if a bad firmware was installed previously.

1. Plug the mangOH's USB (not console) port into your PC
1. Locate an .spk file that is to be installed
1. `$ scp some_file.spk root@192.168.2.2:/tmp`
1. `$ ssh root@192.168.2.2`
1. `# fwupdate download /tmp/some_file.spk`

## Linux
1. Plug the mangOH's USB (not console) port into your PC running Linux
1. Locate an .spk file that is to be installed
1. `swiflash -m wp77xx path/to/some_file.spk`

If you're using `leaf`, the `swiflash` command may have already been installed.  If not, source.sierrawireless.com has [installation instructions for leaf](https://source.sierrawireless.com/resources/airprime/software/swiflash/)

## Windows
1. Plug the mangOH's USB (not console) port into your PC running Windows
1. Locate an firmware .exe file that is to be installed
1. `$ ssh root@192.168.2.2`
1. `# legato stop`
1. Double click the exe file

It seems that the software in the exe doesn't wait sufficiently long for the device to enter the mode where it is ready for programming.  That is why it is necessary to stop Legato before running the exe.  This allows the device to enter programming mode quickly enough.

## Troubleshooting
* If the platform independent method doesn't work, try the platform specific Linux or Windows method
* If the Linux or Windows above methods are not working, try moving the TP1_BOOT DIP switch into the on position and then press the reset button prior to initiating programming.  Once programming has begun, move the TP1_BOOT DIP switch back to the off position.  On the mangOH Yellow, TP1_BOOT is DIP switch 2 on SW403.  On the mangOH Red, TP1_BOOT is DIP switch 7 on SW401.