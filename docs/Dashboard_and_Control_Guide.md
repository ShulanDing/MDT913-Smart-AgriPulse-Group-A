# Smart AgriPulse Dashboard and Control Guide

MDT 913 – Team A

This guide describes how to monitor simulated greenhouse conditions, operate individual devices and interpret control responses in the Smart AgriPulse prototype.

## 1. Dashboard Overview

The web dashboard allows users to monitor three simulated devices and manage irrigation and ventilation through automatic and manual operating modes.

### Displayed Parameters

| Parameter | Unit or Status | Description |
|---|---|---|
| Soil Moisture | % | Simulated soil moisture level |
| Temperature | °C | Ambient temperature |
| Humidity | % | Relative air humidity |
| Irrigation Pump | ON / OFF | Reported irrigation state |
| Ventilation Fan | ON / OFF | Reported ventilation state |
| Operating Mode | AUTO / MANUAL | Current control mode |
| Device Status | Online / Offline | Device connectivity |

The dashboard requests updated information from Node-RED every second.

## 2. Device Selection

The prototype includes three simulated devices.

| Device | Implementation |
|---|---|
| AgriNode01 | ESP32 simulated in Wokwi |
| AgriNode02 | Software MQTT client |
| AgriNode03 | Software MQTT client |

Select the appropriate device before changing its operating mode or sending a control command.

Each device maintains its own control state.

## 3. Automatic Mode

In AUTO mode, Node-RED determines the required actuator states using sensor readings and predefined thresholds.

### 3.1 Irrigation Control

| Soil Moisture | Pump Behaviour |
|---|---|
| Below 35% | Turn ON |
| 35% to below 65% | Maintain previous state |
| 65% or above | Turn OFF |

### 3.2 Ventilation Control

| Temperature | Fan Behaviour |
|---|---|
| Above 32°C | Turn ON |
| Above 30°C to 32°C | Maintain previous state |
| 30°C or below | Turn OFF |

This control method is known as hysteresis. It helps reduce frequent switching when sensor readings fluctuate near a threshold.

## 4. Manual Mode

To operate a simulated actuator manually:

1. Select the target device.
2. Switch the operating mode to MANUAL.
3. Select the desired pump or ventilation state.
4. Wait for the next device status update.
5. Verify that the reported actuator state matches the requested state.
6. Return to AUTO mode to restore automatic control.

For AgriNode01, the simulated actuator states can also be observed in Wokwi.

- Blue LED – Irrigation pump
- Red LED – Ventilation fan

## 5. Example Verification Scenarios

The following examples are based on observations documented in the final project report.

### Automatic Irrigation

| Soil Moisture | Observed Pump State |
|---|---|
| 25.9% | ON |
| 50.1% | ON |
| 82.6% | OFF |

The pump remained active at 50.1% because the upper switching threshold had not been reached.

### Manual Ventilation

At 17.8°C, manual ventilation was enabled for AgriNode01. The red LED turned on, and the subsequent telemetry message reported the updated ventilation state.

### Independent Device Control

When AgriNode02 was switched to manual ventilation, AgriNode03 remained in AUTO mode. This demonstrates independent device control within the tested configuration.

## 6. Device Connectivity and Error Handling

| Condition | System Behaviour |
|---|---|
| No valid telemetry for 16 seconds | Dashboard marks the device offline |
| Invalid sensor readings | Node-RED rejects the invalid data |
| ESP32 command timeout of 15 seconds | Simulated outputs are switched off |
| Lost MQTT connection detected by ESP32 | Simulated outputs are switched off |

An offline device may display outdated readings. Check connectivity before interpreting its reported state.

## 7. Cloud Data and Historical Monitoring

Selected readings from AgriNode01 are stored in ThingSpeak at intervals of at least 20 seconds.

| ThingSpeak Field | Recorded Data |
|---|---|
| Field 1 | Soil moisture |
| Field 2 | Temperature |
| Field 3 | Relative humidity |
| Field 4 | Irrigation pump state |
| Field 5 | Ventilation fan state |

Actuator states are represented numerically, with 0 indicating OFF and 1 indicating ON.

Historical charts can be used to review environmental changes and compare sensor readings with actuator activity.

## 8. Common Observations

| Observation | Explanation |
|---|---|
| Pump remains ON at 50% moisture | Hysteresis maintains the previous state |
| Device appears offline | Valid telemetry has stopped arriving |
| Manual command appears delayed | The dashboard is waiting for updated device feedback |
| Cloud readings update less frequently | ThingSpeak receives sampled data |
| Node02 and Node03 are absent from cloud history | Historical cloud logging currently covers Node01 only |

## 9. Scope and Limitations

The prototype uses simulated sensors and actuators. Actual water consumption, crop growth and physical equipment performance have not been measured.

The control thresholds are intended for demonstration purposes and may require adjustment for real agricultural applications.

## 10. Related Documentation

- [Project README](../README.md)
- [Final Project Report](../GitHub_MDT913_Smart_AgriPulse_Final_Report.pdf)

---

Dashboard documentation prepared by Zimu Jin.
