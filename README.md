# FallLine

### Wearable fall detection and caregiver monitoring platform

[![Firmware](https://img.shields.io/badge/firmware-ESP32-00979D?logo=espressif&logoColor=white)](https://github.com/Fall-Guys/fallsense-firmware)
[![Mobile](https://img.shields.io/badge/mobile-React%20Native-61DAFB?logo=react&logoColor=black)](https://github.com/Fall-Guys/FallLine-Mobile-App)
[![Portal](https://img.shields.io/badge/portal-Next.js-000000?logo=next.js&logoColor=white)](https://github.com/Fall-Guys/fall-alert-system-web-portal)
[![Cloud](https://img.shields.io/badge/cloud-AWS-232F3E?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/)

FallLine is an end-to-end IoT prototype that detects fall events with a wearable sensor, relays alerts through a mobile application, and gives caregivers a web dashboard for monitoring users, devices, and alert history.

The system was developed as a collaborative senior design project at The University of Texas at Arlington. It connects embedded hardware, Bluetooth Low Energy, a cross-platform mobile gateway, AWS cloud services, and a caregiver-facing web portal into one working prototype.

## Innovation Day 2026 demo

See the complete FallLine prototype presented at UTA Innovation Day, including the wearable hardware, fall-detection workflow, mobile gateway, cloud integration, and caregiver portal.

**[Watch or download the project demo](https://github.com/Fall-Guys/FallLine/releases/download/innovation-day-2026/FallLine-Innovation-Day-2026-Demo.mp4)** · [View release details](https://github.com/Fall-Guys/FallLine/releases/tag/innovation-day-2026)


https://github.com/user-attachments/assets/b64f4cd3-c9db-4fb9-8ceb-a7bebeda8402


## System at a glance

```mermaid
flowchart LR
    subgraph Wearable["FallSense wearable"]
        IMU["6-axis IMU"] --> FSM["ESP32 fall-detection state machine"]
        FSM --> Feedback["Buzzer and status LED"]
    end

    FSM -- "BLE telemetry, alarm, battery" --> Mobile["FallLine mobile app"]
    Mobile -- "Cancel and device commands" --> FSM
    Mobile -- "Authenticated alerts and device status" --> Cloud["AWS Cognito + DynamoDB"]
    Cloud --> Portal["Caregiver web portal"]
    Portal -- "Users, assignments, alert status" --> Cloud
```

The mobile application is the gateway between the BLE wearable and the cloud. A confirmed alarm is written to the shared alert store, where it becomes available to the caregiver portal alongside device connectivity and battery information.

For a deeper technical breakdown, see the [system architecture](docs/SYSTEM_ARCHITECTURE.md).

## Source code

FallLine is split into three repositories because each part of the system has its own runtime, dependencies, and deployment process.

| Component | Responsibility | Source |
| --- | --- | --- |
| FallSense firmware | Samples motion, evaluates the fall state machine, controls local feedback, and exposes BLE services | [Fall-Guys/fallsense-firmware](https://github.com/Fall-Guys/fallsense-firmware) |
| FallLine mobile app | Connects to the wearable, displays live IMU and device data, sends device commands, and publishes confirmed alerts | [Fall-Guys/FallLine-Mobile-App](https://github.com/Fall-Guys/FallLine-Mobile-App) |
| Caregiver web portal | Provides authentication, user and caregiver management, device monitoring, and alert history | [Fall-Guys/fall-alert-system-web-portal](https://github.com/Fall-Guys/fall-alert-system-web-portal) |

## Fall-detection workflow

The wearable uses a deterministic, multi-stage state machine designed to reduce false alarms from ordinary movement:

1. **Monitor:** The IMU continuously measures acceleration and rotation.
2. **Detect freefall:** Low acceleration marks a possible fall in progress.
3. **Confirm impact:** A high-acceleration event must follow the freefall condition.
4. **Check stillness:** Post-impact motion is evaluated before escalating.
5. **Pre-alarm:** Audible and visual feedback gives the wearer a 10-second cancellation window.
6. **Raise alarm:** If the event is not canceled, the wearable continuously notifies the mobile app over BLE.
7. **Record and monitor:** The mobile gateway publishes the event for display in the caregiver portal.

The wearable can also receive commands from the mobile app to cancel or reset an alarm and control audible or visual feedback.

## Hardware generations

### FallSense MK1

- ESP32 WROOM-series microcontroller
- MPU6050 accelerometer and gyroscope
- Active-low piezo buzzer
- BLE telemetry, alarm notifications, and control commands

### FallSense MK2

- ESP32 Feather platform with the NimBLE stack
- Adafruit LSM6DSOX 6-DoF accelerometer and gyroscope
- MAX17048 LiPo battery fuel gauge
- WS2812B NeoPixel status indicator
- More efficient packed IMU telemetry using scaled 16-bit values

Both versions implement the same core detect–verify–notify workflow, allowing the mobile application to work with multiple prototype generations.

## Platform features

### Wearable firmware

- Local fall detection without streaming raw sensor data to the cloud for classification
- Sequential freefall, impact, and stillness verification
- Audible and visual device-state feedback
- Ten-second false-alarm cancellation period
- BLE alarm, telemetry, battery, and command characteristics
- Adjustable detection thresholds for prototype testing

### Mobile gateway

- Android BLE scanning, pairing, and reconnection handling
- Live accelerometer, gyroscope, and battery readings
- Alarm monitoring with duplicate-event protection
- Cancel, reset, and disconnect controls
- AWS Amplify and Cognito authentication
- Direct alert publishing to DynamoDB
- Synchronization of device identity, connectivity, and battery status with the portal

### Caregiver portal

- Authenticated caregiver and patient experiences
- User profiles and caregiver assignments
- Active alert and alert-history views
- Alert acknowledgement and status updates
- Wearable connection and battery monitoring
- DynamoDB-backed storage with a local development fallback
- Responsive dashboard built with reusable UI components

## Technology stack

| Layer | Technologies |
| --- | --- |
| Embedded | C++, Arduino, ESP32, NimBLE/BLE, I2C |
| Sensors and feedback | MPU6050, LSM6DSOX, MAX17048, piezo buzzer, NeoPixel |
| Mobile | React Native, Expo, TypeScript, React Native BLE PLX |
| Web | Next.js, React, TypeScript, Tailwind CSS, Radix UI |
| Cloud and identity | AWS Amplify, Amazon Cognito, Amazon DynamoDB |
| Collaboration | Git, GitHub, iterative prototype development |

## Running the complete prototype

Each component includes its own detailed setup instructions. At a high level:

1. Flash either the MK1 or MK2 firmware from the [firmware repository](https://github.com/Fall-Guys/fallsense-firmware) onto the matching ESP32 hardware.
2. Configure the shared AWS Amplify/Cognito environment used by the mobile app and portal.
3. Install and run the [mobile application](https://github.com/Fall-Guys/FallLine-Mobile-App) on a BLE-capable Android device.
4. Pair the mobile app with the FallSense wearable and verify the telemetry, alarm, and battery characteristics.
5. Start the [caregiver web portal](https://github.com/Fall-Guys/fall-alert-system-web-portal) with access to the same AWS resources.
6. Trigger a controlled test event and confirm the complete wearable → mobile → cloud → portal flow.

> [!IMPORTANT]
> FallLine is an academic prototype and is not a certified medical device. Fall testing should only be performed in a controlled environment using safe test equipment.

## Project scope

FallLine demonstrates how a compact wearable can perform local motion analysis while using a mobile gateway and cloud-backed dashboard for remote monitoring. The prototype focuses on the complete integration path: sensing, detection, user cancellation, BLE communication, authenticated event storage, and caregiver visibility.

The three source repositories remain independent so the embedded, mobile, and web applications can be developed and deployed with the tools appropriate to each platform. This repository is the central project overview and entry point for the complete system.
