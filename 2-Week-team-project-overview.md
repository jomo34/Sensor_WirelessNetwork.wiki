2 Week:

We decided to modify the designated open source code through discussion for the team project and proceed with the role distribution of team members
1. client-server : 유상연
2. back-end: 조연겸
3. data set: 이준영, 정시연

Design:

1.Location Fingerprinting 
 - Each location is divided through various signal strengths (fingerprints) received from a number of routers measured at that location.
2.Weighted k-Nearest Neighbours (WKNN)

How the data set is measured:

1. Select reliable APs, ignore measured values from remaining APs/hotspots
2. Measure RSS values from APs at several locations in the building
3. Measurement is performed for a predefined time (30 seconds) for consistency of measurements, and the average value is calculated and stored on the radio map.

Experimental setup:

Because RSS values at specific locations vary from device to device, normalization is required for APP to work well on various devices
(Database should contain various directional information of a location, and when actually positioning it, it should be possible to identify the location in one direction)

device:

1. galaxy s22(https://www.samsung.com/sec/smartphones/galaxy-s22/specs/)
2. galaxy S9+ (https://www.samsung.com/sec/support/model/SM-G965NZRALUO/)

