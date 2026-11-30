# ⚡ Tacho Inteligente Automático — Automatización Sin Contacto con ESP32-C3

<div align="center">

![Plataforma](https://img.shields.io/badge/Microcontrolador-ESP32--C3_Super_Mini-0F172A?style=for-the-badge&logo=espressif)
![Sensores y Actuadores](https://img.shields.io/badge/Hardware-HC--SR04_%2B_SG90-2563EB?style=for-the-badge)
![Lenguaje](https://img.shields.io/badge/Firmware-C%2B%2B_%2F_Arduino-059669?style=for-the-badge&logo=arduino)
![Estado](https://img.shields.io/badge/Estado-Estable-D97706?style=for-the-badge)

</div>

> **Resumen ejecutivo:** Sistema embebido de apertura automática sin contacto para contenedores de residuos, impulsado por un microcontrolador **ESP32-C3 Super Mini**, un sensor ultrasónico **HC-SR04** y un micro servomotor **SG90**, diseñado para mejorar la higiene y evitar el contacto físico mediante detección por proximidad.

---

## 🎯 Visión y Arquitectura General

El sistema integra adquisición de distancia en tiempo real y accionamiento mecánico de bajo consumo en un formato ultracompacto alimentado a **5V por USB Tipo-C**:

1. **Detección ultrasónica (`HC-SR04`):** El microcontrolador emite pulsos de disparo de $10\ \mu\text{s}$ a través del pin `TRIG` y mide el tiempo de retorno del eco en el pin `ECHO` mediante ondas ultrasónicas de $40\ \text{kHz}$. A partir de este intervalo calcula la distancia exacta del objeto ($\text{distancia} = \frac{\text{tiempo} \times 0.034}{2}$).
2. **Control y actuación (`SG90`):** Cuando la lectura detecta una mano u objeto a **20 cm o menos**, el **ESP32-C3** genera una señal **PWM** a $50\ \text{Hz}$ por el `GPIO 5` que desplaza el eje del servomotor de `0°` (reposo/cerrado) a `90°` (abierto), manteniendo la tapa levantada durante **3 segundos** antes de retornar automáticamente a su posición inicial.

---

## 🖼️ Galería Visual del Sistema

### 🔹 Hardware y Ensamblaje Electrónico

| Componentes Electrónicos | Montaje Electrónico |
| :---: | :---: |
| ![Componentes electrónicos del proyecto](assets/componentes-electronicos.png) | ![Montaje electrónico del circuito](assets/montaje-electronico.png) |

---

## 📐 Código Fuente y Firmware

El código completo de control, lectura ultrasónica y temporización se encuentra documentado en el directorio principal de código fuente:

- 💻 **[Firmware Principal (`src/tacho_inteligente.ino`)](src/tacho_inteligente.ino)** — Lógica de medición de distancia con el HC-SR04, filtro de lecturas válidas y control angular PWM del servomotor SG90.

---

## 🚀 Características Clave

- ⚡ **Respuesta Inmediata:** Ciclos de muestreo cada `100 ms` con apertura instantánea al detectar proximidad dentro del umbral configurado (`<= 20 cm`).
- 🎛️ **Parámetros Configurables:** Ajuste sencillo desde las constantes superiores del código para modificar ángulos (`ANGULO_CERRADO`, `ANGULO_ABIERTO`), distancia de activación (`DISTANCIA_CM`) y tiempo de espera (`TIEMPO_ABIERTO`).
- 🛡️ **Estabilidad y Protección de Señal:** Control PWM calibrado (`500` a `2400 µs` a `50 Hz`) mediante `ESP32Servo` y soporte para divisor resistivo en `ECHO` para adaptar niveles lógicos de `5V` a `3.3V`.
- 🔌 **Arquitectura Compacta:** Cableado directo mediante conectores jumper y alimentación unificada a `5V` desde el puerto USB-C del ESP32-C3 Super Mini.

---

## 🧩 Especificación de Componentes / Módulos

| Categoría | Elemento / Módulo | Función y Rol en el Sistema |
| :--- | :--- | :--- |
| 🧠 **Núcleo** | `ESP32-C3 Super Mini` | Procesamiento de tiempos de eco, lógica de decisión y generación de señal PWM. |
| 📡 **Detección** | `Sensor Ultrasónico HC-SR04` | Medición de proximidad sin contacto en un rango efectivo configurado hasta `20 cm`. |
| ⚙️ **Ejecución** | `Micro Servomotor SG90 (180°)` | Accionamiento mecánico de apertura (`90°`) y cierre (`0°`) de la tapa del tacho. |
| 🔋 **Alimentación** | `Cable USB Tipo-C (5V)` | Suministro energético común para la placa controladora, el sensor y el servomotor. |
| 🛡️ **Protección (Opcional)** | `Resistencias 1 kΩ y 2 kΩ` | Divisor de voltaje para reducir el pulso de retorno de `ECHO` de `5V` a `3.3V`. |

---

## 🔌 Mapa de Conexiones / Interfaces

| Componente | Pin del Componente | Pin en ESP32-C3 | Propósito de la Conexión |
| :---: | :--- | :---: | :--- |
| **Servo SG90** | Naranja (Señal) | **`GPIO 5`** | Transmisión de señal PWM para control angular de la tapa. |
| **Servo SG90** | Rojo (VCC) | **`5V`** | Alimentación positiva del motor. |
| **Servo SG90** | Marrón (GND) | **`GND`** | Referencia negativa común del sistema. |
| **HC-SR04** | `TRIG` | **`GPIO 6`** | Envío de pulso de disparo ultrasónico ($10\ \mu\text{s}$). |
| **HC-SR04** | `ECHO` | **`GPIO 7`** | Lectura del ancho de pulso del eco de retorno. |
| **HC-SR04** | `VCC` | **`5V`** | Alimentación positiva del módulo ultrasónico. |
| **HC-SR04** | `GND` | **`GND`** | Referencia negativa común del sistema. |

> **Nota técnica sobre el pin `ECHO`:** El sensor HC-SR04 entrega pulsos de `5V`, mientras que los pines GPIO del ESP32-C3 operan a `3.3V`. Para operación continua prolongada, se recomienda intercalar una resistencia de **1 kΩ** entre `ECHO` y `GPIO 7`, y una resistencia de **2 kΩ** entre `GPIO 7` y `GND`.

---

## ⚙️ Configuración del Entorno (Arduino IDE)

1. **Gestor de tarjetas ESP32:**
   En **Archivo > Preferencias > URLs adicionales de gestor de tarjetas**, añade:
   ```text
   [https://espressif.github.io/arduino-esp32/package_esp32_index.json](https://espressif.github.io/arduino-esp32/package_esp32_index.json)
   ```
2. **Paquete de placas y librería:**
   - Instala **esp32 by Espressif Systems** desde el **Gestor de placas** (`Ctrl + Shift + B`).
   - Instala **ESP32Servo by Kevin Harrington** desde el **Administrador de bibliotecas** (`Ctrl + Shift + I`).
3. **Ajustes en Herramientas:**
   - **Placa:** `ESP32C3 Dev Module`
   - **USB CDC On Boot:** `Enabled`
   - **Flash Mode:** `DIO`
   - **Puerto:** Selecciona el puerto COM de tu placa.

---

## 📂 Estructura del Repositorio

```text
Tacho-esp32/
├── assets/
│   ├── componentes-electronicos.png   # Vista individual de los módulos electrónicos
│   └── montaje-electronico.png        # Esquema físico armado con ESP32-C3, HC-SR04 y SG90
├── src/
│   └── tacho_inteligente.ino          # Código fuente principal para Arduino IDE
└── README.md                          # Documentación técnica del proyecto
```
