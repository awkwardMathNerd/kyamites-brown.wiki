# Project description

This project aims to design a device capable of measuring in real-time the methane content coming off UQ lakes and display it to a web dashboard. A capture chamber will sit on top of the lake and slowly fill with methane. A NGM2611-E13 methane sensor will measure the methane content as an output voltage, which can be used to determine the parts per million of methane in the capture chamber. The methane level will eventually accumulate to a point where it will exceed the accuracy of the sensor and the chamber will need to be vented. A servo motor driven by a Adafruit CRICKIT shield will open and close the valves for venting. To control the shield a bluetooth enabled particle argon will interface over I2C. The particle argon will be apart of a bluetooth low energy mesh network for sending the methane sensor data. The network will consist of the methane device on the lake, relays and a base node connected to a laptop. The laptop will push the data to web dashboard.

# KPIs
1. Able to measure methane within sufficient accuracy
2. Able to detect an unsafe level of methane (comparator)
3. Networking (BT mesh), establish mesh and be able to send over it, and ensure the health of the network stays above a certain health.
4. Solar panels, able to charge itself and effectively stay out indefinitely
5. Low power mode, able to enter a low power consumption mode whilst waiting for saturation of methane