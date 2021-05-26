# Sensor Integration

The NGM2611-E13 module is used for all capture chamber methane measurements. The module includes an already calibrated methane sensor, thermister and heater circuit. The Vout and Vref analog pins are connected directly to the Adafruit CRICKIT board. 

<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/ngm_schematic.png" alt="drawing" width="40%"/>

The Vout pin data represents the methane concentration within the capture chamber.

The Vref pin is a manufacturer preset pin with the voltage level for unsafe methane concentration, 5000ppm.

The Vout and Vref will be measured and entered into the methane concentration calculation formula. If the concentration exceeds a preset threshold, the capture chamber will vent.

All voltage reading, calculation and venting operations will be performed by the Particle Argon using the I2C interface on the CRICKIT shield. The concentration data is sent to the dashboard. The dashboard will display the calibration values, the concentration relative to the time between measurements and the capture chamber area and the rate of methane collection. 