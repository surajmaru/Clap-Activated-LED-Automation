# Clap Controlled Light with Arduino

This project demonstrates how to control a 12V light using simple claps. It uses an **Arduino Uno**, an **HW-48S sound sensor**, and a **5V relay module** to switch the light ON and OFF.

## Features

* Detects claps using the HW-48S sound sensor.
* Toggles a relay to switch a 12V light ON or OFF.
* Simple, beginner-friendly Arduino project.
* Can be extended to work with fans, lamps, or any low-power AC/DC appliances (with the right relay).

## Components Used

* Arduino Uno
* HW-48S Sound Sensor (AO, DO, GND, +)
* 5V Relay Module
* 12V Light Bulb / LED
* 12V Power Supply
* Jumper Wires & Breadboard

## Circuit Connection

* HW-48S `+` → Arduino 5V

* HW-48S `G` → Arduino GND

* HW-48S `DO` → Arduino D2

* Relay `VCC` → Arduino 5V

* Relay `GND` → Arduino GND

* Relay `IN` → Arduino D7

**Relay Output (to control light):**

* COM → 12V Power Supply (+)
* NO → Light (+) terminal
* Light (–) → Power Supply (–)

## How It Works

1. Clap sound is detected by the HW-48S sensor.
2. Arduino reads the digital output and toggles the relay.
3. Relay switches the 12V circuit ON/OFF, controlling the light.

## Future Ideas

* Use double clap detection to avoid false triggers.
* Add an IR remote or Bluetooth control.
* Replace light with fan, pump, or other appliances.

---

Made with ❤️ using Arduino.
