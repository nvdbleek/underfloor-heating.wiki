# 🏠 Home Assistant – Underfloor Heating Control System

Welcome to the documentation for the **DIY Underfloor Heating Control System**, powered by **Home Assistant** and two **ESP32 8-Channel Relay Modules (WiFi + Bluetooth BLE)**.  
This project automates zone-based underfloor heating for efficient comfort, flexible scheduling, and smart home integration — without relying on proprietary control units.

---

## 🌡️ Overview

This setup controls the **actuators (valves)** of your underfloor heating manifold and hopefully in the next phase also coordinates **heating/cooling demand** signals to your **heat pump**.  
It uses two ESP32-based 8-relay boards (total of 16 relays) to manage multiple heating zones throughout the house.

Each zone has:
- A **DS18B20 temperature sensor** (room or floor sensor)
- A **thermostat entity** in Home Assistant
- One or more **valve actuators** connected via relay channels

---

## ⚙️ System Components

| Component | Description |
|------------|--------------|
| **Home Assistant** | Central automation hub managing temperature logic, scheduling, and mode (heating/cooling). |
| **ESP32 8-Channel Relay Boards** | Two boards controlling up to 16 thermal actuators. WiFi connection to Home Assistant via ESPHome. |
| **DS18B20 Sensors** | Digital temperature sensors for accurate room/floor measurement (1-Wire). |
| **Power Supply (5V / 2–3A)** | Powers the relay boards and ESP32s. |
| **2 × 24 VAC Power Supplies / Transformers** | Provide low-voltage AC power for the underfloor heating actuators. |
| **Housing** | Enclosure for both relay modules and wiring (non-DIN-rail plastic case). |

---

## 🧠 Control Logic

The control logic runs inside **Home Assistant**, using **ESPHome** for local relay/sensor integration.

1. **Temperature measurement** from DS18B20 sensors  
2. **Zone thermostat control** – Each thermostat decides whether heating (or cooling) is needed  
3. **Relay control** – ESP32 modules open/close the corresponding valves  
4. **Heat pump control (future):**  
   - If one or more zones require heat → **“Heating demand”** relay is activated  
   - If cooling mode is active → **“Cooling demand”** relay is used instead  
   - Optional hysteresis and minimum runtime rules avoid frequent toggling  

---

## 🔗 Integration with Home Assistant

All ESP32 relay boards are configured using **ESPHome** and discovered automatically by Home Assistant.

Each ESP board exposes:
- `switch.relay_1` → Zone 1 valve  
- `switch.relay_2` → Zone 2 valve  
- …  
- `binary_sensor.online` → Status indicator  
- `sensor.<zone>_temperature` → DS18B20 readings  

Typical Home Assistant automations:
- Link thermostats to relay switches  
- Define climate entities for each zone  
- Add dashboard cards to monitor room temperatures, relay status, and heat pump demand  

---

## 🛠️ Enclosure & Installation

Both ESP32 relay modules are mounted inside a **ventilated plastic enclosure**, with:
- Power supply mounted inside  
- Cable glands for sensor and actuator wiring  
- Wall-mounting holes or brackets  

⚠️ **Tip:** Avoid DIN-rail boxes if you prefer easier access to ESP32 USB ports for flashing/debugging.

---

## 🧾 Documentation Sections

- [Hardware Setup](./Hardware.md) — Wiring diagrams, power supply, and relay connections  
- [ESPHome Configuration](./ESPHome_Config.md) — YAML templates for ESP32 boards  
- [Home Assistant Automations](./Automations.md) — Heating and cooling logic examples  
- [Troubleshooting](./Troubleshooting.md) — Common issues and fixes  
- [Future Enhancements](./Future.md) — MQTT mode, predictive heating, PID control  

---

## 🚀 Features Summary

✅ 16 controllable heating zones  
✅ Integration with Home Assistant thermostats  
✅ WiFi-based (ESPHome) local control  
✅ Optional cooling mode via heat pump relay  
✅ Open-source, modular, and expandable  

---
