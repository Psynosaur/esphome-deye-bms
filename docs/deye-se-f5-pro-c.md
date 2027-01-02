# Deye SE-F5 Pro-C – Verified CAN Monitoring

## Tested setup

- Battery: Deye SE-F5 Pro-C
- Configuration: 4 batteries (1 master + 3 slaves)
- Inverter: Deye SUN-15K-SG05LP3-EU-SM2
- Controller: ESP32 DevKit
- Firmware: ESPHome 2025.8.0

## Hardware

### PCS CAN – 500 kbps

- M5Stack ATOMIC CAN Base A103
- ESP32 native TWAI controller
- GPIO21: CAN TX
- GPIO22: CAN RX
- Galvanically isolated CAN transceiver
- Passive monitoring (TWAI_MODE_LISTEN_ONLY)

### InterCAN – 250 kbps

- MCP2515 with 8 MHz oscillator
- SPI interface
- GPIO18: SCK
- GPIO19: MISO
- GPIO23: MOSI
- GPIO5: CS
- LISTENONLY mode

Both CAN interfaces operate simultaneously on one ESP32.

## Verified CAN frame IDs

### PCS CAN – Master battery (Pack 1)

| CAN ID | Data |
|---|---|
| 0x110 | MOS status |
| 0x150 | Voltage, current, SOC, SOH |
| 0x200 | Cell voltage and temperature limits |
| 0x250 | MOS temperature, current limits |
| 0x400 | Operating mode, fault level, cycle count |
| 0x550 | Lifetime charged/discharged energy |

### InterCAN – Slave batteries

| Data | Pack 2 | Pack 3 | Pack 4 |
|---|---|---|---|
| Voltage, current, SOC, SOH | 0x151 | 0x152 | 0x153 |
| Cell voltage/temperature limits | 0x201 | 0x202 | 0x203 |
| MOS temperature/current limits | 0x251 | 0x252 | 0x253 |
| Operating status/cycles | 0x401 | 0x402 | 0x403 |
| MOS status | 0x111 | 0x112 | 0x113 |
| Lifetime energy | 0x551 | 0x552 | 0x553 |

## Example: Master battery

Captured PCS CAN frame:

CAN ID: 0x150

Data: 14 02 00 00 11 03 E8 03

Decoded values:

- Voltage: 53.2 V
- Current: 0.0 A
- SOC: 78.5%
- SOH: 100%

Additional observed values:

- Maximum cell voltage: 3.330 V
- Minimum cell voltage: 3.328 V
- MOS temperature: 15°C
- Cycle count: 52

## Important observations

1. Master Pack 1 standard frames were not received
   on the monitored InterCAN connection.

2. The same master frames were successfully
   received on PCS CAN at 500 kbps.

3. Basic monitoring works without wake-up frames.

4. No active MITM is required.

5. ESPHome 2025.8.0 required a local modification
   of esp32_can.cpp to use TWAI_MODE_LISTEN_ONLY.

6. Both CAN channels are configured for passive monitoring.

7. Individual cell-voltage extended frames were not
   activated or tested using the wake-up procedure.

## Verification

Successfully tested with four Deye SE-F5 Pro-C
batteries connected to a Deye hybrid inverter.

All four battery packs report individual data
to Home Assistant.

No BMS faults were reported during the initial test.

Long-term stability and wake-up compatibility
have not yet been verified.

Tested by Viliam Matko, December 2026.

