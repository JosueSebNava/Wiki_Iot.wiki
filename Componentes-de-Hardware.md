# Componentes de Hardware

Esta sección describe los componentes físicos utilizados para construir el prototipo de SmartPark.

## ESP32

### Descripción

El ESP32 es un microcontrolador que cuenta con conectividad Wi-Fi y Bluetooth integrada. Es el elemento principal encargado de controlar los sensores y comunicarse con el servidor.

### Función en SmartPark

El ESP32 recibe las mediciones de los sensores instalados en los espacios de estacionamiento y determina si cada espacio está ocupado o disponible. Posteriormente, envía la información mediante Wi-Fi utilizando el protocolo MQTT.

### Características relevantes

- Microcontrolador de 32 bits.
- Wi-Fi integrado.
- Bluetooth y Bluetooth Low Energy.
- Entradas y salidas GPIO.
- Comunicación UART, SPI e I2C.
- Compatible con Arduino IDE.
- Bajo consumo energético.

## Sensor HC-SR04

### Descripción

El HC-SR04 es un sensor ultrasónico capaz de medir la distancia entre el sensor y un objeto.

### Función en SmartPark

Se utiliza para detectar la presencia de un vehículo dentro de un espacio de estacionamiento. La distancia medida permite identificar si el espacio está libre u ocupado.

## LEDs

### Descripción

Los LEDs son dispositivos que emiten luz cuando reciben corriente eléctrica.

### Función en SmartPark

Proporcionan una indicación visual del estado del espacio. Por ejemplo, un color puede representar un espacio disponible y otro un espacio ocupado.

## Resistencias

### Descripción

Las resistencias son componentes que limitan el paso de corriente eléctrica.

### Función en SmartPark

Protegen los LEDs y ayudan a controlar la corriente dentro del circuito.

## Protoboard

### Descripción

La protoboard permite conectar componentes electrónicos sin realizar soldaduras permanentes.

### Función en SmartPark

Facilita el armado, la modificación y las pruebas del circuito durante el desarrollo del prototipo.

## Cables Dupont

### Descripción

Los cables Dupont permiten realizar conexiones entre la protoboard, el ESP32 y los sensores.

### Función en SmartPark

Transmiten energía y señales eléctricas entre los diferentes componentes del circuito.

## Fuente de alimentación

### Descripción

La fuente de alimentación proporciona la energía necesaria para que funcione el circuito.

### Función en SmartPark

Suministra corriente al ESP32, al sensor y a los demás componentes electrónicos.