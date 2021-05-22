# Project Description
This wiki documents the implementation of a real-time methane measurement device designed for the UQ Lakes. The methane concentration slowly building within the capture chamber will be measured as an analog voltage from the NGM-2611-E13 methane sensor. Once the methane concentration accumulates past a specified parts per million threshold, the chamber will be vented using a valve and air pump. The valve and air pump functionality will be driven by an Adafruit CRICKIT shield. To control the CRICKIT shield a WiFi enable Particle Argon will interface via I2C. This Particle Argon will communicate methane concentration readings to an online dashboard via WiFi, utilizing protocol buffer encoding and MQTT.

# KPIs
1. The device is able to measure methane with a sufficient accuracy
2. Able to take advantage of the reference reading from the sensor to detect an unsafe level of methane
3. Device is capable of connecting to WiFi and sending protocol buffer encoded information packets to a dashboard through MQTT
4. The device must be capable of self-sustaining itself on the UQ Lake, from a minimum of 1 day to several, through the use of a rechargeable battery and solar charging unit
5. When the device is not taking a measurement it is able to enter a low power sleep mode, where all power is switched off to conserve battery