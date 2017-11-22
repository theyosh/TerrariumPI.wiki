With TerrariumPI it is possible to retrieve remote sensor data. This document describes the url format that is needed in order to get the remote data. For now only **JSON** data is supported.

**Warning: This data will be pulled every 30 seconds! So make sure that there are no API limits**

## Temperature and Humidity sensors
Type: remote
Address: http(s)://domain.or.ip.number:optional_port_number/folder1/folder2/uniqe_id#json_path1/json_path2/value

### Example
Here we use a second TerrariumPI server for the remote data. To get the right sensorid and the json_path value use the following url:
http://terrariumpi:8090/api/sensors

The construct the following url as address source : http://terrariumpi:8090/api/sensors/SENSOR_ID#sensors/0/current

