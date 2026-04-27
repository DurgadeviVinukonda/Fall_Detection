# 🧍 Fall Detection System

## 📖 Project Description
This project is a **Fall Detection System** built using an STM32 microcontroller.  
It detects sudden falls by analyzing motion data from sensors and displays the results through a serial terminal.

---

## 🚀 What This Project Does
- Reads motion data from sensors continuously  
- Detects sudden movements that indicate a fall  
- Processes data in real time using embedded code  
- Displays detection results on a serial terminal (Tera Term)  

---

## ⚙️ How It Works
1. The sensor (accelerometer/IMU) captures motion data  
2. STM32 processes the data continuously  
3. If acceleration exceeds a threshold, a fall is detected  
4. The result is sent via UART  
5. Output is displayed on **Tera Term**  

---

## 🖥️ Output (Tera Term)
The system prints messages in the serial terminal:
```
System Initialized
Fall Detected
```

---

## 🛠️ Technologies Used
- STM32 Microcontroller (STM32F429ZITx)  
- Embedded C  
- STM32CubeIDE  
- UART Communication  
- Tera Term (Serial Terminal)  
- Motion Sensors (Accelerometer / IMU)  

---

## 📂 Project Structure
- `Core/` → Main application code  
- `Drivers/` → HAL drivers  
- `.ioc` → Configuration file  
- `.ld` → Linker scripts  
- `.project / .cproject` → IDE files  

---

## ▶️ How to Run
1. Open project in **STM32CubeIDE**  
2. Build and flash to STM32 board  
3. Connect UART to PC  
4. Open **Tera Term**  
5. Select correct COM port  
6. Set baud rate (e.g., 115200)  
7. Observe fall detection output  

---

## 🎯 Applications
- Elderly care systems  
- Patient monitoring  
- Industrial safety  
- Wearable devices  

---
