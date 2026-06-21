# 18W Hybrid Type-C Hub (PD Pass-Through + OTG)

A budget-friendly, open-source hardware design for a custom USB Type-C hub that supports simultaneous 18W Power Delivery (PD) charging and USB 2.0 Host (OTG) mode. 

Designed specifically to solve the "VBUS Collision" issue on Android devices, this board isolates the high-voltage charging path from the delicate 5V peripheral data path.

## ⚠️ Core Problem Solved
Standard Android devices often reject simultaneous OTG and charging because standard hardware triggers tell the phone to *output* 5V while the wall charger is simultaneously trying to *push* 5V/9V in. 

This design uses an active PD coprocessor to properly negotiate a Power Role Swap, allowing the phone to act as the Data Host while sinking up to 18W of charging power safely.

## 🛠 Hardware Architecture

The board is divided into two strict power zones to prevent high-voltage damage to downstream peripherals:

1. **The Charging Highway (Variable 5V/9V):**
   * **LDR6023SS:** Acts as the Type-C PD negotiator. It detects the wall charger, communicates with the phone, and negotiates an 18W profile.
   * **AO4407A Dual P-Channel MOSFETs:** Act as the gatekeeper. Controlled by the LDR6023, these back-to-back MOSFETs prevent voltage from flowing until the handshake is complete, protecting the phone from hot-plug spikes.

2. **The Peripheral Island (Isolated 5V):**
   * **SY8120B Buck Converter:** Taps into the high-voltage charging line and steps it down to a rock-solid, safe 5V rail.
   * **FE1.1s USB 2.0 Hub Controller:** Powered entirely by the isolated 5V rail. It splits the upstream data connection into 3 downstream USB-A ports for peripherals (mice, keyboards, flash drives) without ever being exposed to the 9V PD voltage.

## 📝 Bill of Materials (Key ICs)
* **Hub Controller:** FE1.1s (SSOP-28)
* **PD Controller:** Legend Digital LDR6023SS (SSOP-16)
* **Buck Converter:** SY8120B (SOT-23-6)
* **Power Gates:** 2x AO4407A P-Channel MOSFETs (SO-8)


