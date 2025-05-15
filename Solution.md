## System Overview

The system will consist of a sensor node, a base node, and a PC/dashboard node. The sensor and base node will be C based Zephyr platforms, whilst the PC will use python.

| Sensor Node | nRF52840DK |
| --- | --- |
| Base Node | Disco-L475-IOT01A |
| Dashboard | TagoIO |

Block Diagram

<img width="413" alt="image" src="https://github.com/user-attachments/assets/6e38a748-f16c-4a03-809b-a09fda641d92" />

Code Flowchart

<img width="491" alt="image" src="https://github.com/user-attachments/assets/bea4129d-154f-4fb5-9ae1-479c1341f978" />


## Sensor Integration & Wireless Network

### Sensor Node to Base Node: iBeacon Packet over BTLE

Data rate: on command/button press

**Transmission 1: Dimensions**

UUID = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF

Major: Length and Width (2 Bytes each)

Minor: Weight (1 Byte)

0x4c, 0x00, /\* Apple \*/  
0x02, 0x15, /\* iBeacon \*/  
0xFF, 0xFF, 0xFF, 0xFF, /\* UUID\[15..12\] \*/  
0xFF, 0xFF, /\* UUID\[11..10\] \*/  
0xFF, 0xFF, /\* UUID\[9..8\] \*/  
0xFF, 0xFF, /\* UUID\[7..6\] \*/  
0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, /\* UUID\[5..0\] \*/  
0x??, 0x??, /\* Major \*/ // Length, Width  
0x??, 0x00, /\* Minor \*/ // Weight  
IBEACON_RSSI) /\* Calibrated RSSI @ 1m \*/

**Transmission 2: Colour**

RGB Colour: 24 Bits (8 each)

Major: R, G

Minor: B

0x4c, 0x00, /\* Apple \*/  
0x02, 0x15, /\* iBeacon \*/  
0xFF, 0xFF, 0xFF, 0xFF, /\* UUID\[15..12\] \*/  
0xFF, 0xFF, /\* UUID\[11..10\] \*/  
0xFF, 0xFF, /\* UUID\[9..8\] \*/  
0xFF, 0xFF, /\* UUID\[7..6\] \*/  
0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, /\* UUID\[5..0\] \*/  
0x??, 0x??, /\* Major \*/ // R, G  
0x??, 0x00, /\* Minor \*/ // B  
IBEACON_RSSI) /\* Calibrated RSSI @ 1m \*/

### Base Node to PC/Dashboard: Wired Serial

{“category”: &lt;product num/defective&gt;,

“dimensions”: \[&lt;length&gt;, &lt;width&gt;\],

“mass”: &lt;mass&gt;,

“colour”: &lt;colour&gt;}

## Dashboard

**Trigger Function**

A trigger function will be used to alert the user when either defects become too large or too many small defects occur.

A = aP + bD

Where a and b are constant coefficients, is are the percentage of products which are defective, and D is the average magnitude of the defects.

With T being set to a desired value, when A > T, the function will trigger a maintenance warning for a specific machine. This way, both large defects and frequent defects will trigger a warning.

## DIKW

**Operating scenario: measuring production line attributes to ensue defects are minimised and maintenance performed on time.**

W: Pre-emptive suggestion of maintenance based on trends

K: Products attributes over time and suggested maintenance

D: Raw Data from sensors. Mass, dimensions, colour, timestamp,

I: Dimensions of products and attribute tolerances

## Equipment

Sensor Node

- Ultrasonic Sensor x 2
- Colour Sensor x 1
- M5 Stack Load Cell x 1
- nRF52840DK
- Sensor holding apparatus

Base Node

- Disco-L475-IOT01A

PC Node

- TagIO dashboard