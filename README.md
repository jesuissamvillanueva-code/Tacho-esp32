# Tacho Inteligente con ESP32-C3 Super Mini

Sistema de apertura automática sin contacto para tacho de basura desarrollado con **ESP32-C3 Super Mini**, sensor ultrasónico **HC-SR04** y servomotor **SG90**. Cuando detecta una mano u objeto a 20 cm o menos, abre la tapa automáticamente y la cierra después de 3 segundos.

## Materiales

* **1x** ESP32-C3 Super Mini
* **1x** Sensor ultrasónico HC-SR04
* **1x** Micro servomotor SG90 (180°)
* **1x** Protoboard pequeña y cables jumper
* **1x** Cable USB Tipo-C de datos (alimentación a 5V y programación)
* **Opcional recomendado:** 1 resistencia de **1 kΩ** y 1 resistencia de **2 kΩ** (divisor de voltaje para proteger el pin `ECHO` de 5V a 3.3V)

## Diagrama de conexiones

Con el puerto USB-C apuntando hacia arriba:

```text
                       [  USB-C  ]
   SG90 (Naranja) ── [GPIO5] [5V ] ──┬── SG90 (Rojo)
                                     └── HC-SR04 (VCC)
   HC-SR04 (TRIG) ── [GPIO6] [GND] ──┬── SG90 (Marrón)
                                     └── HC-SR04 (GND)
   HC-SR04 (ECHO) ── [GPIO7] [3V3]
                     [GPIO8] [GPIO4]
                     [GPIO9] [GPIO3]
                     [GPIO10][GPIO2]
                     [GPIO20][GPIO1]
                     [GPIO21][GPIO0]
```

| Componente | Pin del componente | Pin en ESP32-C3 | Notas |
| :--- | :--- | :--- | :--- |
| **Servo SG90** | Naranja (Señal) | `GPIO 5` | Señal PWM |
| **Servo SG90** | Rojo (VCC) | `5V` | Compartido en riel positivo |
| **Servo SG90** | Marrón (GND) | `GND` (`G`) | Compartido en riel negativo |
| **HC-SR04** | `TRIG` | `GPIO 6` | Disparo ultrasónico |
| **HC-SR04** | `ECHO` | `GPIO 7` | Recepción de eco |
| **HC-SR04** | `VCC` | `5V` | Compartido en riel positivo |
| **HC-SR04** | `GND` | `GND` (`G`) | Compartido en riel negativo |

### Protección opcional del pin ECHO (5V a 3.3V)

```text
HC-SR04 (ECHO) ──[ 1 kΩ ]──┬── ESP32-C3 (GPIO7)
                           │
                        [ 2 kΩ ]
                           │
                          GND
```

## Configuración en Arduino IDE

1. **Soporte para ESP32:** En **Archivo > Preferencias > URLs adicionales de gestor de tarjetas**, agrega:
   ```text
   [https://espressif.github.io/arduino-esp32/package_esp32_index.json](https://espressif.github.io/arduino-esp32/package_esp32_index.json)
   ```
2. **Placa:** En el **Gestor de placas** (`Ctrl + Shift + B`), instala **esp32 by Espressif Systems**.
3. **Librería:** En el **Administrador de bibliotecas** (`Ctrl + Shift + I`), instala **ESP32Servo by Kevin Harrington**.
4. **Ajustes en Herramientas:**
   * **Placa:** `ESP32C3 Dev Module`
   * **USB CDC On Boot:** `Enabled`
   * **Flash Mode:** `DIO`
   * **Puerto:** Selecciona el puerto `COM` de tu placa.

## Personalización

Modifica las constantes al inicio de `tacho_inteligente.ino` según tu montaje:
* `ANGULO_CERRADO` / `ANGULO_ABIERTO`: Grados de cierre y apertura (`0` y `90` por defecto).
* `DISTANCIA_CM`: Distancia de activación en centímetros (`20` por defecto).
* `TIEMPO_ABIERTO`: Tiempo que permanece abierta en milisegundos (`3000` = 3 segundos).
