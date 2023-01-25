Once the device is set up, there is not much interaction that is required. A few notes about the operation of the device.
* The device will use the hostname set up in the secrets.py file. You can use this to find the device on your network.
* Sensor data will be sent to the MQTT broker every ~10 seconds
* The device sends discovery packets over MQTT when it connects, so it should be automatically recognized by home assistant. You should see three entries under 'Settings->Devices & Services->Entities':

<img src="https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/HA_entities.JPG" height="200">

There is an RGB LED on the ESP32 board. The LED will be set to different colors to indicate device status:
* Red: Device is attempting to connect to wifi
* Blue: Device is attempting to connect to MQTT broker
* White: Device is getting time from NTP
* Green: blinks about once per 10 seconds when everything is normal.

The device should be able to gracefully handle communication issues. If the device looses connection to the wifi access point or the MQTT broker, it will attempt to reconnect 200 times, waiting approximately 30 seconds between attempt. If all 200 attempts fail, it will hard reset the controller and try again.

NTP is not required for device function. The device will try to get time from the NTP servers, but it will give up after ~5 seconds if it can't get a response from the NTP servers. If it does not get a response, it will try again every ~15 min. If it gets a time from the servers, it will update the time every 24 hours.