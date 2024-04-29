## Key Performance Indicators (KPIs) for Gesture Recognition Project

### 1. Gesture Recognition Accuracy
- **Objective:** Ensure that the gesture recognition system accurately identifies all defined gestures.
- **Metric:** Percentage of gestures correctly recognized out of the total gestures attempted.
- **Target:** High accuracy to allow users to control and play the game "2048" using gestures as inputs for arrow keys.
- **Data Collection:** Log and analyze the outcomes of gesture recognition attempts during testing sessions.

### 2. Gesture Recognition Latency
- **Objective:** Minimize the delay from gesture initiation to system recognition.
- **Metric:** Time taken (in seconds) from the end of a gesture to its recognition by the system.
- **Target:** Consistently achieve a latency of no more than 2-3 seconds.
- **Data Collection:** Use timestamps in the system logs to measure and record the latency for each gesture.

### 3. Bluetooth Communication Reliability
- **Objective:** Maintain stable Bluetooth communication between the nrf52840_dk and the M5Core2.
- **Metric:** Stability and strength of the Bluetooth connection, displayed on the GUI.
- **Target:** Achieve and maintain a strong connection with minimal dropouts during operation.
- **Data Collection:** Monitor and log connection strength and interruptions displayed on the PC’s GUI.

### 4. GUI Application
- **Objective:** Ensure that the GUI application is user-friendly and functions reliably.
- **Metric:** Functional assessment of key features:
  - RSSI strength of the iBeacon packets received in the M5Core2.
  - Ability to bind gestures to any keyboard key.
  - Toggle for turning gesture recognition on and off.
- **Target:** All features must be fully operational with no critical bugs.
- **Data Collection:** Perform user testing and collect feedback on GUI functionality and reliability.

### 5. M5Core2 Icon Display
- **Objective:** Display the correct gesture icons on the M5Core2 quickly and accurately.
- **Metric:** Accuracy and latency of icon displays following gesture recognition.
- **Target:** Icons must be displayed with correct correspondence to recognized gestures with a latency of less than 1 second.
- **Data Collection:** Log the timing and accuracy of icon displays during user interaction trials.
