# SPADES: Smart Parachute Deployment and Emergency System

## 📌 Project Overview
**SPADES** (Smart Parachute Deployment and Emergency System) is a **drone safety mechanism** designed to automatically deploy a parachute in case of mid-air failures.  
The system detects anomalies such as sudden drops, abnormal tilts, or propulsion loss using onboard sensors and triggers a **spring-loaded parachute deployment** to minimize crash damage.  

This project was developed as part of **Group 45** under the guidance of **Dr. Gajendra Singh** and **Manish Chandila**.

---

## 👨‍💻 Team Members
- Kamal Yadav (B23209)  
- Atiksh Agarwal (B23196)  
- Achintya Dixit (B23423)  
- Samdeep Chhabra (B23463)  

---

## 🚁 Problem Statement
Drones are widely used in **logistics, surveillance, disaster response, and research**. However, sudden failures can lead to catastrophic crashes.  
Traditional solutions like **Return-to-Home (RTH)** or **manual intervention** are not always effective.  

👉 **SPADES provides a reliable, autonomous fail-safe system** to improve drone safety and reliability.

---

## 💡 Key Features
- **Dual-Chamber Design**  
  - Upper chamber: Spring-loaded parachute  
  - Lower chamber: Circuit & power system  
- **Automatic Deployment** based on IMU and barometer data  
- **Spring + Servo Mechanism** for rapid and controlled release  
- **Lightweight Design** using carbon fiber casing & Ripstop nylon parachute  
- **Customizable & Scalable** for different drone types and payloads  

---

## ⚙️ Technical Specifications
| Component             | Specification |
|------------------------|---------------|
| **Microcontroller**    | ESP32-C3 Super Mini (32-bit RISC-V, Wi-Fi, BLE 5.0) |
| **Sensors**            | GY-63 MS5611 (barometer), LIS3DH (accelerometer), 10DOF IMU |
| **Deployment Mechanism** | Spring-loaded ejection with servo latch |
| **Actuators**          | EMAX ES08AII, TowerPro SG92R (PWM controlled, 180° rotation) |
| **Power Supply**       | 3.7V 360mAh 30C Li-Po Battery |
| **Parachute**          | Ripstop Nylon, descent rate ~15 FPS |
| **Total Weight**       | Optimized for minimal drone performance impact |

---

## 🛠️ Design & Assembly
1. **Mechanical Body Design**  
   - Cylindrical container (7cm × 8cm) from galvanized iron sheet  
   - Divided into two compartments (parachute + electronics)  

2. **Parachute Deployment**  
   - Spring mechanism calibrated for rapid ejection  
   - Servo-controlled latch for lid release  

3. **Electronics Integration**  
   - ESP32-C3 with LIS3DH & GY-87 sensor module  
   - Compact soldering & vibration-dampened mounting  

4. **Testing**  
   - Mechanical durability tests  
   - Servo actuation and timing validation  
   - Real-world drop tests with parachute deployment  

---

## 📈 Benchmarking
- **Existing Solution:** *ParaSafe CA-1201* (manual, pyrotechnic, expensive)  
- **SPADES Advantage:** Autonomous, affordable, modular, and lightweight  

---

## 🔮 Future Scope
- **Machine Learning Deployment Logic** for smarter failure detection  
- **Carbon Fiber Structural Upgrade** for reduced weight and improved durability  
- **Parachute Chord Manipulation** for controlled descent and maneuverability  

---

## 📦 Bill of Materials
| Item | Quantity | Approx. Cost |
|------|----------|--------------|
| ESP32-C3 Super Mini | 3 | ₹1500 |
| Parachute | 1 | ₹3825 |
| Carbon Fiber Sheets | 6 | ₹7000 |
| Servo Motors | 4 | ₹1700 |
| IMUs | 4 | ₹2200 |
| Barometer + Altimeter | 3 | ₹1350 |
| Li-Po Battery (3.7V) | 2 | ₹550 |
| Galvanized Iron Sheet | 1 | ₹600 |
| Soldering Equipment | 1 | ₹306 |
| **Total** |  | **₹19,031** |

---

## 🎯 Why SPADES?
✔ Prevents drone crashes  
✔ Fully autonomous and reliable  
✔ Lightweight & modular design  
✔ Cost-effective compared to market alternatives  
✔ Ideal for **delivery drones, research UAVs, and test flights**  

---

## 📸 Poster Snapshot
![Poster Preview](docs/poster.png) <!-- Replace with actual image path if available -->

---

## 📂 Repository Structure
```
├── CAD/               # CAD designs and assembly sketches
├── Code/              # Firmware and microcontroller code
├── Docs/              # Reports, Posters, and Additional References
├── README.md          # Project Documentation
```

---

## 📜 License
This project was developed as part of an academic submission. Usage for research and educational purposes is permitted with attribution.

---
🚀 *Smarter Falls. Safer Drones.*
