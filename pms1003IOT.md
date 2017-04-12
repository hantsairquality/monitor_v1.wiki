This script reads lines from the serial port. on a Raspberry Pi 3 or Zero W this is /dev/ttyS0 on all other versions this is /dev/ttyAMA0.

The project currently uses the opensensor.io IoT message broker. 

    mqttc.connect("mqtt.opensensors.io")

The purpose of the broker is to compile the messages from different devices into a topic. For the PM sensors, JSON data is parsed to the topic

    /users/josh/odi/airquality/pmcount 

The monitor uses MQTT to communicate to the message broker. Each device has it's own client id and password. These are emailed out.


    mqttc = mqtt.Client(client_id=“xxx")
    mqttc.username_pw_set("xxx", password=“xxx")

The data headings are as follows: -
            timestamp
            clientId - the mqtt client ID used to identify the sensor node
            PM1.0    - 1µm Particulate matter concentration in µg/m3
            PM2.5    - 2.5µm Particulate matter concentration in µg/m3
            PM10     - 10 µm Particulate matter concentration in µg/m3
            PM1.0 (STD)    - standardised 1 µm Particulate matter concentration in µg/m3
            PM2.5 (STD)    - standardised 2.5 µm Particulate matter concentration in µg/m3
            PM10  (STD)    - standardised 10 µm Particulate matter concentration in µg/m3
            >0.3um         - unsure of what these are i interpret it as total particles greater than 0.3µm
            >0.5um 
            >1.0um 
            >2.5um   
            >5.0um 
            >10um     

    