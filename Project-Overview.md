# Project and Scenario Description
This project aims to use a mmW radar to track the occupancy of a room. This information must be uploaded to an online dashboard for viewing by the user. Both the number of occupants and their position in the room will be displayed, using Machine learning techniques to refine the information.
# Key Performance Indicators
* Run for up to 2 hours without crashing
* Identify a person from 5 metres away with a range resolution of 20cm
* Successfully approximate room occupancy with +/- 2 people
* Have latency of less than 10 seconds between sensing and online dashboard update
* View both current situation and history of room occupancy using online dashboard
# System Overview
## Block Diagram of System
![block_diagram](https://user-images.githubusercontent.com/68169898/168948893-9baf5371-612a-4471-bf36-0d78b1031ea1.png)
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
* Algorithms schemes used - e.g. Machine learning approaches