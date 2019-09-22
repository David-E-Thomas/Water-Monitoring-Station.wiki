# Homie Design
Homie is still a work in progress, but there's enough their for me to start.

One aspect that Homeie promises to solve is the link between Openhab discovery and MQTT connected devices.  Openhab has pretty good discovery for bindings that are implemented directly in Openhab, but if you abstract the device away from Openhab's environment using MQTT, then things become a little more tricky.

Homie promises to solve the discovery problem by defining how sensors are described, configured and managed via an MQTT interface.

Three of my sensors are straight forward: temperature, humidity, water tank level.

All of these are passive sensors that get read periodically (say once an hour) and reported as a simple integer value.

However, the flow meter is a problem and I'm yet to sort out how to do it.

## Config
Sensors are represented as five Items  on a Thing using the Homie 3.0 convention:

LWT: homie / WaterMonitor / $state → lost

### Device - Water Monitoring Station
* homie / WaterMonitor / $homie → 3.0
* homie / WaterMonitor / $name → "Water Monitoring Station"
* homie / WaterMonitor / $state → ready
* homie / WaterMonitor / $extensions → “” 
* homie / WaterMonitor / $implementation → “ESP32” 
* homie / WaterMonitor / $nodes → thermostat, hygrometer, tank1storage, tank2lstorage, flow

### Item - Thermostat
* homie / WaterMonitor / thermostat / $name → “Tank Temperature Sensor"
* homie / WaterMonitor / thermostat / $properties → “temperature"
* homie / WaterMonitor / thermostat / temperature → 22 
* homie / WaterMonitor / thermostat / temperature / $settable → "false"
* homie / WaterMonitor / thermostat / temperature / $format → “-20:100"
* homie / WaterMonitor / thermostat / temperature / $name → "Water Tank Temperature"
* homie / WaterMonitor / thermostat / temperature / $unit → °C
* homie / WaterMonitor / thermostat / temperature / $datatype → integer

### Item - Humidity
* homie / WaterMonitor / hygrometer / $name → “Tank Humidity Sensor"
* homie / WaterMonitor / hygrometer / $properties → “humidity”
* homie / WaterMonitor / hygrometer / humidity → 60%
* homie / WaterMonitor / hygrometer / humidity / $settable → “false"
* homie / WaterMonitor / hygrometer / humidity / $name → Water Tank Humidity
* homie / WaterMonitor / hygrometer / humidity / $format → “0:100"
* homie / WaterMonitor / hygrometer / humidity / $unit → %
* homie / WaterMonitor / hygrometer / humidity / $datatype → integer

### Item - Tank Storage Level
* homie / WaterMonitor / tank1storage / $name → “Tank 1 Sensor"
* homie / WaterMonitor / tank1storage / $properties → “level”
* homie / WaterMonitor / tank1storage / level → 15000
* homie / WaterMonitor / tank1storage / level / $settable → “false"
* homie / WaterMonitor / tank1storage / level / $format → “0:38000”
* homie / WaterMonitor / tank1storage / level / $name → Water Tank 1 Storage Level
* homie / WaterMonitor / tank1storage / level / $unit → L
* homie / WaterMonitor / tank1storage / level / $datatype → integer
* homie / WaterMonitor / tank2storage / $name → “Tank 2 Sensor"
* homie / WaterMonitor / tank2storage / $properties → “level”
* homie / WaterMonitor / tank2storage / level → 15000
* homie / WaterMonitor / tank2storage / level / $settable → “false”
* homie / WaterMonitor / tank2storage / level / $format → “0:38000”
* homie / WaterMonitor / tank2storage / level / $name → Water Tank 1 Storage Level
* homie / WaterMonitor / tank2storage / level / $unit → L
* homie / WaterMonitor / tank2storage / level / $datatype → integer

### Item - Water Flow
* homie / WaterMonitor / flow / $name → “Water Flow Sensor"
* homie / WaterMonitor / flow / $properties → “instantaneous, thishour, thisday, thisweek”
* homie / WaterMonitor / flow / instantaneous → 5
* homie / WaterMonitor / flow / instantaneous / $settable → “false"
* homie / WaterMonitor / flow / instantaneous / $name → "Water Flow"
* homie / WaterMonitor / flow / instantaneous / $unit → "L/m"
* homie / WaterMonitor / flow / instantaneous / $datatype → integer

* homie / WaterMonitor / flow / thishour → 250
* homie / WaterMonitor / flow / thishour / $settable → “false"
* homie / WaterMonitor / flow / thishour / $name → "Water Used This Hour"
* homie / WaterMonitor / flow / thishour / $unit → "L"
* homie / WaterMonitor / flow / thishour / $datatype → integer

* homie / WaterMonitor / flow / thisday → 654
* homie / WaterMonitor / flow / thisday / $settable → “false"
* homie / WaterMonitor / flow / thisday / $name → "Water Used Today"
* homie / WaterMonitor / flow / thisday / $unit → "L"
* homie / WaterMonitor / flow / thisday / $datatype → integer

* homie / WaterMonitor / flow / thisweek → 2505
* homie / WaterMonitor / flow / thisweek / $settable → “false"
* homie / WaterMonitor / flow / thisweek / $name → "Water Used This Week"
* homie / WaterMonitor / flow / thisweek / $unit → "L"
* homie / WaterMonitor / flow / thisweek / $datatype → integer