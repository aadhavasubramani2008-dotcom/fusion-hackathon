# 🚗 Smart Parking System Using Arduino Uno

## 📌 Project Overview

The **Smart Parking System** is an Arduino-based hardware project designed to automate vehicle entry and exit monitoring in a parking area.

The system uses two ultrasonic sensors to detect vehicles entering and leaving the parking area. A servo motor controls the parking gate, while an LCD display shows the number of available parking slots in real time.

This project helps reduce manual parking management and provides a simple, efficient parking monitoring solution.

## 🎯 Objectives

- Automatically detect vehicles entering and exiting.
- Count the number of occupied parking slots.
- Display available parking slots on an LCD.
- Automatically control the parking gate using a servo motor.
- Prevent vehicle entry when the parking area is full.

## 🛠️ Components Required

| S.No | Component | Quantity |
|---|---|---|
| 1 | Arduino Uno | 1 |
| 2 | Ultrasonic Sensor (HC-SR04) | 2 |
| 3 | Servo Motor (SG90) | 1 |
| 4 | 16×2 LCD with I2C | 1 |
| 5 | Jumper Wires | As required |
| 6 | Breadboard | 1 |
| 7 | 5V Power Supply | 1 |

## ⚙️ Working Principle

1. The entry ultrasonic sensor detects an incoming vehicle.
2. Arduino checks whether parking slots are available.
3. If a slot is available, the servo motor opens the entrance gate.
4. The available parking slot count decreases by one.
5. When a vehicle leaves, the exit ultrasonic sensor detects it.
6. Arduino increases the available slot count by one.
7. The LCD continuously displays the available parking slots.

## 🔌 Pin Connections

| Component | Arduino Uno Pin |
|---|---|
| Entry Sensor TRIG | D2 |
| Entry Sensor ECHO | D3 |
| Exit Sensor TRIG | D4 |
| Exit Sensor ECHO | D5 |
| Servo Signal | D6 |
| LCD SDA | A4 |
| LCD SCL | A5 |
| VCC | 5V |
| GND | GND |

## 💻 Software Requirements

- Arduino IDE
- Arduino Uno board
- LiquidCrystal_I2C Library
- Servo Library

## 📊 System Features

- Automatic vehicle detection
- Separate entry and exit monitoring
- Real-time parking slot counting
- Automatic gate control
- LCD-based slot availability display
- Parking-full notification

## 🖥️ Sample Output

```text
Smart Parking
Available: 4/4
```

After one vehicle enters:

```text
Smart Parking
Available: 3/4
```

When all parking slots are occupied:

```text
Parking FULL
```

## 🚀 Future Enhancements

- Add IoT connectivity for remote parking monitoring.
- Develop a mobile application to check slot availability.
- Integrate RFID-based vehicle identification.
- Add individual parking slot detection.
- Implement online parking reservation.

## 🎓 Applications

- Shopping malls
- Colleges and universities
- Hospitals
- Office buildings
- Public parking areas

## 👨‍💻 Project Team

**Team Members**

1. PANDIYAN K – 26AM068
2. KATEHWE STANLEY K – 26AM129
3. MULEYA REVINAGE – 26AM130
4. Aadhava.S – 26CS001
5. Jaikamal.S – 26CS158

**Faculty Coordinator:** Ms. Priyanka Menon

## 🏁 Conclusion

The Smart Parking System provides an automated approach to parking management using Arduino Uno, ultrasonic sensors, a servo motor, and an LCD display. It demonstrates how embedded systems can improve parking efficiency, vehicle monitoring, and automation.

---

⭐ **If you find this project useful, consider giving this repository a star!**

**Technologies:** Arduino C/C++ | Embedded Systems | Ultrasonic Sensors | Servo Motor | LCD Display
