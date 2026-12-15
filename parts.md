# G4 Automotive Dev Board — Rev A parts (fresh start, Dec 2026)

Rule: every part must be stocked in India. A part is chosen once it does its one job, is in stock, and is hand-solderable. Max 15 minutes per part decision.

## Block diagram

```
12V in (screw terminal) -> SS210 (reverse polarity) -> SMBJ33A to GND -> 100uF/100V -> XL7015 buck -> 5V
5V -> TJA1051 VCC
5V -> SS34 --+
USB VBUS -> SS34 --+-> 5V_SYS -> AMS1117-3.3 -> 3V3 -> MCU, TJA1051 VIO
```
On USB power alone: MCU runs, CAN transceiver unpowered (TJA1051 is passive on the bus when off). Full function needs 12V in.

## Parts

| Function | Part | Indian source seen (Dec 2026) |
|---|---|---|
| MCU | STM32G431CBT6 (LQFP48) | Evelta ~Rs 275 |
| CAN transceiver | TJA1051T/3/1J (SO-8) | Lion Circuits parts ~Rs 115 |
| CAN ESD | PESD2CAN,215 (SOT-23) | Lion Circuits parts ~Rs 32 |
| Buck 12V->5V | XL7015E1 (TO-252-5), 5-80V in, 0.8A, 150 kHz | Hubtronics ~Rs 58, DNA Tech |
| Buck catch diode + reverse diode | SS210 (100V 2A) | commodity |
| ORing diodes | SS34 x2 | commodity |
| Input TVS | SMBJ33A (VBR min 36.7V, VC 53.3V) | commodity |
| 3.3V LDO | AMS1117-3.3 (SOT-223) | commodity |
| USB-C | 16-pin SMD receptacle | Evelta ~Rs 8 |
| USB ESD | USBLC6-2SC6 | Evelta ~Rs 14 |
| HSE | 8 MHz crystal | commodity |
| Vehicle connector | 4-pin 5.08 mm screw terminal (12V, GND, CANH, CANL) | commodity |
| SWD | 1x5 2.54 mm header (3V3, SWDIO, SWCLK, NRST, GND) | commodity |

## Pin plan (STM32G431CBT6)
- USB: PA11/PA12
- FDCAN1: PB8 (RX) / PB9 (TX). PB8 is shared with BOOT0: program option bytes once over SWD (nSWBOOT0=0, nBOOT0=1) so the chip always boots from flash.
- HSE: PF0/PF1. SWD: PA13/PA14. Spare GPIO to headers.

## Board
2-layer, bottom layer solid ground pour. 4-layer/stackup work is v2.

## Deliberately dropped from earlier plans
Requirement IDs, ADRs, G474 (not stocked in India at LQFP48), LMR38010/SM8S (import only), crank survival, CAN FD rate target, locking connector.