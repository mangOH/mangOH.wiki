1. Using the [mangOH Red Getting Started Guide](https://mangoh.io/mangoh-red-resources-getting-started) setup a mangOH Red board for development. Then one needs to remove the C style comments for the CAN bus driver in the top-level system definition file [mangOH.sdef](https://github.com/mangOH/mangOH/blob/master/mangOH.sdef), recompile the system, and then push your code to the board via update.

1. Purchase the
   [Talon CAN IoT card](https://mangoh.io/uploaded-documents/Buy/IoT%20Cards/CAN%20IoT%20Card/Talon-mangOH-CAN-Bus-Module-Brief-2018.pdf)
   from [Digi-Key](https://www.digikey.com/products/en?keywords=1788-1009) and install it in the IoT slot.

1. To start the CAN driver the first time, secure copy the following file [start_can.sh](https://github.com/mangOH/mangOH/blob/master/linux_kernel_modules/can_common/start_can.sh) to your mangOH board `scp start_can.sh root@192.168.2.2:/home/root`

1. For future runs one need only ssh into the board and run `./start_can.sh` to start the CAN driver.

Follow the steps listed for industrial automation on 'https://github.com/mangOH/Demos' if you want to replicate the demo for Innovation Summit 2016. This demo uses Open CAN on top of Socket CAN.