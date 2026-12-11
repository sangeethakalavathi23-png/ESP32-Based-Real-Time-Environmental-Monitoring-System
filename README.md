## ESP32 Based Real-Time Environmental Monitoring System

## Project Overview

This project implements a real-time environmental monitoring system using ESP32 and a DHT22 sensor. The system collects temperature and humidity data and transmits the sensor readings through Wi-Fi using the MQTT communication protocol.

The transmitted data is received by an MQTT broker and visualized using a Node-RED dashboard with temperature and humidity gauges.

The complete system was developed and tested using the Wokwi simulation platform.

## Objectives

- Interface a DHT22 sensor with ESP32.
- Measure temperature and humidity values.
- Establish Wi-Fi connectivity using ESP32.
- Implement MQTT communication for sensor data transmission.
- Publish temperature and humidity readings to an MQTT broker.
- Receive MQTT messages using Node-RED.
- Create a real-time dashboard for monitoring environmental data.
- Verify successful data transmission and visualization.

## Components and Technologies Used

Hardware Components (Simulated)

- ESP32 Development Board
- DHT22 Temperature and Humidity Sensor

 Software and Tools

- Wokwi – ESP32 circuit simulation
- Arduino IDE-compatible ESP32 programming environment
- Embedded C / Arduino Framework
- MQTT Protocol – Message communication
- MQTT Broker – mqtt-dashboard.com
- Node-RED – Dashboard development and data visualization

## System Architecture

ESP32 + DHT22 Sensor
↓
Temperature and Humidity Data Acquisition
↓
Wi-Fi Connectivity
↓
MQTT Protocol
↓
MQTT Broker
↓
Node-RED MQTT Input
↓
Node-RED Dashboard
↓
Real-Time Temperature and Humidity Visualization

## Implementation

1. ESP32 and Sensor Interfacing

- Created an ESP32-based simulation in Wokwi.
- Interfaced the DHT22 sensor with ESP32.
- Read temperature and humidity values from the sensor.

2. Wi-Fi Connectivity

- Configured ESP32 Wi-Fi connectivity using the Wokwi-GUEST network.
- Established a wireless connection for data communication.

3. MQTT Communication

- Configured MQTT broker connectivity.
- Established MQTT communication between ESP32 and the broker.
- Published temperature and humidity readings through MQTT messages.

4. MQTT Data Verification

- Monitored the published sensor readings through the Wokwi Serial Monitor.
- Verified the MQTT published messages using the MQTT client web interface.
- Confirmed that temperature and humidity data were successfully transmitted.

 5. Node-RED Dashboard Development

- Configured MQTT input nodes in Node-RED.
- Connected the MQTT data flow to dashboard components.
- Created temperature and humidity gauges.
- Displayed the received environmental data on the dashboard.

## Testing and Results

The complete simulated system was successfully tested.

- ESP32 sensor simulation executed successfully.
- Temperature readings were received.
- Humidity readings were received.
- Wi-Fi connectivity was established.
- MQTT connection and message publishing were verified.
- Sensor data was received through the MQTT client interface.
- Temperature and humidity values were displayed on the Node-RED dashboard.

## Key Learning Outcomes

- ESP32 sensor interfacing
- Wi-Fi communication
- MQTT publish and subscribe mechanism
- IoT data transmission
- MQTT broker configuration
- Node-RED flow development
- Real-time dashboard visualization
- Embedded system debugging and testing

## Conclusion

Successfully completed an ESP32-based real-time environmental monitoring system using the Wokwi simulation platform.

The project demonstrates sensor data acquisition, wireless communication using Wi-Fi, MQTT-based message transmission, and real-time data visualization using Node-RED.

This project provided practical exposure to embedded systems, communication protocols, and IoT-based monitoring applications.

## Project Demo Link
https://drive.google.com/drive/folders/1dPf6gC-rIYTragmMZ-mdpRZt6qwXY0S0?usp=sharing
