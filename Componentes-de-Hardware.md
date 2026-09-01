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


### HC-SR04

### Descripción

El HC-SR04 es un sensor ultrasónico de distancia que permite detectar objetos mediante la emisión y recepción de ondas ultrasónicas. El sensor calcula la distancia al objeto a partir del tiempo que tarda el pulso ultrasónico en regresar después de rebotar sobre una superficie.

### Función en SmartPark

En el proyecto SmartPark, el HC-SR04 se utilizará para detectar la presencia de un vehículo dentro de un espacio de estacionamiento.

Cuando un automóvil se encuentre frente al sensor, la distancia medida disminuirá y el ESP32 podrá determinar que el espacio está ocupado. Cuando no se detecte ningún objeto dentro del rango establecido, el espacio será considerado disponible.

### Características 

-Alimentación típica de 5 V.
-Utiliza ondas ultrasónicas para medir distancia.
-Cuenta con terminales VCC, GND, TRIG y ECHO.
-Rango de medición aproximado de 2 cm a 400 cm.
-No requiere contacto físico con el objeto.
-Bajo costo y fácil integración con microcontroladores.
-Adecuado para aplicaciones de detección de presencia.

### Funcionamiento 

```
ESP32
  |
  | Pulso TRIG
  v
HC-SR04
  |
  | Onda ultrasónica
  v
Vehículo
  |
  | Eco
  v
HC-SR04
  |
  | Señal ECHO
  v
ESP32
  |
  v
Cálculo de distancia
  |
  v
Espacio ocupado /
Espacio disponible
```

