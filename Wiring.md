A wiring diagram is shown below. The picture for the power plug and antenna are pretty wrong, but you get the idea. Note the orientation of the diode. If you solder it in backwards, it won't work. Also, the capacitor is polarized, so make sure you solder it in the correct orientation.

[<img src="https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/Wiring-Schematic.JPG" height="400">](https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/Wiring-Schematic.JPG)

I used 24 gage wires for the power, and the Stemma QT wire for the connection to the BME280. The 24 gage wires are probably thicker than needed, but there is plenty of room to use them as long as you don't use too much extra wire length. I recommend partially assembling the device as you do the wiring in order to determine proper lengths for the wires. You don't want to end up with a lot of extra wire inside the CPU box or you will have trouble finding a place for all of it.

Where there is no connector, I soldered the wires directly to the devices. The final wiring should look something like this:

[<img src="https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/Wiring-wire_pic.JPG" height="400">](https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/Wiring-wire_pic.JPG)

Approximate wire lengths are
* Power Entry: 4.5"
* Sensor: 4"
