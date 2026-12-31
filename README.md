# 🌱 SPRINKLE-X Automation

### Smart Agriculture Monitoring and Automated Irrigation System

## 📌 Project Overview

SPRINKLE-X is an IoT-based smart agriculture project designed to improve farming efficiency through automated irrigation, environmental monitoring, and crop disease detection.

The system uses sensors to monitor soil moisture, soil fertility, and humidity. Based on environmental conditions, the sprinkler system can automatically control water supply to the agricultural field.

The project also explores drone-based image processing to identify crop diseases at an early stage.

## 🎯 Objectives

- Monitor soil moisture and environmental conditions in real time.
- Automate irrigation based on soil moisture levels.
- Reduce unnecessary water usage.
- Monitor agricultural fields remotely.
- Explore early crop disease detection using image processing.
- Support smart and sustainable agriculture.

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| Soil Moisture Sensor | Measures soil moisture |
| Soil Fertility Sensor | Monitors soil fertility |
| Humidity Sensor | Measures air humidity |
| DC Motor | Sprinkler height adjustment |
| Relay Module | Controls sprinkler operation |
| 16×2 LCD | Displays sensor information |
| Camera Drone | Captures crop images |

## 💻 Software and Technologies

- Embedded C / C++
- Arduino IDE
- ESP32
- Flutter
- MQTT Protocol
- Cloud Communication
- OpenCV
- Image Processing

## ⚙️ Working Principle

1. The soil moisture sensor measures the moisture level in the soil.
2. The humidity sensor monitors the surrounding air humidity.
3. The ESP32 collects and processes the sensor readings.
4. Based on the configured soil moisture threshold, the sprinkler is automatically switched ON or OFF through a relay module.
5. Sensor information can be transmitted using MQTT for remote monitoring.
6. Drone images can be used for crop monitoring and disease detection using image processing.

## 🔄 System Architecture

```text
       Soil Moisture Sensor
                |
       Soil Fertility Sensor
                |
         Humidity Sensor
                |
                v
             ESP32
                |
        Sensor Processing
                |
        +-------+-------+
        |               |
        v               v
   Relay Module      MQTT / Cloud
        |               |
        v               v
    Sprinkler       Mobile App
```

## 🚀 Project Implementation

### Phase 1: Monitoring System

- Developed a prototype using agricultural sensors.
- Integrated sensors with the ESP32 controller.
- Implemented sensor monitoring.
- Developed automatic sprinkler control.
- Explored mobile-based crop monitoring.

### Phase 2: Image Processing

- Collected datasets of healthy and defective crop leaves.
- Explored drone-based crop image collection.
- Implemented crop disease detection using OpenCV.
- Refined the image-processing implementation.

## 📂 Repository Structure

```text
SPRINKLE-X-Automation/
│
├── firmware/
│   └── SprinkleX/
│       ├── SprinkleX.ino
│       └── config.h
│
├── docs/
│   └── wiring-and-testing.md
│
├── README.md
│
└── .gitignore
```

## 🌟 Key Features

- Automated irrigation system
- Real-time sensor monitoring
- ESP32-based embedded control
- MQTT communication support
- Remote agricultural monitoring concept
- Drone-based crop monitoring concept
- Crop disease detection using OpenCV

## 🔮 Future Enhancements

- Develop a complete mobile application.
- Integrate advanced cloud monitoring.
- Improve crop disease detection accuracy.
- Add additional environmental sensors.
- Implement advanced irrigation scheduling.
- Integrate AI-based crop health analysis.

## 👨‍💻 Project Team

- Nirmal Kumar M
- M. Mohanraj
- G. Mukesh

**Project Guide:** Dr. T. Ruba, ASP/ECE

**Department:** Electronics and Communication Engineering

## 📌 Project Domain

Embedded Systems | Internet of Things (IoT) | Smart Agriculture | Automation | Image Processing

## 📄 License

This project is intended for educational and research purposes. Add an appropriate open-source license after confirming ownership and publication permissions.

---

**SPRINKLE-X – Smart Technology for Smart Agriculture 🌱**
