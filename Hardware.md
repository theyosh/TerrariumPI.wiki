Here is a list of hard sensors that are supported

## Moisture YTXX in Dgital modus
Use GPIO nummer for reading out the value. Ether 0 for dry and 1 for wet.
In order to spare the device, you can use a second GPIO port for power. In that case use the following value as address: [GPIO_ReadoutPin],[GPIO_Powerpin]. In this way, the second pin number is used for powering up and down the sensor