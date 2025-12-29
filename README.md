# Battery Health Monitoring System (ESP32-Based 3S Li-Ion BMS)

This project demonstrates a **Battery Health Monitoring and Protection System** designed for **3S Li-ion battery packs**, built using the ESP32 microcontroller.  
The system focuses on **real-time monitoring, safety protection, and battery performance insights** through integrated sensing and relay-based fault response.

The implementation and results are documented in the project report & presentation included in this repository.

---

## 📄 Project Documentation

All project details, methodology, results, and testing are available in the documents included in this repository:

- `Battery Health Monitoring System Report`
- `SPARKX Phase-III Project Presentation`
- `Working Protorype Video`

These cover:

- System architecture  
- Hardware design & sensing methodology  
- Protection logic & response timings  
- Testing, validation & results  
- Applications and future enhancements  

---

## 🔹 Project Overview

The system monitors critical battery parameters in real time:

- Voltage (9V–12.6V)
- Current (0–3A)
- Temperature (safety-critical monitoring)

A **relay-based protection mechanism** disconnects the load when unsafe limits are detected, preventing:

- Over-voltage
- Under-voltage / deep discharge
- Over-temperature damage

The design targets **low-cost, scalable and practical battery monitoring** suitable for real-world use.

---

## 🧩 Hardware (Prototype Build)

- ESP32 Development Board  
- INA219 Current & Voltage Sensor  
- DS18B20 Temperature Sensor  
- 5V Relay Module  
- OLED Display (status output)  
- LM2596 Buck Converter  
- 3S Li-ion Battery Pack + DC Load  

*(Circuit implementation and block diagrams are included in the report.)*

---

## 🧪 Testing & Validation

The prototype was tested under controlled load scenarios to evaluate:

- Monitoring accuracy  
- Relay cutoff response time  
- Fault handling reliability  
- Continuous operation stability  

Real-world observations and performance outcomes are documented in the results section of the report.

---

## 🚀 Applications

- E-bike / e-scooter battery safety  
- Portable power systems  
- Renewable storage packs  
- DIY / academic battery research  

---

## 🔮 Future Enhancements

- TinyML-based predictive fault detection  
- Cloud dashboard / IoT telemetry  
- Multi-cell scaling support  
- Improved SOH analytics  

---

## 👥 Project Contributors

- Vaibhav Garg  
- Vedant Paul  
- Kanan Jethwani  
- Saawan V. Krishnam  

Guided by:

- Dr. C. Nandeesh Kumar  
- Dr. Neethu S  
- Dr. Girish Kumar  
- Dr. Adinath Jain  

---

## 📌 Note

This repository serves as a **documentation-focused project archive**.  
The implementation exists in prototype form, and the working build is demonstrated in the project video.

