# Sensor Node Firmware Design

**Author:** Ayoub Jibril Said (A.J.S.)

## 1. Overview

The firmware is responsible for collecting environmental sensor readings, validating the data, encoding readings into binary packets, managing local storage, and transmitting packets through LoRa. A Python-based simulator was developed during the fall semester to test the packet communication pipeline without physical hardware.

## 2. Firmware State Machine

| State | Description |
|---|---|
| Initialization | Initialize the MCU, sensors, storage and communication interfaces. |
| Wake | Wake the MCU at the scheduled sampling interval. |
| Collect | Obtain readings from the environmental sensors. |
| Validate | Identify missing readings and sensor failures. |
| Encode | Convert readings into the specified 23-byte binary packet. |
| Store | Save the packet locally before transmission. |
| Transmit | Send the packet through LoRa. |
| Acknowledge | Determine whether the packet was successfully acknowledged. |
| Sleep | Enter a low-power state until the next sampling interval. |

## 3. Error Handling

| Failure | Proposed firmware response |
|---|---|
| Missing sensor reading | Store the corresponding reserved value and activate the sensor fault bit. |
| Gateway unavailable | Retain unacknowledged packets in local storage for retransmission. |
| Interrupted flash write | Detect and discard incomplete records during recovery. |
| MCU restart | Recover valid stored records and transmission status. |
| Unsynchronized clock | Set the clock-not-synchronized status bit. |
| Low battery | Set the low-battery status bit. |
| Corrupted serial packet | Reject the frame when its CRC checksum does not match. |

## 4. Packet Communication

The system uses a fixed 23-byte, little-endian binary payload. Sensor measurements are represented using scaled integers to maintain a compact packet size.

For the fall prototype, a proposed 27-byte serial frame was implemented, consisting of a start byte, payload length, 23-byte payload and CRC-16 checksum.

The final serial framing convention must be confirmed with the hardware developer before deployment.

## 5. Fall Semester Implementation

The following software components were developed:

- Binary packet encoder and decoder.
- Reserved-value and status flag handling.
- Clean and messy weather dataset replay.
- Virtual serial communication using a local TCP connection.
- CRC-16 checksum verification.
- Simulated packet loss and corruption.
- Base station ingest interface.
- Automated decoder, encoder and framing tests.

The virtual communication interface allows testing without physical LoRa hardware.

## 6. Winter Semester Implementation

The next semester will focus on transferring the packet logic to the RP2040 firmware, integrating physical sensors, implementing persistent storage and acknowledgments, establishing real LoRa communication, and measuring power consumption.

Physical hardware performance, communication range, power consumption and recovery behaviour will be validated during the winter semester.
