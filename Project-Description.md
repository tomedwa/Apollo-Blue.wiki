## Project Summary
Our project aims to provide users with a way of controlling computer keys or shortcuts via hand gestures. By integrating a mmW radar sensor with an NVIDIA Jetson NX, gestures will be identified using machine learning. The detected gesture is then transmitted to an nrf52840_dk development board via UART. The nrf52840_dk is used to advertise the detected gesture using the ble iBeacon protocol. The M5Core2 filters for the iBeacon messages from the nrf52840_dk and extracts the gesture. Upon receiving a gesture, the M5Core2 displays it as an icon and transmits it to the computer through UART.

All UART communication will be encoded in the JSON format.

To develop the gesture recognition model, we'll use both a USB camera and the mmW radar sensor simultaneously. By synchronising the video and sensor data, we can establish a reliable reference for each gesture, enabling precise training of the gesture recognition model. However, the USB camera will only be used for training purposes and won't be used in the final product.

A Synthetic Aperture radar will be implemented on the Jetson NX where the sensor data is received.

## Hardware Block Diagram

![system_block_diagram](https://github.com/tomedwa/Apollo-Blue/assets/135190075/6a625039-9bf2-49ff-bc9a-5832b26cd8a3)

## Set list of gestures to implement

| Gesture | Description | Icon on the M5core2 | Gesture ID |
|---|---|---|---|
| Left | Swiping your hand from right to left in front of the sensor | Arrow pointing left | 0x01 |
| Right | Swiping your hand from left to right in front of the sensor | Arrow pointing Right | 0x02 |
| Up | Swiping your hand upwards in front of the sensor | Arrow Pointing Up | 0x03 |
| Down | Swiping your hand downwards in front of the sensor | Arrow Pointing Down | 0x04 |
| Rotate Left | Making a circular clockwise motion with your hand in front of the sensor | Arrow pointing in a circular direction clockwise | 0x05 |
| Rotate Right | Making a circular anti-clockwise motion with your hand in front of the sensor | Arrow pointing in a circular direction anti-clockwise | 0x05 |
| Forward | Pushing your fist towards the sensor | An X | 0x06 |

## Flowcharts
| Jetson NX | Nrf52840_dk | M5Core2 |
|---|---|---|
| ![flowchart_jetsonnx](https://github.com/tomedwa/Apollo-Blue/assets/135190075/747862ce-6e82-4db7-b504-7cdd3ddbd074) | ![flowchart_nrf52840_dk](https://github.com/tomedwa/Apollo-Blue/assets/135190075/d79c1171-bf5c-4a5b-b84b-84b831a04097) | ![flowchart_m5core2](https://github.com/tomedwa/Apollo-Blue/assets/135190075/f47e027c-293e-49b9-97ad-942959cd1b59) |

## Wireless Network Communications
We have decided to use the iBeacon protocol for communication between the nrf52840_dk and M5Core2 devices. This is because it is easy to implement and the lightweight iBeacon protocol is ideal for this project as very small amounts of data are being transmitted at a time. 

```
struct bt_data modified_ad[] = {
    BT_DATA_BYTES(BT_DATA_FLAGS, BT_LE_AD_NO_BREDR),
    BT_DATA_BYTES(BT_DATA_MANUFACTURER_DATA,
        0x4c, 0x00, /* Apple */
        0x02, 0x15, /* iBeacon */
        'A', 'P', 'O', 'L', /* UUID[15..12] */
        'L', 'O', /* UUID[11..10] */
        '-', 'B', /* UUID[9..8] */
        'L', 'U', /* UUID[7..6] */
        'E', 0x01, 0x02, 0x03, 0x04 0x05, /* UUID[5..0] */
        countHighByte, countLowByte, /* Major */
        0x00, gestureID, /* Minor */
        IBEACON_RSSI) /* Calibrated RSSI @ 1m */
};
```

Above is the proposed structure of the iBeacon advertisement packet for transmitting the gesture information. The MAJOR and MINOR numbers are used to store the data to be sent. The MAJOR number will hold a unique 'stamp' each gesture. This 'stamp' is a uint16_t that starts at 1 and is incremented for every new gesture detected. This tells the M5Core2 when the advertisement packet has been updated. The MINOR number will have the gesture type id.

This packet will be advertised in 100ms intervals to ensure low latency transfer when new data is transmitted.

### Protocol Communication Diagram
It is clear in the below diagram that we have decided to design the communication for the project to be as simple as possible to meet the design needs. All UART communication is JSON encoded and the iBeacon data is stored in the MAJOR and MINOR numbers.

![protocol_diagram](https://github.com/tomedwa/Apollo-Blue/assets/135190075/555c86af-d45c-4eab-b19a-12790470f300)

## Machine Learning Approach
**GOAL:** Real-time gesture recognition

1. Train using camera and mmW radar data.
    - Extract holistic keypoints on camera using [mediapipe holistic](https://github.com/google/mediapipe/blob/master/docs/solutions/holistic.md).
    - Sync data with sensor.
2. Train an LSTM DL Model with synched data.
3. Make real-time predictions using sequences.

        

## DIKW Pyramid Abstraction

### Data
- **Radar Signals:** Raw signal outputs from mmW Radar devices.
- **Gesture Data:** Initial gesture recognition data before processing.
- **Bluetooth Packets:** Raw data packets transmitted via Bluetooth from the nrf52840_dk to the M5Core2.
- **Machine Learning Inputs:** Raw data used for training gesture recognition models.

### Information
- **Processed Gestures:** Gesture data processed to identify specific gesture patterns.
- **Bluetooth Connection Status:** Information about the stability and strength of Bluetooth connections.
- **Gesture-to-Command Mapping:** Mapping of recognized gestures to specific keyboard commands for HID interface.
- **Programming Frameworks and Tools:** Utilization of specific software and tools like TensorFlow for machine learning.

### Knowledge
- **Gesture Recognition Algorithms:** Advanced understanding of how radar data correlates with specific hand gestures.
- **Signal Integrity Influences:** Knowledge of how environmental factors and system settings impact signal processing and recognition accuracy.
- **System Integration:** Comprehensive understanding of integrating mmW Radar with Jetson NX and M5Core2, ensuring compatibility and optimal performance.

### Wisdom
- **System Optimization:** Tailoring algorithms to enhance recognition accuracy and reduce latency based on real-world testing feedback.
- **User Interface Design:** Creating a GUI that intuitively displays gesture recognition status and allows easy customization of gesture-to-command bindings.
- **Adaptive Use of Technology:** Strategic decisions to use machine learning for improving gesture recognition over time, making the system smarter and more reliable.