The air monitor reads PM data from a serial stream and gas sensor data from analogue sensors.

Currently serperate scripts are used to capture data from each sensor.

*[pms1003IOT.py](https://github.com/hantsairquality/monitor_v1/wiki/pms1003IOT) is the script for pulling data from the PMSx003 sensors. Parses lines of serial data from the PM sensor and sends it to opensensors.io via MQTT messages.

*[ppm.py](https://github.com/hantsairquality/monitor_v1/blob/master/ppm.py) is a copy of pms1003IOT.py with UDP protocol for plotting to an online chart

