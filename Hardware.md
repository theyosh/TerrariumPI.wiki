Here is a list of hardware that are supported


# Sensors

## Temperature DS1820 (1-wire)
Use the standard Rpi 1wire bus system to connect multiple DS1820 temperature sensors syst. The sensors will automatically detected and add to the system

## Humidity and Temperature through OWFS


## Moisture YTXX in Dgital modus
Use GPIO nummer for reading out the value. This will be used to read out the digital pin of the sensor.

In order to spare the device, you can use a second GPIO port for power management. In that case use the following value as address: [GPIO_ReadoutPin],[GPIO_Powerpin]. In this way, the second pin number is used for powering up and down the sensor. And therefore there is only for a small amount of time a current going through the moisture and should preserve the sensor better.