# Neuro Helmet & Neuro Band for Paralyzed Patients

## Overview

The **Neuro Helmet & Neuro Band** system is designed to assist paralyzed patients during recovery by improving safety, monitoring health conditions, and helping caretakers track patient activity in real time.

The project uses IoT technology with ESP32 and multiple sensors to monitor movement, detect falls, measure heart rate, and provide obstacle detection assistance.

---

# Features

## Neuro Stick

The Neuro Stick helps patients detect nearby obstacles while walking.

### Components Used

* ESP32 Microcontroller
* Ultrasonic Sensor
* Buzzer
* Push Button

### Working

* The ultrasonic sensor continuously detects nearby objects.
* When an obstacle is detected and the push button is pressed, the buzzer alerts the patient.
* ESP32 processes sensor data and controls the alert system.

---

## Neuro Band

The Neuro Band monitors patient movements and health conditions.

### Components Used

* ESP32 Microcontroller
* Flex Sensors
* MPU6050 Accelerometer & Gyroscope
* Pulse Sensor

### Features

* Detects finger movement using flex sensors.
* Detects hand movement and fall conditions using MPU6050.
* Monitors heart rate continuously using pulse sensor.
* Sends alerts and health data to caretaker/doctor through app.
* Stores patient data in Firebase Cloud.

---

# Hardware Connections

## Neuro Stick Connections

### Ultrasonic Sensor

| Ultrasonic Pin | ESP32 Pin |
| -------------- | --------- |
| Trig           | GPIO 5    |
| Echo           | GPIO 18   |
| VCC            | 3.3V      |
| GND            | GND       |

### Buzzer

| Buzzer Pin | ESP32 Pin |
| ---------- | --------- |
| Positive   | GPIO 9    |
| Negative   | GND       |


## Neuro Band Connections

### Flex Sensors

| Finger | GPIO Pin |
| ------ | -------- |
| Index  | GPIO 34  |
| Middle | GPIO 35  |
| Ring   | GPIO 32  |
| Little | GPIO 33  |

* Thin Side → 3.3V
* Thick Side → Resistor → GND

### MPU6050

| MPU6050 Pin | ESP32 Pin |
| ----------- | --------- |
| VCC         | 3.3V      |
| GND         | GND       |
| SDA         | GPIO 21   |
| SCL         | GPIO 22   |

### Pulse Sensor

| Pulse Sensor Wire | ESP32 Pin |
| ----------------- | --------- |
| Red               | 3.3V      |
| Brown             | GND       |
| Orange            | GPIO VP   |


# Technologies Used

* ESP32
* Arduino IDE
* Firebase
* IoT Sensors
* Embedded Systems


# Future Improvements

* AI-based fall prediction
* Emergency SOS system
* Mobile application integration
* Voice assistant support
* Real-time patient analytics dashboard


# Setup Instructions

1. Connect all sensors to the ESP32.
2. Upload the code to ESP32.
3. Connect the system to Firebase.
4. Monitor data through the application.


# Applications

* Paralysis recovery assistance
* Elderly patient monitoring
* Smart healthcare systems
* Rehabilitation support systems

Use Firebase for Database and Flutter for Application development.


<img width="600" height="600" alt="WhatsApp Image 2026-04-20 at 2 12 33 PM" src="https://github.com/user-attachments/assets/b6092803-58f8-4950-b35b-604a1a47724a" />
<img width="600" height="800" alt="WhatsApp Image 2026-04-10 at 10 51 47 AM" src="https://github.com/user-attachments/assets/55d152bc-a517-4978-9aae-6b9724df4576" />

