A wireless robot controlled using hand gestures detected by an accelerometer (ADXL345) and communicated via nRF24L01 modules. The system is built using Arduino Nano boards and is designed for intuitive, hands-free control.

✅ Project Overview

The Hand Gesture Controlled Robot interprets hand tilt movements to control the robot's motion:

1-Forward

2-Backward

3-Left

4-Right

5-Stop

The controller unit uses an ADXL345 accelerometer to detect gestures, processed by an Arduino Nano, which transmits commands using nRF24L01 modules to the receiver on the robot.

📖 Working Principle

#Transmitter Side:

ADXL345 senses hand orientation along X, Y, Z axes.

Arduino Nano processes accelerometer data.

Arduino sends command wirelessly via nRF24L01 to the robot.

#Receiver Side:

nRF24L01 receives the command.

Arduino Nano decodes it and controls motors through a motor driver.

Robot moves in the direction corresponding to the hand gesture.

🛠️ Hardware Details

1️⃣ Arduino Nano

Main controller on both transmitter and receiver sides.

Reads sensor data and communicates using SPI with nRF24L01.

2️⃣ nRF24L01 Module

Wireless transceiver operating in 2.4 GHz ISM band.

SPI-based communication.

Data rate up to 2 Mbps.

3️⃣ ADXL345 Accelerometer

Detects hand tilting movements.

3-axis acceleration data used for gesture recognition.

