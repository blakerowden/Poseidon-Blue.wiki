# Project and Scenario Description

This project aims to use a mmW radar to track the occupancy of a room. This information must be uploaded to an online dashboard for viewing by the user. Both the number of occupants and their position in the room will be displayed, using Machine learning techniques to refine the information.

# Key Performance Indicators

1. The overall uptime of the system should be stable for at least 8 hours without experiencing a critical fault.
2. Able to successfully identify 3 people in an area of 5mx5m that is positioned 3 metres away from the mmW radar. 
3. Tracking data should be accurate to a resolution of 20cm
4. Room occupancy estimation should remain within +/- 2 people 90% of the uptime
5. Latency should be less than or equal to 5 seconds between sensing and online dashboard update. The overall goal will be to have delays bottlenecked by internet factors alone and experience no hardware delays.
6. Both the current room occupancy and the history of room occupancy should be viewed using an online dashboard. The history should be viewable for the same length as the embedded system uptime.

# System Overview
## Block Diagram of System
<p align="center">
  <img width="547" height="267" src="https://user-images.githubusercontent.com/68169898/169455693-ac0e923d-616d-4a3b-abf6-0aa7abfd0d33.png">
</p>
The AWR1843BOOST mmW board is connected to the Jetson Nano via USB. The Jetson reads the configuration file and sends the configuration
commands to radar via UART port 1. After the initialization sequence, the radar starts sending detection
data to Jetson via UART port 2. The Jetson then publishes the results via MQTT to an online dashboard which can be accessed via a GUI running on a PC. Optionally point cloud and tracking data are saved to log files.

# Sensor Integration
The only sensor currently being utilised is the AWR1843 mmW Radar. The mmW radar is interfaced with a Jetson Nano and provides fast and accurate updates. Given the current project scope, further sensor integration is not required.

# Wireless Networking
## Network Protocol and Topology

The current network topology is very simple and does not require any complex protocols. Data is passed from the radar to the Jetson Nano using USB serial. Data is then published to the online dashboard using MQTT Network Protocol.
<p align="center">
  <img width="553" height="414" src="https://github.com/blakerowden/Poseidon-Blue/blob/main/images/MQTT-Protocol-Commands.jpg">
</p>

# Algorithms
To cluster the point cloud generated from the mmW the **DBSCAN** algorithm was used. THE DBSCAN is a *Density-Based Spatial Clustering of Applications with Noise*, it finds core samples of high density and expands clusters from them. It was chosen as it is perfect for data which contains clusters of similar density.