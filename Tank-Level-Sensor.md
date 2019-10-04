I've looked at a number of different methods for measuring water level height including mechanical floats and electrical probes at different heights.  Ultrasound based sensors are by far the most practical and easiest to install.

Ultrasound sensors are similar to those found on the bumpers of cars, so the technology is well understood and more importantly made to be robust (I don't want to be replacing them for a long time).

Here's the one I bought from eBay:  [https://www.ebay.com.au/itm/283287924922](https://www.ebay.com.au/itm/283287924922) 
![Tank Sensor](https://user-images.githubusercontent.com/49963682/66174308-b3a69600-e697-11e9-89c7-c359946f5189.png)

The sensor is waterproof and wired back to a circuit board using a long cable.  While I haven't mounted it yet, I'm planning to mount the sensor in the domed top of the tank and then run the cable to a waterproof enclosure that will hold the circuit board and ESP32.

But before I start thinking about mounting, I'll need to sort out how the sensor is read by the ESP32.

I found this article which gives a good overview of how to mount the sensor in a water tank: [https://core-electronics.com.au/projects/water-tank-level-sensor](https://core-electronics.com.au/projects/water-tank-level-sensor)

And here's a detailed explanation of how it works at the wire level, with a code example: [https://wiki.dfrobot.com/Weather_-_proof_Ultrasonic_Sensor_with_Separate_Probe_SKU___SEN0208](https://wiki.dfrobot.com/Weather_-_proof_Ultrasonic_Sensor_with_Separate_Probe_SKU___SEN0208)