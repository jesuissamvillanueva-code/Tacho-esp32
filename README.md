# ⚡ 🗑️ Tacho Inteligente Automático — ESP32-C3 Super Mini 🤖✨

<div align="center">

![Badge ESP32](https://img.shields.io/badge/Microcontroller-ESP32--C3_Super_Mini-0F172A?style=for-the-badge&logo=espressif)
![Badge Hardware](https://img.shields.io/badge/Hardware-HC--SR04_%2B_SG90-2563EB?style=for-the-badge)
![Badge Firmware](https://img.shields.io/badge/Firmware-C%2B%2B_%2F_Arduino-059669?style=for-the-badge&logo=arduino)
![Badge Status](https://img.shields.io/badge/Status-Active_%2F_Finished-D97706?style=for-the-badge)

</div>

Repositorio oficial del proyecto **Tacho Inteligente Automático**, un sistema embebido de apertura sin contacto controlado mediante un microcontrolador **ESP32-C3 Super Mini**, un sensor ultrasónico **HC-SR04** y un micro servomotor **SG90**.

---

## 🌟 **Descripción y Principio de Funcionamiento**

Este sistema automatiza la apertura y el cierre de un contenedor de residuos para evitar el contacto físico y mejorar la higiene mediante dos etapas sincronizadas:

1. **Sensor ultrasónico HC-SR04 (Detección de proximidad):** Emite pulsos ultrasónicos de $40\ \text{kHz}$ a través del pin `TRIG` ($10\ \mu\text{s}$) y mide el tiempo que tarda la onda en rebotar contra una mano u objeto y regresar al pin `ECHO`. Con ese tiempo calcula la distancia en centímetros ($\text{distancia} = \frac{\text{tiempo} \times 0.034}{2}$); si detecta presencia a **20 cm o menos**, envía la orden de apertura.
2. **Servomotor SG90 (Accionamiento mecánico):** Recibe una señal **PWM** a $50\ \text{Hz}$ desde el `GPIO 5` del **ESP32-C3** para girar su eje de `0°` (tapa cerrada) a `90°` (tapa abierta), manteniéndola levantada durante **3 segundos** (`3000 ms`) antes de cerrarla automáticamente.

---

## 📸 **Galería y Vistas del Proyecto**

### 🔌 Hardware y Montaje Electrónico
| Componentes Electrónicos | Montaje Electrónico |
| :---: | :---: |
| ![Componentes electrónicos](assets/Componentes%20electrónicos.jpg) | ![Montaje electrónico](assets/Montaje%20electrónico.jpg) |

---

## ✨ **Características Principales**

- ⚡ **Apertura Automática Sin Contacto:** Detección continua cada `100 ms` con respuesta inmediata al acercar la mano dentro del rango configurado (`<= 20 cm`).
- 🎛️ **Parámetros Configurables:** Ajuste rápido en las constantes del código para modificar ángulos (`ANGULO_CERRADO`, `ANGULO_ABIERTO`), umbral de distancia (`DISTANCIA_CM`) y tiempo de espera (`TIEMPO_ABIERTO`).
- 🛡️ **Estabilidad de Señal PWM:** Control preciso del servomotor (`500` a `2400 µs` a `50 Hz`) mediante la librería `ESP32Servo` y soporte para divisor resistivo en `ECHO` (`5V` a `3.3V`).
- 🔋 **Alimentación Unificada:** Circuito compacto alimentado directamente a `5V` mediante cable USB Tipo-C.

---

## 🧰 **Hardware y Componentes Utilizados**

| Componente | Descripción / Modelo | Función Principal |
| :--- | :--- | :--- |
| 🧠 **Microcontrolador** | `ESP32-C3 Super Mini` | Procesamiento de distancia y generación de señal PWM. |
| 📡 **Sensor de Distancia** | `HC-SR04` | Detección ultrasónica sin contacto hasta `20 cm`. |
| ⚙️ **Actuador** | `Micro Servomotor SG90 (180°)` | Apertura (`90°`) y cierre (`0°`) mecánico de la tapa. |
| 🔋 **Alimentación** | `Cable USB Tipo-C (5V)` | Suministro eléctrico común y carga de firmware. |
| 🛡️ **Protección (Opcional)** | `Resistencias 1 kΩ y 2 kΩ` | Divisor de voltaje para adaptar la salida `ECHO` de `5V` a `3.3V`. |

---

## 📌 **Esquema de Conexiones (Pinout del ESP32-C3)**

| Componente | Pin del Componente | Pin en ESP32-C3 | Función Principal |
| :---: | :--- | :---: | :--- |
| **Servo SG90** | Naranja (Señal) | **`GPIO 5`** | Control angular mediante señal PWM |
| **Servo SG90** | Rojo (VCC) | **`5V`** | Alimentación positiva del servomotor |
| **Servo SG90** | Marrón (GND) | **`GND`** | Tierra común del sistema |
| **HC-SR04** | `TRIG` | **`GPIO 6`** | Disparo de pulso ultrasónico |
| **HC-SR04** | `ECHO` | **`GPIO 7`** | Recepción de eco de retorno |
| **HC-SR04** | `VCC` | **`5V`** | Alimentación positiva del sensor |
| **HC-SR04** | `GND` | **`GND`** | Tierra común del sistema |

> **Nota de protección para `ECHO`:** Para uso prolongado, coloca una resistencia de **1 kΩ** entre `ECHO` y `GPIO 7`, y una resistencia de **2 kΩ** entre `GPIO 7` y `GND`.

---

## ⚙️ **Configuración en Arduino IDE**

1. **URL adicional de gestor de tarjetas:** En **Archivo > Preferencias**, añade:
   ```text
   [https://espressif.github.io/arduino-esp32/package_esp32_index.json](https://espressif.github.io/arduino-esp32/package_esp32_index.json)
   ```
2. **Paquete y librería:** Instala **esp32 by Espressif Systems** (Gestor de placas) y **ESP32Servo by Kevin Harrington** (Administrador de bibliotecas).
3. **Ajustes en Herramientas:**
   - **Placa:** `ESP32C3 Dev Module`
   - **USB CDC On Boot:** `Enabled`
   - **Flash Mode:** `DIO`
   - **Puerto:** Selecciona el puerto COM de tu placa.

---

## 💻 **Organización del Código Fuente**

Los archivos del proyecto están organizados de la siguiente manera:

### 📂 Estructura del Repositorio
```text
Tacho-esp32/
├── assets/
│   ├── Componentes electrónicos.jpg   # Componentes individuales del circuito
│   └── Montaje electrónico.jpg        # Conexión física entre ESP32-C3, HC-SR04 y SG90
├── src/
│   └── codigo                         # Código fuente principal para Arduino IDE
└── README.md                          # Documentación del proyecto
```

- 💻 **[Ver Código Fuente (`src/codigo`)](src/codigo)** — Firmware completo de lectura ultrasónica y control del servomotor SG90.

---

<br>

<div align="center">

### Tacho Inteligente ESP32-C3 • By Samuel Villanueva

</div>
