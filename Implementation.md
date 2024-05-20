**Step by step guide on how to set up and run the project** 

## Setting up data processing PC

### 1. Install required dependencies on the data processing PC
```
pip install pyqtgraph matplotlib PyQt5 scikit-learn tensorflow keras pyautogui
```
### 2. Edit the predict_window.py script located in python/AWR1843_sensor/ to configure the serial ports for data transfer from the AWR1843 radar sensor. Update the following sections:
```
# Raspberry pi / linux
CLIport = serial.Serial("/dev/ttyACMX", 115200)
Dataport = serial.Serial("/dev/ttyACMY", 921600)
```
OR
```
# Windows
CLIport = serial.Serial('COMX', 115200)
Dataport = serial.Serial('COMY', 921600)
```

### 3. Configure Serial Ports for NRF52840 Communications in the predict_window.py script.
```
# Raspberry Pi / Linux
ser = serial.Serial("/dev/ttyACMZ", 115200)
ser.timeout = 1
```
OR
```
ser = serial.Serial("COMZ", 115200)
ser.timeout = 1
```

## Setting up User PC

### 1. Install required dependencies for the GUI
```
pip install customtkinter pyautogui pyserial
```

### 2. Configure Serial Port for M5Core2
Edit the main.py script located in python/pc_gui/main.py to set up the serial port for communications with the M5Core2:
```
# Raspberry Pi / Linux
ser = serial.Serial(port="/dev/ttyACMX", baudrate=115200, timeout=1)
```
OR
```
# Windows
ser = serial.Serial(port="COMX", baudrate=115200, timeout=1)
```

## Running the project

### 1. Run the AWR1843 sensor script for detecting and recognising gestures.
On the data processing PC, navigate to the directory containing predict_window.py and execute the script from the command line:
```
python -W ignore predict_window.py
```
The -W ignore flag is used to suppress warnings from the code that interfaces with the AWR1843 sensor, which uses a deprecated version of Python. For more details, see [ibaiGorordo's GitHub repository](https://github.com/ibaiGorordo/AWR1843-Read-Data-Python-MMWAVE-SDK-3-)

### 2. Run the GUI on the user PC
Launch the GUI and configure any necessary shortcut key bindings. Navigate to the directory containing main.py and run the script:
```
python main.py
```

