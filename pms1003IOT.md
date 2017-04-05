This script reads lines from the serial port. on a Raspberry Pi 3 or Zero W this is /dev/ttyS0 on all other versions this is /dev/ttyAMA0.

The project currently uses the opensensor.io IoT message broker. 

    mqttc.connect("mqtt.opensensors.io")

The purpose of the broker is to compile the messages from different devices into a topic. For the PM sensors, JSON data is parsed to the topic

    /users/josh/odi/airquality/pmcount 

The monitor uses MQTT to communicate to the message broker. Each device has it's own client id and password. These are emailed out.


    mqttc = mqtt.Client(client_id=“xxx")
    mqttc.username_pw_set("xxx", password=“xxx")
    