# Project and Scenario Description
This project aims to use a mmW radar to track the occupancy of a room. This information must be uploaded to an online dashboard for viewing by the user. Both the number of occupants and their position in the room will be displayed, using Machine learning techniques to refine the information.
# Key Performance Indicators
* Run for up to 2 hours without crashing
* Identify a person from 5 metres away with a range resolution of 20cm
* Successfully approximate room occupancy with +/- 2 people
* Have latency of less than 10 seconds between sensing and online dashboard update
* View both current situation and history of room occupancy using an online dashboard
# System Overview
## Block Diagram of System
<p align="center">
  <img width="547" height="267" src="https://github.com/blakerowden/Poseidon-Blue/blob/main/images/BlockDiagram.drawio.png">
</p>
The AWR1843BOOST mmW board is connected to the Jetson Nano via USB. The Jetson reads the configuration file and sends the configuration
commands to radar via UART port 1. After the initialization sequence, the radar starts sending detection
data to Jetson via UART port 2. The Jetson then publishes the results via MQTT to an online dashboard which can be accessed via a GUI running on a PC. Optionally point cloud and tracking data are saved to log files.

## Top-level Flow Diagram

# Sensor Integration
## AWR1843 mmW Radar

# Wireless Networking
## Network Topology

## Network Protocol
Data is passed from the radar to the Jetson Nano using USB serial.

Data is published to the online dashboard using MQTT Network Protocol.
## Network Diagram

# Algorithms
* To cluster the point cloud generated from the mmW the DBSCAN algorithm was used. THE DBSCAN is a Density-Based Spatial Clustering of Applications with Noise, it finds core samples of high density and expands clusters from them. It was chosen as it is perfect for data which contains clusters of similar density.