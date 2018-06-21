1. Using the [mangOH README.md](https://github.com/mangOH/mangOH/blob/master/README.md), setup a mangOH Red board for
   development (another useful resource is the
   [mangOH Red Getting Started Guide](https://mangoh.io/mangoh-red-resources-getting-started)) and push your code to
   the board via update.

1. Purchase the
   [Talon CAN IoT card](https://mangoh.io/uploaded-documents/Buy/IoT%20Cards/CAN%20IoT%20Card/Talon-mangOH-CAN-Bus-Module-Brief-2018.pdf)
   from [Digi-Key](https://www.digikey.com/products/en?keywords=1788-1009) and install it in the IoT slot.

1. To start the CAN driver the first time, run `ssh root@192.168.2.2` and save the following commands into a shell
   script start_can.sh:
```sh
cat > start_can.sh
# It seems that taking the IoT card out of reset fails in the core
# mangOH driver - but placing things after user-space has fully started
# and through the SWI gpiolib-sysfs code works - TODO fix and move into
# the core driver so no shell script is needed.
# Thus, we remove the inserted chip driver and bring it back.

drv_file=`find /legato/systems/current/modules/ -name "*mcp251x.ko"`
drv=`basename $drv_file`
# remove the driver
rmmod $drv

# Take IoT card out of reset
echo 2 > /sys/class/gpio/export
echo out  > /sys/class/gpio/gpio2/direction
echo 1  > /sys/class/gpio/gpio2/value

# Enable level shifter on the CAN IoT card
echo 13 > /sys/class/gpio/export
echo out  > /sys/class/gpio/gpio13/direction
echo 1  > /sys/class/gpio/gpio13/value

# Bring driver back & iproute2 add in CAN
insmod $drv_file
ip link set can0 type can bitrate 125000 triple-sampling on
ifconfig can0 up
```

For future runs one need only ssh into the board and run start_can.sh.

Follow the steps listed for industrial automation on 'https://github.com/mangOH/Demos' if you want to replicate the demo for Innovation Summit 2016. This demo uses Open CAN on top of Socket CAN.