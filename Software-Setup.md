You will want to complete the software installation after the wiring is complete, but before you install the QT PY into the case.

### Step 1. 
Follow the directions [here](https://learn.adafruit.com/adafruit-qt-py-esp32-s2/circuitpython) to install circuit python onto the QT Py. I used Circuit Python V7.3.3, as the latest stable version at the time of writing. If you use a different version, you may need to update the libraries below.

### Step 2. 
Copy/clone the contents of the [software directory](https://github.com/ilikecake/ESP32-Weather-Station/tree/main/Software) to the CIRCUITPY drive. Make sure you get both the two python files and the 'lib' subfolder.

### Step 3. 
If you used a different version of Circuit Python, you will need to use new libraries. The latest libraries can be found [here](https://github.com/adafruit/Adafruit_CircuitPython_Bundle). Even if you used the same version of Circuit Python, there might be new versions of the libraries available.

  The required libraries are:
* adafruit_bme280 (folder)
* adafruit_bus_device (folder)
* adafruit_minimqtt (folder)
* adafruit_ntp.mpy
* adafruit_requests.mpy
* neopixel.mpy

You can also use [CircUp](https://learn.adafruit.com/keep-your-circuitpython-libraries-on-devices-up-to-date-with-circup) to update/install the required libraries.

### Step 4.
Update the 'secrets_template.py' file with your favorite text editor to set up your WIFI and MQTT info. Save the updated file as 'secrets.py' in the same directory.

### Step 5.
At this point, your device should be working, taking measurements and sending them to the MQTT broker. Take some time at this point to verify that the device is working properly.



