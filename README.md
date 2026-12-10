# Throughput-Efficient Secure LoRa-Based IoV Sensor Monitoring System

This repository documents an M.Tech project implementing a secure, peer-to-peer LoRa communication system for Internet of Vehicles (IoV) telemetry monitoring.

## Project scope

The system uses Raspberry Pi nodes and SX126X LoRa modules to transmit telemetry data. The project evaluates communication efficiency and security overhead, with primary emphasis on useful throughput while monitoring packet delivery and latency.

### Implemented / evaluated configurations

- Baseline LoRa
- AES-128-CBC with HMAC-SHA256
- AES-128-GCM

### Additional mechanisms

- ACK-based packet recovery with timeout-based retransmission
- Sequence-number-based duplicate and replay packet rejection
- RSSI-aware priority scheduling with bounded consecutive grants, compared with FIFO coordination
- USB-based device authorization (where enabled in the project setup)

## Repository contents

- `README.md` — project overview, setup notes, and implementation status
- `system-architecture.md` — documented node roles, packet flow, security, and scheduling
- `experiment-results-template.csv` — blank schema for recording measured results

**Source-code status:** The original Raspberry Pi implementation is not included in this starter package. Add the actual project files from the working `IoV_LoRa_Project` directory. Do not replace hardware-tested code with generated placeholders.

## Hardware and software context

- Raspberry Pi-based three-node communication setup
- SX126X LoRa transceiver modules
- Python 3 on Raspberry Pi OS
- Connected-vehicle telemetry dataset used as the data source when physical sensor readings are unavailable
- Hardware measurements and MATLAB analysis are kept distinct; simulated values must not be presented as hardware measurements

Confirm the exact board/module variants and radio parameters in the final setup documentation before publishing.

## Evaluation metrics

- Useful throughput
- Packet Delivery Ratio (PDR)
- Packet loss
- Round-trip time (RTT) / latency
- RSSI
- Encryption/authentication processing overhead
- Retransmission count and completion time

## Reproducibility and reporting rules

1. Record the exact configuration for each experiment.
2. Keep baseline, CBC + HMAC, and GCM results separate.
3. Label hardware measurements, software-model results, and MATLAB simulations distinctly.
4. Do not claim an experiment passed unless its logs support that result.
5. Do not publish encryption keys, USB authorization secrets, credentials, or private device identifiers.

## Current status

This repository is a documentation starter. Add the original source code, configuration examples with secrets removed, and selected non-sensitive logs before describing it as a complete reproducible implementation.
