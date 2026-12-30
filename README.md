# Li-Ion Battery Voltage Level Indicator (BC547)
 
An ultra-low-cost (~₹10), discrete analog 3.7V Lithium-Ion battery voltage level indicator built using a single BC547 NPN transistor, a 1N4007 diode, resistors, and dual status LEDs—no microcontroller, ADC, or programming required.

---

## Features

* **Zero Microcontroller / Pure Analog:** Works entirely with basic discrete components.
* **Ultra-Low Cost:** Total build cost is around **₹10**.
* **Compact Perfboard Build:** Small footprint, easy to integrate into DIY 3.7V battery packs or portable projects.
* **Clear Visual Indication:** Dual 3mm LEDs (Green & Red) show full, mid, and low voltage states at a glance.

--- 
## Youtube Making Video Tutorial link: 
"https://youtube.com/shorts/PfnZ4g8Mmi4?si=56VSyHlfM9KRAzMO"



## Circuit Diagram

![Circuit Diagram](BC547_Based_Lithium_ion_Battery_Voltage_Indicator_Circuit_Diagram.jpeg)

---

## Project Gallery

### Front View (Perspective)
![Front View 1](BC547_Based_Lithium_ion_Battery_Voltage_Indicator_Frontview1.jpeg)

### Front View (Top)
![Front View 2](BC547_Based_Lithium_ion_Battery_Voltage_Indicator_Frontview2.jpeg)

### Back View (Soldering)
![Back View](BC547_Based_Lithium_ion_Battery_Voltage_Indicator_BackView.jpeg)

---

## How It Works

The circuit uses the voltage-drop characteristics of the **1N4007 diode**, the LEDs, and the switching threshold of the **BC547 NPN transistor** to sense the voltage of a 3.7V Li-Ion battery:

| Battery State | LED Status | Indication |
| :--- | :--- | :--- |
| **High / Full Charge** | 🟢 Green LED ON | Battery is charged and ready to use. |
| **Medium Voltage** | 🟢🔴 Both LEDs glow equally | Battery is at mid-voltage level. |
| **Low Charge** | 🔴 Red LED ON | Battery voltage is low and needs recharging. |

* **When the battery is full:** The voltage is high enough to forward-bias the transistor base-emitter junction through the resistors, biasing the circuit so the **Green LED** glows brightly.
* **As the voltage drops to mid-level:** Current splits between the two branches, causing **both the Green and Red LEDs** to glow at roughly equal intensity.
* **When the battery is low:** The voltage falls below the threshold needed to keep the Green path dominant, allowing the **Red LED** to indicate a low battery state.

---

## Components List & Cost Breakdown

| # | Component | Specification | Qty | Approx. Cost (INR) |
| :-: | :--- | :--- | :-: | :-: |
| 1 | NPN Transistor | BC547 | 1 | ₹3 |
| 2 | Resistor | 1kΩ, 0.25W | 2 | ₹2 |
| 3 | Resistor | 220Ω, 0.25W | 1 | ₹1 |
| 4 | LEDs | 3mm Red & 3mm Green (3V) | 1 pair | ₹2 |
| 5 | Diode | 1N4007 | 1 | ₹1 |
| 6 | Connecting Wires | Single-core / Jumper wire | — | ₹1 |
| | **Total** | | | **₹10** |

---

## Notes

* Built on a small general-purpose perfboard with point-to-point soldering.
* Designed specifically for a single-cell **3.7V Li-Ion battery** (nominal).

---

**Author:** Srijan Das  
B.Tech ECE, Academy of Technology
