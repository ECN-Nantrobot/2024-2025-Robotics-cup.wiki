# 🛠️ Electronics Overview

The robot's electronics system is designed for **modularity and reliability**, using a combination of an **ESP32** and a **Raspberry Pi**, with custom PCBs to integrate all components efficiently.

---

## ⚡ Main Electronic Components

### **Microcontrollers & Processing**
- **ESP32** → Main controller for real-time operations
- **Raspberry Pi** → Handles high-computation tasks (LiDAR, Path planning, etc.), communicates via serial with ESP32

### **Motor Control**
- **4x NEMA 17 Stepper Motors** → Main driving motors
- **4x A4988 Stepper Motor Drivers** → Control stepper motors
- **L9110 Motor Driver** → Controls pump and electrovalve

### **Actuators & Sensors**
- **PCA9685 I2C Board** → Handles up to 16 servo motors
- **2x VL6180X Laser Distance Sensors** (I2C) → Used as virtual bumpers
- **INA219 Power Sensor**(I2C) (May be removed) → Measures battery voltage
- **GC9A01 Round Display**(I2C) → Displays information and points
- **2x Buttons & 1x Potentiometer** → User inputs

### **Power System**
- **12V Power Tool Battery (Parkside 12V 2Ah)** → Primary power source
- **12V → 5V Converter** → Powers servos, ESP32, and pump
- **ESP32 3.3V Output** → Powers low-voltage components

---

## 📟 Schematics (current version V1.0)
![image](https://github.com/user-attachments/assets/a82f8b03-c0bb-417a-8450-61564f9d6428)


---

## 🛠️ PCB Design & Custom Electronics

The robot features a **custom PCB**, designed in **KiCad** and manufactured by **PCBWay**, which sponsored two free batches of PCBs. The PCB integrates most breakout boards, focusing on ease of connection.

### **Design Highlights**
- Centralized pin headers for easy breakout board connections
- Dedicated **power distribution lines**
- Supports **future expansion** via additional pin headers

---

## 📈 Evolution of Electronics
### Version 1.0
![image](https://github.com/user-attachments/assets/65283f00-5049-446c-8ab3-0b4487bcd890)

![20250321_220258](https://github.com/user-attachments/assets/0efea3b1-8119-45bb-9371-ea6cccd30ea2)


### **🛑 Issues in Version 1.0**
- **Stepper motor driver on D34 & D35** → These ESP32 pins **only support input**, so they cannot drive stepper motors.
  - **Possible Solution:** Swap with the button pins.
- **3.3V missing for servo board** → Forgot to add a dedicated 3.3V line.
- **Silkscreen mistakes** → Several labeling errors:
  - ON/OFF switch reversed
  - Component names misplaced
  - No indication for stepper motor driver direction
- **Poor battery connector (blue screw terminal)** → Loose connection issues.
- **No limit switch support** → No available pins left, requiring a **pin extension board** (ex: PCF8575).
- **Mounting hole are way to big** → should be through hole for M3 screws


---

## 🎯 Conclusion
Despite some initial issues, the **first PCB version was a big success**, proving that our design works and providing a strong foundation for improvements in the next iteration.

Stay tuned for future updates on PCB revisions and improved electronics integration! 🚀
