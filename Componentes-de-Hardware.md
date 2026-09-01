# Componentes de Hardware

Esta sección describe los componentes físicos utilizados para construir el prototipo de SmartPark.

---

## ESP32

### Descripción

El ESP32 es un microcontrolador que cuenta con conectividad Wi-Fi y Bluetooth integrada. Será el elemento principal encargado de controlar los sensores y comunicarse con el servidor.

![alt](https://camo.githubusercontent.com/e7e55fe8b2acefd172071229a7100e6f13de1626a05a334663a469196c4f0abe/68747470733a2f2f7777772e746f73746174726f6e69632e636f6d2f77702d636f6e74656e742f75706c6f6164732f323032322f30352f425445535033325331395f322ewebp)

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