# Sensor Integration



The NGM2611-E13 module will be used for methane level measurements. This module includes a calibrated methane sensor and a thermister and heater circuit which keeps the sensor at a consistent temperature. The Vout and Vref pins produce voltage signals and so are connected to analog input pins on the the Adafruit CRICKIT board. The readings from the two pins are combined to determine the methane content and are calibrated such that Vout exceeds Vref if methane is at an unsafe concentration so that a comparator can be used to trigger an alarm signal. The CRICKIT is connected to the AHU (argon) via i2c so this is used to retrieve data from the sensors. 

The AHU periodically calculates the concentration of methane in ppm and sends the data to the base node via the BLE mesh. The data is is uploaded to the online dashboard by the network connected host system where remote users can monitor the methane level and view its history on a line graph. Once we are put into contact with the project collaborators any additional metrics can be added to the dashboard eg. the maximum methane level for each day.