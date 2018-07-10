Here is a list of hardware that are supported

# GPIO Pin setup
https://pinout.xyz/

## GPIO Power saving
In order to spare the device, you can use a second GPIO port for power management. In that case use the following value as address: [GPIO_ReadoutPin],[GPIO_Powerpin]. In this way, the second pin number is used for powering up and down the sensor. And therefore there is only for a small amount of time a current going through the moisture and should preserve the sensor better.

# Sensors

## Temperature

### Chirp

### AM2302
### DHT11
### DHT22

### DS1820
Use the standard PI 1wire bus system to connect multiple DS1820 temperature sensors. The sensors will automatically detected and added to the system.  
ex: http://www.reuk.co.uk/wordpress/raspberry-pi/connect-multiple-temperature-sensors-with-raspberry-pi/

### SHT2X

## Humidity

### Chirp

### HIH400

### DHTXY

## Moisture 

### Chirp

### SHT2X

### YTXX
Use GPIO nummer for reading out the value. This will be used to read out the digital pin of the sensor.

## Conductivity

## Distance

### HC-SR04

## pH

### SKU SEN0161

## Light

### Chirp

# Power switches

## GPIO

### Nextevo
Dimmer

### VMA400
Switch

## USB

### EG-PM2

### Denkovi

## Remote

### EG-PM2