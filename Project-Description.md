Our project provides users with a way of controlling computer keys or shortcuts via hand gestures. By integrating the AWR1843BOOST radar sensor with an NVIDIA Jetson NX, gestures are identified through a neural network. The detected gesture is then transmitted to an nrf52840_dk development board. The nrf52840_dk is used to relay the detected gesture to an M5Core2, where gestures are visually represented on the display. These gestures are subsequently sent to the user's PC via UART, where they are processed by a GUI application. This plug-and-play solution offers users the flexibility to customize their computing experience by effortlessly binding gestures to desired keys.

Visit the [System Overview](https://github.com/tomedwa/Apollo-Blue/wiki/System-Overview) page for a detailed description of the entire system with diagrams.


# Available Gestures

| Gesture | Description | Icon on the M5core2 |
|---|---|---|
| Left | Swiping your hand from right to left in front of the sensor | pic here |
| Right | Swiping your hand from left to right in front of the sensor | pic here |
| Up | Swiping your hand upwards in front of the sensor | pic here |
| Down | Swiping your hand downwards in front of the sensor | pic here |
| Rotate Left | Making a circular clockwise motion with your hand in front of the sensor | pic here |
| Rotate Right | Making a circular anti-clockwise motion with your hand in front of the sensor | pic here |
| Forward | Pushing your fist towards the sensor | pic here |