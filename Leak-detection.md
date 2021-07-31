Water flow detection is key for inferring leakage and preventing wastage. 

Challenges
Invasive flow meters although effective require plumbing and maintenance. 

The intent of this project is to demonstrate a non-invasive water flow detection solution capturing the variations in the vibrations on the pipe during the flow. 

Solution Overview:
1. ESP-32 microcontroller with 6-Axis IMU mounted on the Water pipe captures the sensor readings and uploads it to MQTT broker hosted in IBM Cloud
2. ML pipeline trains on the IMU sensor readings during the flow and in no flow scenario and generates the coefficients required to classify the flow, no flow scenario
3. Node-RED Dashboard uses these coefficients to classify the flow status based on real-time sensor data.

Procedure:
1. Mount ESP-32 microcontroller with 6-Axis IMU on the pipe firmly with 3M Attachment tape at appropriate position to capture the water flow vibrations.



2. Refer https://developer.ibm.com/tutorials/iot-mobile-phone-iot-device-bluemix-apps-trs/ for cloud configuration 
