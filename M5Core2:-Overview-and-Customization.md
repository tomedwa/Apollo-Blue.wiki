## Quick Guide: M5Core2 Overview and Customization

### System Overview

The project uses an M5Core2 device to display and send gestures detected via Bluetooth from an iBeacon. The main steps are:
1. **Initialization**: Sets up the M5Core2 display and BLE communication.
2. **Scanning**: The BLE device scans for iBeacon signals.
3. **Data Processing**: Extracts gesture information from iBeacon data.
4. **Display and Send**: Displays the identified gesture on the M5Core2 and sends it to the GUI over UART.

### Configuration

You can customize the system by modifying the `4011_ibeacon_config.h` file.

#### iBeacon MAC Address

Change the MAC address to match your iBeacon:
```cpp
const std::string targetMAC = "AA:BB:CC:DD:EE:FF";
```

#### Gesture Definitions

Update gesture names and IDs as needed:
- The `GestureID` is the hex value received in the minor package over Bluetooth.
- The `gestures[]` are the name the M5 sends over UART to the GUI to interparete.
```cpp
enum GestureID {
  LEFT = 0x01,
  RIGHT = 0x02,
  UP = 0x03,
  DOWN = 0x04,
  R_LEFT = 0x05,
  R_RIGHT = 0x06
};

const char* gestures[] = {
  "left", "right", "up", "down", "r_left", "r_right"
};
```

#### Display Colors

Customize the display colors:
```cpp
const uint16_t SCREEN_BACKGROUND = BLACK; // Change to your preferred color
const uint16_t TEXT_COLOR = WHITE;        // Change to your preferred color
```

### Example Configuration

Here's an example with a new gesture and custom colors:
```cpp
#ifndef IBEACON_CONFIG_H
#define IBEACON_CONFIG_H

#include <string>

const std::string targetMAC = "AA:BB:CC:DD:EE:FF";

enum GestureID {
  LEFT = 0x01,
  RIGHT = 0x02,
  UP = 0x03,
  DOWN = 0x04,
  R_LEFT = 0x05,
  R_RIGHT = 0x06,
  NEW_GESTURE = 0x07
};

const char* gestures[] = {
  "left", "right", "up", "down", "r_left", "r_right", "new_gesture"
};

const int NUM_GESTURES = sizeof(gestures) / sizeof(gestures[0]);

const uint16_t SCREEN_BACKGROUND = BLUE; // Custom background color
const uint16_t TEXT_COLOR = YELLOW;      // Custom text color

#endif  // IBEACON_CONFIG_H
```
