# Componentes de Hardware

Esta sección describe los componentes físicos utilizados para construir el prototipo de SmartPark.

---

## ESP32

### Descripción

El ESP32 es un microcontrolador que cuenta con conectividad Wi-Fi y Bluetooth integrada. Será el elemento principal encargado de controlar los sensores y comunicarse con el servidor.

![alt](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ7Vklsu_grVk4uQSfnUPxV8Ij7DEKqYk8slAYj-BsIWiFom0mZrsELN0A&s=10)

### Función en SmartPark

El ESP32 recibirá las mediciones de los sensores instalados en los espacios de estacionamiento y determinará si cada espacio está ocupado o disponible.

Posteriormente enviará la información mediante Wi-Fi utilizando el protocolo MQTT.

### Características relevantes

- Microcontrolador de 32 bits.
- Wi-Fi integrado.
- Bluetooth y Bluetooth Low Energy.
- Entradas y salidas GPIO.
- Comunicación UART, SPI e I2C.
- Compatible con Arduino IDE.
- Bajo consumo energético.

### Funcionamiento dentro del proyecto

```text
Sensor
   |
   v
ESP32
   |
   v
Procesamiento
   |
   v
Wi-Fi / MQTT
```