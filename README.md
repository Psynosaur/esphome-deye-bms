# ESPHome Deye batteries

ESPHome monitoring for Deye low-voltage batteries over two separate CAN buses. PCS CAN provides pack and array summaries and triggers the wake-up transmission. InterCAN provides individual cell voltages after the batteries have been woken.

## Tested hardware

- Wake-frame testing was done on Deye RW-M6.1 and SE-G5.1 Pro batteries.
- The SE-F5 Pro-C has not been verified. Treat the wake-up procedure as experimental on that model.

## Two separate CAN buses

| Bus | Bitrate | Where we connect | Primary data |
| --- | --- | --- | --- |
| PCS CAN | 500 kbps | Master battery PCS port to the inverter | Pack and array summaries, including per-pack voltage, current, SOC and SOH. Also triggers the wake frame. |
| InterCAN | 250 kbps | Master OUT, then each slave IN and OUT in a daisy chain | Wake frame transmission and extended-ID cell-voltage messages for the array |

- Only the master battery uses its PCS port. The slave batteries' PCS ports stay empty.
- The master battery's InterCAN IN port is empty. Its InterCAN OUT goes to Pack 2 IN, and the remaining slaves are daisy chained OUT to IN.
- The whole array's InterCAN traffic can be read at the last slave battery's OUT port. Our MCP2515 is connected there and both transmits the wake frame and receives the resulting cell data.
- PCS CAN carries individual pack summary frames, including the master's data. In our setup this includes `0x150` for Pack 1, `0x151` and later IDs for other packs, plus aggregate frames such as `0x351` and `0x355`.
- InterCAN carries extended cell data. Examples for Pack 1 are `0x02098001` for the high and low cells and `0x04008001` through `0x04038001` for the 16 cell voltages.

## Wake-up frame

After the batteries are power-cycled, PCS data may still be available while the extended cell-voltage messages are missing on InterCAN. We send a wake frame over InterCAN to enable the reporting:

| Field | Value |
| --- | --- |
| CAN ID | `0x18A2FF80`, 29-bit extended |
| DLC | 1 |
| Data | `0x01` |
| Transmit on | InterCAN at 250 kbps, using the MCP2515 |
| Trigger in the example | PCS `0x351` received from the master |

The PCS frame is only the trigger. It is not the transport for the wake frame. The checked-in example receives `0x351` with the ESP32 native CAN controller on PCS, then transmits `0x18A2FF80` through the MCP2515 on InterCAN:

```cpp
std::vector<uint8_t> data{0x01};
id(mcp2515_can)->send_data(0x18A2FF80, true, data);
```

- The MCP2515 must be able to transmit, so disable `LISTENONLY` for the wake. In the checked-in configuration `mode: LISTENONLY` is commented out.
- One transmission per ESP boot was enough in our testing, until the batteries were power-cycled again. A short 1 Hz test is another option.
- In the example the ESP32 receives PCS `0x351` through its native CAN controller and sends the wake once using a `send_flag`. A boot or timer trigger is an alternative if you do not want to decode any PCS traffic.
- `0x18A20080` is associated with the Deye app and is not required.
- Extended background frames such as `0x08020101`, `0x08028001` and `0x0803FF01` may be visible without the cell-voltage broadcasts. Their presence does not mean the cell data is enabled.
- In our setup the wake enables the extended cell-voltage messages on InterCAN. It did not bring the master's standard `0x150` summary frame onto InterCAN. For the master's SOC and other pack summaries, read PCS CAN.

## Recommended wiring

Use two CAN interfaces on the ESP32. Connect the native CAN controller through a transceiver to PCS at 500 kbps, using a passive tap or splitter so inverter communication is maintained. Connect the MCP2515 to InterCAN at 250 kbps at the last battery's OUT port. The MCP2515 transmits the wake frame and receives the cell voltages.

```mermaid
flowchart LR
    subgraph PCSSIDE["PCS network: 500 kbps"]
        direction LR
        INV["Deye inverter"]
        YPC{{"Passive RJ45 splitter or tap<br/>on PCS link at master battery"}}
        MASTER["Master battery: Pack 1<br/>PCS port: connected to inverter<br/>InterCAN IN: empty<br/>InterCAN OUT: to Pack 2 IN"]

        INV <-->|"PCS cable"| YPC
        YPC <-->|"continues to<br/>master PCS port"| MASTER
    end

    subgraph INTERSIDE["InterCAN network: 250 kbps"]
        direction LR
        ICBUS(("InterCAN network<br/>250 kbps"))
        S2["Pack 2<br/>PCS port: empty<br/>InterCAN IN from Pack 1 OUT<br/>InterCAN OUT to Pack 3 IN"]
        S3["Pack 3<br/>PCS port: empty<br/>InterCAN IN from Pack 2 OUT<br/>InterCAN OUT to next pack IN"]
        SLAST["Last slave battery: Pack N<br/>PCS port: empty<br/>InterCAN IN from previous pack OUT<br/>InterCAN OUT to MCP2515"]

        S2 ---|"OUT to next IN"| S3
        S3 ---|"OUT to next IN"| SLAST
    end

    subgraph DBC["Deye Battery CAN ESP32 (deye-pcs-can-bus)"]
        direction LR
        PCSCAN["Native CAN on PCS<br/>500 kbps, receive<br/>handles 0x351"]
        MCP["MCP2515 on InterCAN<br/>250 kbps, NORMAL mode<br/>transmits wake, receives cell data"]

        PCSCAN -.->|"0x351 received:<br/>send wake once"| MCP
    end

    YPC -->|"PCS tap"| PCSCAN
    MASTER ---|"InterCAN OUT to Pack 2 IN"| S2
    SLAST -->|"last battery OUT"| MCP

    MCP -->|"TX wake onto the InterCAN network<br/>from the last battery OUT at 250 kbps<br/>0x18A2FF80, 29-bit extended<br/>DLC 1, data 0x01"| ICBUS
```

Solid lines are physical CAN connections. The dotted arrow from `PCSCAN` to `MCP` is the PCS trigger. The arrow from the MCP2515 into the InterCAN network is the wake frame transmitted at the last battery's OUT port. CAN broadcasts this frame to every node on InterCAN; it is not addressed to the master. After the packs receive the wake, the extended cell frames return on the same InterCAN bus and are received by the MCP2515.

### Note on our live installation

Our live system also runs an active MitM inline on PCS between the master BMS and the inverter, with a passive splitter downstream on the inverter side. A separate `Deye Battery CAN` ESP receives all forwarded BMS frames from that downstream tap using its native CAN controller. Its MCP2515 is on the last battery's OUT port. PCS `0x351` reaching the ESP triggers the MCP2515 wake transmission on InterCAN. The active MitM is not required for basic monitoring and lives in a separate project.

## Home Assistant entities

![entities](https://i.imgur.com/LPiuXJV.png)

- 142 entities for Pack 1 and 59 for each additional pack.
- CAN ID `0x110` was only partially integrated. Bytes 0 to 6 were skipped, which is another 56 entities per pack.

## Connection diagrams

Reference photos from our installation:

### Main battery: PCS port and Y-splitter

The main battery's InterCAN IN port is empty, its InterCAN OUT port connects to Pack 2 IN, and its PCS port connects to the 500 kbps Y-splitter.

![Main battery with an empty InterCAN IN port, InterCAN OUT connected to Pack 2, and PCS connected to the Y-splitter](images/master-pcs-y-splitter.png)

Additional connection diagrams are available on the [project wiki](https://github.com/Psynosaur/esphome-deye-bms/wiki#connection-diagram).

### Supplementary battery: InterCAN ESP on OUT

The supplementary battery's IN port connects to the previous battery's OUT port. Our 250 kbps InterCAN ESP is connected to this supplementary's OUT port.

![Supplementary battery with the 250 kbps InterCAN ESP connected to its OUT port](images/slave-intercan-esp-at-out.png)


## Thanks

- [Adminius](https://github.com/Adminius/esphome-yaml-collection/blob/main/deye_rw-m6.1.yaml) for the work on PCS.
