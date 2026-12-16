# ESP32-Based 4-Floor Smart Elevator Prototype

An embedded hardware-software prototype of a 4-floor elevator control system developed on an **ESP32** microcontroller (Logic Design - MTE 293 course project at Kadir Has University).

## Features
* **4-Floor Call Control:** Ground (`0`), 1st (`1`), 2nd (`2`), and 3rd (`3`) floor pushbuttons (`INPUT_PULLUP`).
* **Asymmetric Travel Timing:** `2800 ms`/floor upward and `1900 ms`/floor downward using `millis()`.
* **Indicators:** Common-cathode 7-segment floor display (`0`–`3`) and Up (Blue) / Down (Yellow) direction LEDs.
* **Voice Announcements:** Plays `0001.mp3` – `0004.mp3` via **DFPlayer Mini** (`UART2`).
* **Safety Interlocks:** Stops the motor and turns on the red Alarm LED (`GPIO 12`) when the **TCRT5000** door sensor detects an obstacle (`LOW`) or the **FSR** overload sensor reaches `ADC >= 1000`.

## Pinout Configuration

| Subsystem | Pin / Signal | ESP32 GPIO |
| :--- | :--- | :---: |
| **Floor Buttons (`0`–`3`)** | Ground, 1st, 2nd, 3rd | `13, 14, 27, 32` |
| **7-Segment Display** | `a, b, c, d, e, f, g` | `16, 17, 18, 21, 4, 5, 15` |
| **Direction LEDs** | Up (Blue) / Down (Yellow) | `19` / `22` |
| **L298N Motor Driver** | `IN1` (Up) / `IN2` (Down) | `25` / `26` |
| **DFPlayer Mini** | ESP32 `RX` / `TX` | `23` / `33` (`330 Ω` on MP3 TX) |
| **TCRT5000 Door Sensor** | `DO` | `34` |
| **FSR Overload Sensor** | `AO` (`10 kΩ` pull-down) | `35` |
| **Alarm LED** | Red LED | `12` |

## Prototype Demo & Media

### Demonstration Video
<video src="https://github.com/osmankocubaba/esp32-4-floor-elevator/raw/main/4th%20floor%20elevator.mp4" controls width="100%"></video>

*(If the embedded player does not load in your browser, you can [download or view the demo video directly here](4th%20floor%20elevator.mp4).)*

---

### Hardware & Prototype Gallery

| View 1 | View 2 |
| :---: | :---: |
| ![Prototype View 1](71aed551-da71-4d87-8b1b-dcc5887428a6.jpg) | ![Prototype View 2](836974de-9296-42b8-9a3a-872425566b06.jpg) |

| View 3 | View 4 |
| :---: | :---: |
| ![Prototype View 3](a65509cf-73dd-4427-9cb4-6212f0998b60.jpg) | ![Prototype View 4](b08ec626-4d51-4c54-98c1-fb0ca586e298.jpg) |

| View 5 |
| :---: |
| ![Prototype View 5](e72c14d2-a637-4206-ab8e-a086d59ca041.jpg) |

## Acknowledgments
* Developed by **Osman Koçubaba** as part of Electrical and Electronics Engineering undergraduate coursework.
* Generative AI tools were used to assist with code structuring, debugging, and documentation.
