By default the I2C bus is disabled on Raspberry Pis.

To set it up you can use raspi-config to do so:

1. Run sudo raspi-config.
1. Use the down arrow to select 5 Interfacing Options
1. Arrow down to P5 I2C.
1. Select yes when it asks you to enable I2C
1. Also select yes if it asks about automatically loading the kernel module.
1. Use the right arrow to select the <Finish> button.
1. Select yes when it asks to reboot.

The I2C tools can be very userful, so:

`sudo apt-get install -y i2c-tools`

