* Bind the gestures to arrow keys and get at least a 256 block in the game 2048 using gestures
* reliable gesture recognition with limited errors and low latency 
* Stability of Bluetooth connection with consistent transmission of gesture data without interruptions or delays
* Reliable system performance regardless of environmental factors (varying light conditions or background clutter)
* idk a 5th KPI here

## 1. Gesture Recognition Accuracy
The gesture recognition accurately identifies all of the defined gestures. The accuracy should be good enough for the user to bind the gestures to the arrow keys and play the game 2048 using only gestures.

## 2. Gesture Recognition Latency
The latency of gesture recognition should be consistent and no more that 2-3 seconds max.

## 3. Bluetooth Communication Reliability
The Bluetooth communication from the nrf52840_dk to the M5Core2 should be stable. The strength of the connection will be displayed in the GUI on the PC.

## 4. GUI Application 
The GUI application is reliable and has the following features:
    * RSSI strength of the iBeacon packets received in the M5Core2
    * Options to bind the gestures to any keyboard key.
    * Toggle gesture recognition on/off

## 5. M5Core2 Icon Display
The correct gesture is displayed reliably on the M5Core2 with low latency.