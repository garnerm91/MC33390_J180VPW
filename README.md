# MC33390 J1850VPW Module
This module uses the MC33390 Class B Serial Transceiver from Freescale. This IC is obsolete, but you can easily find it on old GM clusters to salvage or from overseas grey-market vendors. This will work with most 5v logic microcontrollers. For the microcontroller, it performs the same as my standalone J1850VPW transceiver. https://github.com/garnerm91/J1850VPW-Transceiver. If you want to develop something new around the design, I would recommend using that as your reference; it uses no obsolete parts. 

## Schematic
It's the PDF labeled MC33390.PDF

## Gerbers
REVA.zip has them in it. This project is sponsored by PCBWay! Whether you need prototype PCBs or full assembly, PCBWay delivers high quality at a great price. Check them out at https://www.pcbway.com/


## Code
This project works with it: https://github.com/garnerm91/Arduino_J1850VPW

## Pin Out
J1
| Pin | Name | Type | Description |
| :---: | :--- | :--- | :--- |
| **1** | GND | Power | Ground |
| **2** | RX_DATA | Output | J1850 Received Data Line (To Host MCU) |
| **3** | NC | — | No Connection |
| **4** | NC | — | No Connection |
| **5** | SLEEP | Input | Sleep Control Signal (Active Low / Pull-down) |
| **6** | 4xMODE | Input | 4x Speed Mode Select Signal |
| **7** | TX_DATA | Input | J1850 Transmit Data Line (From Host MCU) |
| **8** | +12V | Power | 12V Supply output if Jumper is set |
| **9** | +5V | Power | +5V Power Input |

J2/J3
| Pin | Name | Description |
| :---: | :--- | :--- |
| **1** | GND | Signal / Chassis Ground |
| **2** | BUS | J1850 Bus Line |

## Where to find the IC?
GM used these a lot. GM marked the MC33390 as "56585":
* 03-07 GM Instrument Clusters
* 2004 and newer Trailblazer Clusters
* Some GM Radios
