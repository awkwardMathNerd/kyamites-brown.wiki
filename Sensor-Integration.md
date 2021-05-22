# Sensor Integration

The NGM2611-E13 module is used for all capture chamber methane measurements. The module includes an already calibrated methane sensor, thermister and heater circuit. The Vout and Vref analog pins are connected directly to the Adafruit CRICKIT board. 

<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/ngm_schematic.png" alt="drawing" width="40%"/>

The Vout pin data represents the methane concentration within the capture chamber.

The Vref pin is a manufacturer preset pin with the voltage level for unsafe methane concentrations.

The Vout and Vref pins will be compared, activating an alarm if Vout matches or exceeds the reference pin voltage. Once the alarm activates the capture chamber will vent and refill.

All comparator and voltage reading operations will be performed by the Particle Argon using the I2C interface on the CRICKET shield. The voltage data is to be read from the Vout pin and converted into the concentration, this data is sent to the dashboard. The dashboard will display the calibration values, the concentration relative to the time between measurements and the capture chamber area and the rate of methane collection. 