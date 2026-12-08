# 💡 Auto Light System using STM32

Automatic Street Light / Room Light system using LDR Sensor and STM32 Microcontroller.

## 🎯 Aim
To automatically turn ON the LED in darkness and turn OFF the LED in bright light using LDR sensor.

## 🛠️ Components Used
- STM32F401RE Nucleo Board
- LDR Sensor
- LED
- Resistor - 10k ohm
- Jumper Wires
- Breadboard
- USB Cable

## ⚙️ How It Works
- LDR senses the light intensity in the surroundings.
- When it is **DARK**, LDR resistance increases, ADC value decreases -> **LED ON**
- When it is **BRIGHT**, LDR resistance decreases, ADC value increases -> **LED OFF**

## 🔌 Circuit Connection
- **LDR** - Connected to PA0 (ADC Pin)
- **LED** - Connected to PA5
- **VCC** - 3.3V
- **GND** - GND

## 💻 Software Used
- STM32CubeIDE
- STM32CubeMX
- HAL Library

## ▶️ How to Run
1. Open `Auto_Light_project.ioc` in STM32CubeIDE
2. Open `Core/Src/main.c`
3. Connect STM32 board via USB
4. Build and Flash the code
5. Test with Torch Light

## 🎥 Demo
- Torch ON (Bright) -> LED OFF
- Torch OFF (Dark) -> LED ON

## 👩‍💻 Developed By
Divya
