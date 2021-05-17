# Project description

This project aims to design a device capable of measuring in real-time the methane content coming off UQ lakes and display it to a web dashboard. A capture chamber will sit on top of the lake and slowly fill with methane. A NGM2611-E13 methane sensor will measure the methane content as an output voltage, which can be used to determine the parts per million of methane in the capture chamber. The methane level will eventually accumulate to a point where it will exceed the accuracy of the sensor and the chamber will need to be vented. A servo motor driven by a Adafruit CRICKIT shield will open and close the valves for venting. To control the shield a Bluetooth enabled particle argon will interface over I2C. The particle argon will be apart of a Bluetooth low energy mesh network for sending the methane sensor data. The network will consist of the methane device on the lake, relays and a base station unit BSU connected to a laptop. The laptop will push the data to a web dashboard using python.

# KPIs
1. The device is able to measure methane with a sufficient accuracy
2. Able to take advantage of the reference reading from the sensor to detect an unsafe level of methane
3. Able to establish communication through Bluetooth Mesh, whilst ensuring the network is healthy throughout all operations
4. The device is able to be permanently be situated in the UQ Lake through the use of a rechargeable battery and solar charger
5. When the device is not taking a measurement it is able to enter a low power sleep mode, where all power is switched off to conserve battery