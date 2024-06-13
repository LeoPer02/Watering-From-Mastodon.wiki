# The Wesmos, the Mega and the Plant:

## Overview 
This project involves two Arduino boards communicating via Serial port. The first Arduino, a Wemos D1, uses MQTT to exchange messages with a Raspberry Pi. The second Arduino, a Mega 2560, reads data from four sensors and checks them against predefined thresholds. When data exceeds the thresholds, the Mega performs actions via actuators and sends both the data and the actions performed to the Wemos D1. Additionally, the Wemos D1 receives actions and new threshold values from the Raspberry Pi, which are then passed to the Mega. The Mega executes these actions and updates the threshold values based on user inputs from an application.

## Hardware Requirements
- Arduino Mega 2560
- Wemos D1 R2 (ESP8266)
- Raspberry Pi
- 4 Sensors (e.g., temperature, humidity, light, and gas sensors)
- Actuators (e.g., relays, motors, alarms)
- Jumper wires
- Breadboard
-  Power supply

## Project Structure

* Arduino Mega 2560:
  - Reads data from the 4 sensors.
  - Checks data against predefined thresholds.
  - Performs actions via actuators when data exceeds thresholds.
  - Sends both sensor data and actions performed to the Wemos D1 via Serial communication.
  - Receives new threshold values and actions from Wemos D1 and updates accordingly.

* Wemos D1:
  - Receives data and actions from Arduino Mega.
  - Publishes this information to the MQTT broker over Wi-Fi.
  - Receives actions and new threshold values from the MQTT broker.
  - Passes received actions and thresholds to the Arduino Mega via Serial.

* Raspberry Pi:
  - Acts as the MQTT broker.
  - Receives and handles MQTT messages from the Wemos D1.
  - Sends actions and new threshold values to the Wemos D1 based on user inputs from the application.

## Data Flow

1. Sensor data is collected by the Arduino Mega 2560.
2. When thresholds are exceeded, the Mega performs actions via actuators.
3. The Mega sends both the sensor data and details of the actions performed to the Wemos D1 via Serial.
4. The Wemos D1 publishes this information to the MQTT broker on the Raspberry Pi.
5. The Raspberry Pi processes and handles the incoming MQTT messages.
6. User application sends new actions and threshold values to the Raspberry Pi.
7. The Raspberry Pi sends these new actions and thresholds to the Wemos D1 via MQTT.
8. The Wemos D1 receives and passes these to the Arduino Mega.
9. The Arduino Mega updates the thresholds and executes the new actions.

## Key Benefits

1. Real-time monitoring and control based on sensor data.
2. Wireless data transmission via MQTT.
3. Detailed logging of both sensor data and actuator actions.
4. Dynamic updating of thresholds and actions based on user inputs.
5. Scalability with additional sensors, actuators, or MQTT subscribers.