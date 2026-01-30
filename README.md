# 🤖 Gesture Controlled Robot with Mecanum Wheels

A **gesture-controlled mobile robot** designed for intuitive human–robot interaction using **hand gestures**. The system employs an **ESP32-based wireless transmitter–receiver architecture** and an **MPU6050 accelerometer–gyroscope sensor** to capture user gestures and translate them into **precise omnidirectional motion** using **Mecanum wheels**.

---

## 📌 Project Overview

![Gesture_controlled_Robot](Gesture_controlled_Robot_AI.png)

Traditional robotic control systems rely on joysticks or remote controllers, which can be unintuitive and restrictive. This project introduces a **gesture-based control mechanism** that allows users to control a robot naturally through hand movements.

The system consists of:
- A **transmitter module** that captures gestures using an MPU6050 sensor
- A **receiver module** mounted on the robot that interprets gesture data
- A **Mecanum wheel drive system** enabling omnidirectional movement

Wireless communication between modules ensures real-time responsiveness and smooth maneuverability.

---

## 🎯 Objectives

- Enable intuitive robot control using hand gestures  
- Achieve **omnidirectional movement** using Mecanum wheels  
- Implement reliable **wireless gesture transmission**  
- Design compact and efficient **custom PCBs**  
- Improve maneuverability in constrained environments  

---

## 🧠 Key Features

- ✋ Gesture-based robot control using MPU6050  
- 📡 Wireless communication via ESP32 modules  
- 🛞 Omnidirectional movement with Mecanum wheels  
- ⚡ Real-time response with high gesture accuracy  
- 🔌 Custom PCB design for transmitter and receiver  
- 🧩 Modular embedded system architecture  

---

## ⚙️ System Architecture

**Hand Gestures → MPU6050 Sensor → ESP32 Transmitter → Wireless Link → ESP32 Receiver → Motor Drivers → Mecanum Wheels**

---

## 🧩 Hardware Components

- ESP32 WROOM Development Kit (Transmitter & Receiver)  
- MPU6050 Accelerometer & Gyroscope  
- L298 Motor Driver (x2)  
- L293D Motor Driver IC (x2)  
- BO DC Motors (x4)  
- Mecanum Wheels (x4)  
- AMS1117 5V Voltage Regulator  
- Custom PCBs (Eagle CAD)  
- Power Supply & Connectors  

---

## 💻 Software & Tools Used

- Embedded C / C++  
- ESP32 Development Environment  
- Eagle CAD (PCB Design)  
- Fritzing (Circuit Design)  
- Wireless Communication Protocols  

---

## 🔄 Working Principle

1. User performs hand gestures  
2. MPU6050 captures acceleration and angular data  
3. ESP32 transmitter processes and sends gesture data wirelessly  
4. ESP32 receiver interprets commands  
5. Motor drivers control individual wheel speeds  
6. Mecanum wheels enable smooth omnidirectional movement  

---

## 🧪 Results & Performance

- Accurate gesture recognition using accelerometer + gyroscope data  
- Smooth and precise omnidirectional motion  
- Stable wireless communication  
- Compact and efficient PCB layouts  
- Reliable operation across different environments  

---

## 🚀 Applications

- Assistive robots  
- Service and delivery robots  
- Industrial material handling  
- Research in human–robot interaction  
- Smart mobility platforms  

---

## 🔮 Future Enhancements

- Gesture classification using machine learning  
- Camera-based gesture recognition  
- Mobile app–based control  
- Autonomous navigation integration  
- Cloud-based telemetry and monitoring  

---

## 📜 License

This project is intended for **academic and research purposes**.  
Free to use with proper attribution.

---

⭐ If you find this project useful, consider starring the repository!


