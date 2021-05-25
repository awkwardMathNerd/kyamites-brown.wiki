# Project Progress

14/05/2021:  
* Received components from course coordinator
* Ordered power components (KPI 4 for solar panels)

16/05/2021:
* Designed and soldered the power and timing board (KPI 5)
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/power_top.jpg" alt="drawing" width="40%"/>
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/power_bottom.jpg" alt="drawing" width="40%"/>

17/05/2021:
* Created wires and connections between all subsystems
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/everything_connected.jpg" alt="drawing" width="40%"/>

18/05/2021:
* Received solar power components (KPI 4), and tested charging in the sun [red LED on charging board]
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/solar_panel.jpeg" alt="drawing" width="40%"/>

18/05/2021:
* Begun an Adafruit CRICKIT driver to control the onboard Atmel SAMD21 over I2C TWI. Explored BLE Mesh libraries to start a methane sensor server and sensor relay clients to pass data over the network

19/05/2021
* Begun testing for WiFi capabilities on the Particle Argon, had to install the firmware for the ESP32
* Tested Zephyr WiFi shell with attached antenna and performed scan for networks, was successful

20/05/2021
* Finished Adafruit CRICKIT driver and started to add application functionality 

21/05/2021
* Begun construction for device housing 
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/roof_solarHole.jpg" alt="drawing" width="40%"/>
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/base_antenna.jpg" alt="drawing" width="40%"/>

* Completed installation of all major components in the base part of the housing
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/base_mostlyInstalled.jpg" alt="drawing" width="40%"/>
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/base_allParts.jpg" alt="drawing" width="40%"/>

22/05/2021
* Finished the solar panel and battery installation on the lid
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/roof_battery.jpg" alt="drawing" width="40%"/>

* Finished construction of the device housing including all required piping for valve and air pump functionality
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/base_done.jpg" alt="drawing" width="40%"/>

* Particle Argon tested for sending and receiving data via pinging the Argon over WiFi from a separate computer. Test was successful
* MQTT functionality is now fully functional, capable of communicating with dashboard and dashboard is capable of decoding the protocol buffer encoded message from the Particle Argon 

23/5/2021
* Implemented interfacing between argon and CRICKIT using the seesaw I2C protocol
* Pump and valve can be controlled by the argon
* MQTT and WiFi combined into proper myoslib library files for further testing
* Deployed device on lake, jump in methane levels above room standard - error seemed to occur after stirring the lake, may have been a WiFi deadspot that prevented upload of data

24/5/2021
* Updated code to now feature a waiting feature after failing to connect
* Device open and unconnected (blue Particle Argon LED)
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/completed_unconnected.jpg" alt="drawing" width="40%"/>

* Device open and connected to the WiFi (green Particle Argon LED)
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/completed_connected.jpg" alt="drawing" width="40%"/>  

* Deployed device in UQ lake
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/deployed_at_night.jpg" alt="drawing" width="40%"/>

25/5/2021
* Device continued to get data
<img src="https://github.com/awkwardMathNerd/kyamites-brown/raw/photos/deployed_during_day.jpg" alt="drawing" width="40%"/>
