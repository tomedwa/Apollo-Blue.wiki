In this section, we discuss the key challenges and issues encountered during the development of the Apollo-Blue project, along with the solutions implemented to address them.

### 1. Synchronisation of iBeacon Bluetooth Communication
One of the primary challenges was ensuring proper synchronization between the iBeacon advertisement packets and the M5Core2. When the iBeacon advertisement packet was updated, it was crucial for the M5Core2 to promptly recognize this update and interface with the user PC.

To address this, a counter was incremented each time the iBeacon advertisement packet was updated. This counter value was included in the packet transmitted by the NRF52840. The M5Core2 monitored this counter, and upon detecting a change, it triggered the necessary actions to interface with the user PC. This method ensured reliable synchronization between the devices, facilitating smooth communication and data exchange.

### 2. Signal processing challenges
The AWR1843 radar sensor is highly sensitive and capable of collecting a vast amount of data points from various objects within its field of view. This sensitivity posed a challenge in terms of filtering the data to detect only the relevant gestures, as the raw data included a significant amount of noise from irrelevant objects.

To filter the data effectively, the processing was confined to a specific zone around the sensor: 20 cm on either side and between 10 and 60 cm above the sensor. This zone was chosen based on the typical range of user hand movements. Data points or objects outside this range were ignored.

Additionally, K-Means clustering was employed to estimate the position of the user's hand amidst the noisy data. This clustering technique grouped the data points into clusters, enabling the system to isolate the hand's position from other objects. By streamlining the data in this manner, the machine learning model could be trained more effectively, leading to faster and more accurate gesture predictions.
