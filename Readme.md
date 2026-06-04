# 🔐 Smart Intruder Detection System

## 📌 Project Overview
The Smart Intruder Detection System is an Arduino UNO-based security project that uses a PIR Motion Sensor to detect human movement. When motion is detected, the system activates a Red LED and Buzzer to provide an immediate alert. In normal conditions, a Green LED remains ON, indicating that the area is secure. This project demonstrates the implementation of a simple and effective motion-based security system using embedded technology.

## 🛠 Components Used
- Arduino UNO
- PIR Motion Sensor
- Red LED
- Green LED
- Piezo Buzzer
- 220Ω Resistors
- Breadboard
- Jumper Wires

## ⚙️ Working Principle
- The PIR sensor continuously monitors the surroundings for motion.
- If no motion is detected:
  - Green LED turns ON
  - Red LED remains OFF
  - Buzzer remains OFF
- If motion is detected:
  - Green LED turns OFF
  - Red LED turns ON
  - Buzzer turns ON
  - Intruder alert is generated

## 🔌 Connections
- PIR Sensor VCC → Arduino 5V
- PIR Sensor GND → Arduino GND
- PIR Sensor OUT → Arduino D2
- Green LED (+) → Arduino D3
- Red LED (+) → Arduino D4
- Buzzer (+) → Arduino D5
- All LED negative terminals and Buzzer (-) → GND through appropriate connections

## 🚀 Features
- Real-Time Motion Detection
- Instant Audio Alert
- Visual Alert Indication
- Low-Cost Security Solution
- Easy to Build and Understand
- Arduino-Based Implementation

## 🌍 Applications
- Home Security Systems
- Office Security Monitoring
- Restricted Area Protection
- Warehouse Surveillance
- Smart Building Security
- Laboratory Monitoring

## ✅ Advantages
- Simple Circuit Design
- Low Power Consumption
- Fast Detection Response
- Cost Effective
- Beginner Friendly
- Easy to Upgrade

## 📈 Future Enhancements
- GSM SMS Alerts
- IoT-Based Monitoring
- Mobile App Notifications
- Camera Integration
- Smart Door Lock Control
- Cloud Data Logging

## 👨‍💻 Author
**Manas Varanasi**

### 🚀 45 Days Project Challenge
**Day 07 of 45 - Smart Intruder Detection System**

*"One Project a Day, Building a Better Tomorrow!"*