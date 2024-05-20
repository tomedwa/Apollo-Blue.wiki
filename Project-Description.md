## Project Summary
Our project aims to provide users with a way of controlling computer keys or shortcuts via hand gestures. Using the data collected from a mmW radar sensor, gestures will be identified using machine learning. The detected gesture is then transmitted to an nrf52840_dk development board via UART. The nrf52840_dk is used to advertise the detected gesture using the ble iBeacon protocol. The M5Core2 filters for the iBeacon messages from the nrf52840_dk and extracts the gesture. Upon receiving a gesture, the M5Core2 displays it as an icon and transmits it to the computer through UART.

## Hardware Block Diagram

![hardware_block](https://github.com/tomedwa/Apollo-Blue/assets/135190075/c12cb637-cfd1-44b9-8517-619c996ea8d1)

## Modular Firmware Architecture
We implemented a modular firmware architecture to facilitate easy updates and feature additions. This includes creating separate drivers for UART and iBeacon tasks on the NRF52840, allowing new features to be integrated without disrupting existing functionality. Additionally, by using the iBeacon protocol for communication with user devices, the project employs a one-to-many communication architecture. This enables a single radar sensor to control multiple devices simultaneously, providing a scalable framework for future expansion.

## Set list of gestures to implement

| Gesture | Description | Icon on the M5core2 | Gesture ID |
|---|---|---|---|
| Left | Swiping your hand from right to left in front of the sensor | Arrow pointing left | 0x01 |
| Right | Swiping your hand from left to right in front of the sensor | Arrow pointing Right | 0x02 |
| Up | Swiping your hand upwards in front of the sensor | Arrow Pointing Up | 0x03 |
| Down | Swiping your hand downwards in front of the sensor | Arrow Pointing Down | 0x04 |
| Rotate Left | Making a circular anti-clockwise motion with your hand in front of the sensor | Arrow pointing in a circular direction clockwise | 0x05 |
| Rotate Right | Making a circular clockwise motion with your hand in front of the sensor | Arrow pointing in a circular direction anti-clockwise | 0x06 |

## Flowcharts
| Data Processing PC | Nrf52840_dk | M5Core2 |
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

![proto](https://github.com/tomedwa/Apollo-Blue/assets/135190075/7ac1ac7c-6dcd-4f27-aa8a-cf9b421ea5d8)

## Machine Learning Approach
**GOAL:** Real-time gesture recognition

1. Filter the data from the mmw radar sensor to ensure the collected data is as reliable as possible.
2. Train a machine learning model to recognise gestures.
3. Make accurate real-time predictions.

        

## DIKW Pyramid Abstraction

### Data
- **Radar Signals:** Raw mmW Radar outputs.
- **Bluetooth Packets:** Raw Bluetooth transmission data.
- **Machine Learning Inputs:** Initial gesture data.

### Information
- **Gesture Identification:** Processed data indicating specific gestures.
- **Connection Quality:** Analyzed Bluetooth stability and signal strength.
- **Software Tools:** Utilized frameworks like TensorFlow for data processing.

### Knowledge
- **Algorithm Design:** Understanding of gesture data processing for HID functionality.
- **System Integration:** Insights into integrating hardware and software for optimal performance.
- **Environmental Impact:** Knowledge of factors affecting signal accuracy and system stability.

### Wisdom
- **Optimization Strategies:** Enhanced algorithm adjustments based on user feedback and testing.
- **GUI Design:** Development of a user-friendly interface for gesture customization and control.
- **Adaptive Learning:** Implementation of machine learning to refine gesture recognition continuously.
