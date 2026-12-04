# Smart AgriPulse

**IoT Precision Irrigation and Microclimate Monitoring System**

MDT 913 – Internet of Things Practitioner  
University of Wollongong in Dubai (UOWD)  
Team A | December 2026

## 1. Project Overview

Smart AgriPulse is an IoT prototype designed to monitor greenhouse conditions and automate irrigation and ventilation. The project explores how sensor readings can support irrigation decisions in arid environments such as the United Arab Emirates.

The system uses simulated sensors and actuators, allowing environmental monitoring, automated control and remote operation without physical hardware.

## 2. Key Features

- Real-time soil moisture, temperature and humidity monitoring
- Automatic irrigation and ventilation control
- Manual control through a web dashboard
- Independent monitoring of three simulated devices
- Historical data storage and visualisation through ThingSpeak
- Device connectivity monitoring
- Invalid sensor data rejection and communication failure handling

## 3. System Architecture

| Component | Technology | Function |
|---|---|---|
| Device Simulation | Wokwi, ESP32, DHT22 | Environmental data collection |
| Communication | MQTT, Mosquitto | Data transmission and control messages |
| Gateway | Node-RED | Data validation and automated control |
| Cloud Storage | ThingSpeak | Historical data recording |
| Application | Web Dashboard | Real-time monitoring and manual control |
| Testing | MQTTX | MQTT communication verification |

Sensor readings are published approximately every five seconds using MQTT. Node-RED processes incoming data and sends control commands to the corresponding device. Selected readings from AgriNode01 are stored in ThingSpeak at intervals of at least 20 seconds.

## 4. Automatic Control Logic

The system uses hysteresis to reduce frequent switching of simulated actuators.

| Actuator | Turn ON | Turn OFF |
|---|---|---|
| Irrigation Pump | Soil moisture below 35% | Soil moisture at or above 65% |
| Ventilation Fan | Temperature above 32°C | Temperature at or below 30°C |

Between the thresholds, each actuator retains its previous state.

Users can switch between AUTO and MANUAL modes through the dashboard.

## 5. Simulated Devices

| Device ID | Simulation Method |
|---|---|
| AgriNode01 | Wokwi ESP32 simulation |
| AgriNode02 | Software MQTT client |
| AgriNode03 | Software MQTT client |

Each device has a unique identity and can be monitored and controlled independently.

## 6. Testing and Evaluation

The following scenarios were evaluated during the project:

- Automatic irrigation and ventilation
- Manual control and mode recovery
- Independent multi-device operation
- MQTT communication and cloud data storage
- Device timeout and recovery
- Invalid telemetry rejection
- Communication latency
- Broker authentication

Detailed results, screenshots and limitations are included in the final project report.

## 7. Project Documentation

- Project proposal
- Wokwi simulation project files
- [Final Project Report](GitHub_MDT913_Smart_AgriPulse_Final_Report.pdf)

## 8. Limitations and Future Improvements

The current prototype uses simulated sensors and LED indicators. Actual water consumption and agricultural performance have not been measured.

Future improvements include physical hardware integration, enhanced communication security, configurable control thresholds and historical data collection across all devices.

## 9. Team Members

- Shulan Ding
- Zimu Jin
- Magsud Zalov

---

Developed for the MDT 913 group project at the University of Wollongong in Dubai.
