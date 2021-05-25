# Project Configurability
Steps taken to ensure ability to reconfigure device:
* Hardware  
  * All modules are connected together using either bootlace lugs and screw connectors or 100 mil jumper ends
  * All components can be removed and replaced using only a small flathead screwdriver and medium cross screwdriver
  * Mounting of components is done using bolts, cable ties or double sided tape
* Firmware 
  * Code is used in a modular structure for ease of finding and changing elements of firmware 
  * All configurations are made using #define statements and are found in their respective myoslib/driver files.

# Field Deployment Plan
Steps taken to ensure device can be deployed by non-team members:
* The battery can easily be attached/detached by opening the lid of the device, no other electrical work needs to be done.
* A tie-down rope can be attached to the device relatively easily so that it can be anchored to the shore of the lake.
* The device takes all measurements and performs other functions automatically and doesn't require any external interaction