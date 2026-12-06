# 💡 Smart Street Light Management System

## 📌 Project Overview

The **Smart Street Light Management System** is an IoT-based project designed to automate street lighting using sensors and smart technology.

The main aim of this project is to reduce electricity consumption, save energy, and improve street light management. The system automatically switches street lights ON and OFF based on surrounding light intensity and human or vehicle movement.

It uses an **ESP32 microcontroller**, LDR sensor, and PIR sensor to control street lights intelligently without requiring manual operation.

## 🎯 Objectives

- To automate street light operations.
- To reduce unnecessary electricity consumption.
- To improve energy efficiency.
- To detect human and vehicle movement.
- To monitor street light conditions.
- To identify street light failures.
- To support smart city development.

## ⚙️ How Does the Project Work?

The system works using two main sensors:

### 1. LDR Sensor (Light Dependent Resistor)

The LDR sensor detects the surrounding light intensity.

- During daytime, sufficient sunlight is detected, so street lights remain OFF.
- During nighttime, when the surrounding light becomes low, the system activates the street lights.

### 2. PIR Sensor (Passive Infrared Sensor)

The PIR sensor detects movement in its surrounding area.

- When a person or vehicle is detected, the street light switches to full brightness.
- When no movement is detected, the light can operate at reduced brightness to save energy.

### 3. ESP32 Microcontroller

ESP32 acts as the main controller of the system.

- Receives information from LDR and PIR sensors.
- Processes sensor data.
- Controls street lights automatically.
- Communicates with the monitoring system through Wi-Fi.

## 🔄 Working Process

1. The LDR sensor continuously monitors environmental light.
2. The ESP32 receives the light intensity information.
3. If sufficient daylight is available, street lights remain OFF.
4. When darkness is detected, street lights turn ON.
5. The PIR sensor detects movement near the street light.
6. If movement is detected, the light operates at full brightness.
7. If no movement is detected, the light operates at reduced brightness.
8. The system can send information to a monitoring dashboard.
9. Fault detection helps identify lights that require maintenance.

## 🛠️ Hardware Requirements

| Component | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| LDR Sensor | Detects light intensity |
| PIR Sensor | Detects human movement |
| LED / Street Light | Lighting output |
| Resistors | Circuit connections |
| Connecting Wires | Hardware connections |
| Power Supply | Provides electrical power |

## 💻 Software Requirements

- Arduino IDE
- Python
- Django Framework
- HTML
- CSS
- JavaScript
- ESP32 Board Support Package

## 🧰 Technologies Used

- **IoT:** Internet of Things
- **ESP32:** Microcontroller
- **Python:** Backend programming
- **Django:** Web application framework
- **HTML & CSS:** Frontend development
- **JavaScript:** Interactive dashboard
- **Wi-Fi:** Communication between ESP32 and monitoring system

## ⭐ Key Features

- Automatic street light control.
- Day and night light detection.
- Motion-based brightness control.
- Reduced electricity consumption.
- IoT-based monitoring.
- Street light fault detection.
- Reduced manual maintenance.
- Smart city integration.

## 🏗️ System Architecture

The project follows this basic architecture:

```text
       LDR SENSOR
            |
            |
       PIR SENSOR
            |
            v
      ESP32 CONTROLLER
            |
            |
       Wi-Fi Connection
            |
            v
       DJANGO BACKEND
            |
            v
       WEB DASHBOARD
            |
            v
    MONITORING AND CONTROL
```

## 📊 Advantages

1. Saves electrical energy.
2. Reduces electricity costs.
3. Minimizes manual operation.
4. Improves street lighting efficiency.
5. Supports automatic operation.
6. Helps identify maintenance requirements.
7. Contributes to smart city development.

## 🔮 Future Enhancements

- GPS-based street light monitoring.
- Mobile application integration.
- AI-based traffic prediction.
- Advanced energy consumption analysis.
- Automatic fault notifications.
- Cloud-based data storage.
- Solar-powered street lighting.

## 📁 Project Structure

```text
Smart_Street_Light_Management_System/
│
├── hardware/
│   ├── esp32_code/
│   └── circuit_diagram/
│
├── backend/
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── screenshots/
│
├── documentation/
│
└── README.md
```

*Note: This is a suggested folder structure. Adjust it according to the actual files in your repository.*

## 🎓 Project Information

**Project Name:** Smart Street Light Management System

**Project Type:** IoT-Based Smart City Project

**Domain:** Internet of Things (IoT)

**Controller:** ESP32

**Sensors:** LDR and PIR

## 👨‍💻 Conclusion

The Smart Street Light Management System provides an intelligent solution for traditional street lighting. By combining IoT technology, ESP32, LDR, and PIR sensors, the system automatically manages street lights according to environmental conditions and movement.

This project helps save energy, reduce electricity costs, and improve street light maintenance. It is a useful step towards developing efficient and sustainable smart cities.

---

**⭐ If you like this project, don't forget to give this repository a star!**
