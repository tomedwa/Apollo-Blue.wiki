## Project Summary
Our project aims to provide users with a way of controlling computer keys or shortcuts via hand gestures. By integrating a mmW radar sensor with an NVIDIA Jetson NX, gestures will be identified using machine learning. The detected gesture is then transmitted to an nrf52840_dk development board via UART. The nrf52840_dk is used to relay the detected gesture to an M5Core2 using Bluetooth. The M5Core2 then receives these gestures on the user's end and interacts with the GUI application on the user's computer. Upon receiving a gesture, the M5Core2 displays it as an icon and transmits it to the computer through UART.

## Hardware Block Diagram

![system_block_diagram](https://github.com/tomedwa/Apollo-Blue/assets/135190075/6a625039-9bf2-49ff-bc9a-5832b26cd8a3)

## Set list of gestures to implement

| Gesture | Description | Icon on the M5core2 |
|---|---|---|
| Left | Swiping your hand from right to left in front of the sensor | pic here |
| Right | Swiping your hand from left to right in front of the sensor | pic here |
| Up | Swiping your hand upwards in front of the sensor | pic here |
| Down | Swiping your hand downwards in front of the sensor | pic here |
| Rotate Left | Making a circular clockwise motion with your hand in front of the sensor | pic here |
| Rotate Right | Making a circular anti-clockwise motion with your hand in front of the sensor | pic here |
| Forward | Pushing your fist towards the sensor | pic here |

## Flowcharts
| Nrf52840_dk | M5Core2 | Jetson NX |
|---|---|---|
| ![flowchart_m5core2](https://github.com/tomedwa/Apollo-Blue/assets/135190075/f47e027c-293e-49b9-97ad-942959cd1b59) | ![flowchart_nrf52840_dk](https://github.com/tomedwa/Apollo-Blue/assets/135190075/d79c1171-bf5c-4a5b-b84b-84b831a04097) | ![flowchart_jetsonnx](https://github.com/tomedwa/Apollo-Blue/assets/135190075/2ec6e871-cbfa-4126-bc9f-0460523307ed) |

## Wireless Network Communications
detail about how ble is implemented and how connection is established

## DIKW Pyramid Abstraction???