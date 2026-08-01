# FallLine system architecture

## End-to-end data path

FallLine is organized into four cooperating layers:

1. **Sensing and detection:** The FallSense wearable samples its inertial measurement unit and evaluates motion locally on an ESP32.
2. **BLE gateway:** The FallLine mobile app subscribes to telemetry, alarm, and battery characteristics and can write control commands to the wearable.
3. **Cloud services:** Amazon Cognito authenticates application users, while DynamoDB stores alerts, device state, account profiles, and caregiver assignments.
4. **Caregiver experience:** The Next.js portal reads the shared cloud state and presents alerts, users, assignments, connectivity, and battery information.

```mermaid
sequenceDiagram
    participant IMU as IMU
    participant ESP as ESP32 firmware
    participant App as Mobile app
    participant AWS as Cognito and DynamoDB
    participant Web as Caregiver portal

    loop Continuous monitoring
        IMU->>ESP: Acceleration and rotation samples
        ESP->>ESP: Evaluate fall state machine
        ESP-->>App: Packed IMU and battery notifications
    end

    ESP->>ESP: Freefall, impact, and stillness confirmed
    ESP-->>App: Alarm notification
    App->>AWS: Write fall-alert record
    AWS-->>Web: Alert available to dashboard
    Web->>AWS: Acknowledge or update alert status
```

## Wearable layer

The firmware performs classification locally using a finite state machine rather than depending on a network service. A possible fall must pass through freefall, impact, and post-impact stillness stages before entering a pre-alarm window. Local processing gives the wearer immediate feedback and avoids making detection dependent on internet availability.

The BLE interface exposes separate paths for:

- IMU telemetry
- Confirmed alarm state
- Battery level on supported hardware
- Commands such as cancel, reset, buzzer control, and LED control

The MK1 and MK2 prototypes share their core behavior and BLE contract while using different sensors and supporting hardware.

## Mobile gateway layer

The React Native application manages the physical-device connection. It requests Android BLE permissions, discovers compatible peripherals, subscribes to GATT characteristics, decodes packed sensor values, monitors disconnects, and recovers subscriptions after alarm cancellation.

When an alarm is asserted, the app debounces repeated notifications and writes one event to the shared DynamoDB alert table using AWS credentials obtained through the configured authentication environment. It also mirrors the paired device identifier, connection state, and battery percentage for the caregiver dashboard.

Persistent background BLE operation is not implemented in the current prototype, so the mobile application is part of the active demonstration path.

## Cloud layer

The mobile application and caregiver portal share AWS-backed identity and data services:

- **Amazon Cognito:** Authentication and user identity
- **Amazon DynamoDB:** Fall alerts, device status, profiles, and caregiver assignments
- **AWS Amplify:** Client configuration and authentication integration

The portal contains local JSON-backed fallbacks for development when DynamoDB is unavailable. Production-like demonstrations should configure both clients against the same AWS environment so events written by the mobile gateway appear in the portal.

## Caregiver portal layer

The Next.js portal provides the remote monitoring interface. It supports user profiles, caregiver-to-patient assignments, current device state, alert history, and alert status updates. Cognito-backed roles separate patient and caregiver experiences, while API routes mediate access to stored application data.

## Repository boundaries

| Repository | Runtime boundary |
| --- | --- |
| [`fallsense-firmware`](https://github.com/Fall-Guys/fallsense-firmware) | ESP32 microcontroller |
| [`FallLine-Mobile-App`](https://github.com/Fall-Guys/FallLine-Mobile-App) | Android/iOS mobile application; the demonstrated BLE path is Android-focused |
| [`fall-alert-system-web-portal`](https://github.com/Fall-Guys/fall-alert-system-web-portal) | Next.js server and browser client |
