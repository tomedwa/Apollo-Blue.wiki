This section outlines the approach taken for collecting data, training a machine learning model, and using the model to make predictions on new data. The code discussed in this section is found in the path python/AWR1843_sensor.

Data Collection
Undoubtedly the most boring (yet most important) part of the project is collecting gesture data. The sensor_data_collector.py script was used for this purpose. The script works by counting to three and, on three, it collects 30 data points for a specific gesture and saves them as a numpy array in the gesture_data directory. This process is repeated a number of times specified by the user for each gesture.

In the code snippet below from the sensor_data_collector.py script, the user must specify the action_index to correspond to the gesture they are trying to collect data for. For example, action_index = 5 corresponds to the 'down' gesture. The script will then run and collect the same gesture 30 times in a row, giving the user a few seconds in between collections to reposition themselves.

```
frame_number = 0
n_frames = 30
count_down = 2
sequence_number = 0
count_down_num = 3
action_index = 5
max_sequence = 30

dlen = 2
X_b = np.zeros((n_frames, 3))

DATA_PATH = os.path.join("gesture_data")  # path for exported np arrays
actions = ["left", "right", "up", "down", "r_left", "r_right"]
```

## Training the Model
Once the data is collected, the next step is to train a machine learning model. The data collected from the sensor_data_collector.py script is pre-processed and used to train a model capable of recognizing different gestures.

### 1. Pre-processing
The package_gesture_data_npz.py script is used to pre-process the data and package and label the data before training the model.

### 2. Model selection
The gesture_model_training.py script was used to train a model with the collected data. Below is a code snippet of the model.
```
model = Sequential()
model.add(Dense(64, activation="relu", input_shape=(90,)))
model.add(Dense(32, activation="relu"))
model.add(Dense(6, activation="softmax"))


# Compile the model
model.compile(
    optimizer="adam", loss="sparse_categorical_crossentropy", metrics=["accuracy"]
)
```

The input layer to the model expects data with 90 features, this corresponds to 30 data points each for the x, y and velocity. Additionally, two hidden layers are used. The first hidden layer has 64 neurons with ReLU activation, and the second hidden layer has 32 neurons with ReLU activation. The output layer has 6 neurons with a softmax activation function, corresponding to the six gesture classes (left, right, up, down, r_left, r_right).

### 3. Training
The pre-processed and labeled data is used to train the model. During training, the model learns to associate the input data patterns with the corresponding gesture labels. The training process involves multiple epochs where the model's weights are adjusted to minimize the loss function.
```
test_loss, test_accuracy = model.evaluate(x_test, y_test)
```

## Making predictions
For predicting gestures in real time, 30 frames of data are collected and processed to be in the same format as what the model was trained on and fed into the trained model. The model then returns an array that indicates its certainty of whether an action has been detected. An action is deemed valid only if the model is more than 85% certain. The predict_window.py script is used to real time gesture recognition.

```
pred_data = X_b.flatten()
res = model.predict(np.expand_dims(pred_data, axis=0))[0]

if res[np.argmax(res)] > 0.85:
    detected_ges = actions[np.argmax(res)]
    print(np.max(res))
    print(detected_ges)
    if detected_ges == "left":
        ser.write(b"1$")
    elif detected_ges == "right":
        ser.write(b"2$")
    elif detected_ges == "up":
        ser.write(b"3$")
    elif detected_ges == "down":
        ser.write(b"4$")
    elif detected_ges == "r_left":
        ser.write(b"5$")
    elif detected_ges == "r_right":
        ser.write(b"6$")
else:
    print("No Gesture Detected")

time.sleep(1)
```

This code snippet demonstrates the process of making predictions in real-time based on the collected sensor data. If a gesture is detected with high confidence (greater than 85%), the corresponding action is executed. Otherwise, it is indicated that no gesture was detected.

## Configurability
The project is configured in a way that new gestures or additional gesture data can be collected and the model can be retrained very easily. 
The process for adding additional gestures or recording more data is:
### 1. Record more data using the sensor_data_collector.py
Specify the sequence_number and max_sequence and the action_index for the existing or new action.
Then record the data.

### 2. Pre-process the data using the package_gesture_data_npz.py script

### 3. Train the model using this new data. gesture_model_training.py

### 4. Update the actions array if necessary and off you go! predict_window.py
