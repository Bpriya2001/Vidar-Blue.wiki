The following components are present in the wireless network communication:
1. Thingy-52
2. ESP32C3
3. Web Dashboard

The wireless communication between the Thingy-52 and ESP32C3 uses the BLE protocol which is used for low-power and short-range communication. The message is sent in the following format: "0xAA, 0X01,0X02,0X03,0X04". The ESP32C3 would need to decode this data and extract the sensor values. These values are processed by the machine learning algorithm and the Air Quality information is sent to the web dashboard.

MQTT COMMUNICATION FOR WEB DASHBOARD ?

The following is the message protocol diagram 
// ADD AFTER MEETING