# Wireless Network Topology
WiFi is the selected wireless topology for this project. The WiFi enabled Particle Argon is to be used with a whip antenna to connect to the University of Queensland infrastructure WiFi. The methane sensor concentration data is then encoded using protocol buffers and uploaded to Tago via MQTT.

To decode the protocol buffers, Tago's packet decoding feature has been provided a specific file for protocol buffer decoding to read the correct sensor concentration.

All network protocols are handled by Zephyr and MQTT.