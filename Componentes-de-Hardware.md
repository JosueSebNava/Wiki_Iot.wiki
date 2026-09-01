# Componentes de Hardware

Esta sección describe los componentes físicos utilizados para construir el prototipo de SmartPark.

## ESP32

<img width="960" height="737" alt="Placa ESP32" src="https://github.com/user-attachments/assets/2166380d-6f77-488c-b7e3-3a199337006c" />

> **Descripción:** Placa de desarrollo basada en el microcontrolador ESP32. Integra Wi-Fi y Bluetooth y ofrece pines GPIO para conectar sensores y actuadores.

### Descripción

El ESP32 es un microcontrolador que cuenta con conectividad Wi-Fi y Bluetooth integrada. Será el elemento principal encargado de controlar los sensores y comunicarse con el servidor.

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

<img width="960" height="679" alt="Diagrama de pines del ESP32 DevKit V1" src="https://github.com/user-attachments/assets/51ce8d6e-9ad7-4c87-9522-15dcd94ea7ae" />

> **Descripción:** Mapa de los pines de la placa ESP32 DevKit V1. Sirve para identificar alimentación, tierra y las entradas o salidas que se utilizarán en el prototipo.

## HC-SR04

<img width="960" height="640" alt="Sensor ultrasónico HC-SR04" src="https://github.com/user-attachments/assets/c7675bfa-a064-43ba-b5d6-42e8d5708dfd" />

> **Descripción:** Sensor que calcula la distancia midiendo el tiempo que tarda un pulso ultrasónico en regresar después de rebotar en un objeto.

El HC-SR04 mide la distancia entre el sensor y un objeto. En SmartPark se utilizará para detectar la presencia o ausencia de un vehículo en cada espacio.

## Componentes auxiliares

### LED

<img width="960" height="640" alt="LED de 5 mm" src="https://github.com/user-attachments/assets/ea6cc1d6-da05-4155-aa8b-a098a2341a88" />

> **Descripción:** Diodo emisor de luz utilizado como indicador visual. En SmartPark puede señalar estados como espacio disponible, ocupado o alerta.

### Resistencias

<img width="960" height="672" alt="Arreglo de resistencias axiales" src="https://github.com/user-attachments/assets/15134ad3-feff-457f-ac25-e7f4ec259275" />

> **Descripción:** Las resistencias limitan la corriente y ayudan a proteger los LEDs y las entradas del ESP32. Su valor se expresa en ohmios.

### Protoboard

<img width="960" height="720" alt="Protoboard" src="https://github.com/user-attachments/assets/19d0ce9e-0f61-4a52-bc17-0dfea0f7a172" />

> **Descripción:** Placa de pruebas que permite montar y modificar el circuito sin soldar. Sus conexiones internas facilitan la distribución de alimentación y señales.

### Cables Dupont

<img width="960" height="307" alt="Cables Dupont" src="https://github.com/user-attachments/assets/d1ee6563-be40-4553-8759-1a9f9ee926ef" />

> **Descripción:** Cables con conectores para realizar conexiones temporales entre el ESP32, los sensores, la protoboard y otros componentes.

### Fuente de alimentación

<img width="960" height="625" alt="Fuente de alimentación USB" src="https://github.com/user-attachments/assets/66041d96-c3d5-4ae5-85b9-2b10e358e2fa" />

> **Descripción:** Fuente que proporciona energía eléctrica al prototipo mediante una conexión USB. Debe entregar un voltaje compatible y suficiente corriente.

## Conexión del prototipo

<img width="1200" height="700" alt="Conexión del HC-SR04 con el ESP32" src="https://github.com/user-attachments/assets/82596a61-3210-4722-898a-66a3089a212b" />

> **Descripción:** Esquema de referencia para conectar el sensor ultrasónico al ESP32, incluyendo alimentación, tierra, disparo y recepción del eco.

> Confirmar los GPIO del diagrama con el código del proyecto. Si la señal ECHO entrega 5 V, utilizar un divisor de voltaje o conversor de nivel antes de conectarla al ESP32.

## Funcionamiento dentro del proyecto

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

## Créditos de imágenes

- ESP32 Espressif ESP-WROOM-32 Dev Board — Ubahnverleih, CC0, Wikimedia Commons.
- HC SR04 Ultrasonic Module — Suyash Dwivedi, CC BY-SA 4.0, Wikimedia Commons.
- DOIT ESP32 DevKit V1 Pinout — Vishnu Maiea, CC BY-SA 4.0, Wikimedia Commons.
- [LED de 5 mm](https://commons.wikimedia.org/wiki/File:5_mm_Red_LED.jpg) — oomlout, CC BY-SA 2.0, Wikimedia Commons.
- [Arreglo de resistencias](https://commons.wikimedia.org/wiki/File:Electronic-Axial-Lead-Resistors-Array.jpg) — Evan-Amos, dominio público, Wikimedia Commons.
- [Protoboard](https://commons.wikimedia.org/wiki/File:BreadBoard.jpg) — Chuck, dominio público, Wikimedia Commons.
- [Cables Dupont](https://commons.wikimedia.org/wiki/File:Assorted_Electronic_Jumpers.jpg) — MarcoTangerino, dominio público, Wikimedia Commons.
- [Fuente de alimentación USB](https://commons.wikimedia.org/wiki/File:CAT-B25-Power-Supply.jpg) — MarcoTangerino, dominio público, Wikimedia Commons.
