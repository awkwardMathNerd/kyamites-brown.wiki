# Sensor Integration

The NGM2611-E13 module is used for all capture chamber methane measurements. The module includes an already calibrated methane sensor, thermister and heater circuit. The Vout and Vref analog pins are connected directly to the Adafruit CRICKIT board. 

<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/ngm_schematic.png" alt="drawing" width="40%"/>

The Vout pin data represents the methane concentration within the capture chamber.

The Vref pin is a manufacturer preset pin with the voltage level for unsafe methane concentrations.

The Vout and Vref pins will be compared, activating an alarm if Vout matches or exceeds the reference pin voltage.

All comparator and voltage reading operations will be performed by the Particle Argon using the I2C interface with the CRICKET shield.

 

The AHU periodically calculates the concentration of methane in ppm and sends the data to the base node via the BLE mesh. The data is is uploaded to the online dashboard by the network connected host system where remote users can monitor the methane level and view its history on a line graph. Once we are put into contact with the project collaborators any additional metrics can be added to the dashboard eg. the maximum methane level for each day.