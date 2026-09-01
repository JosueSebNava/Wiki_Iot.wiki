# Componentes de Software

Esta sección describe las tecnologías de software utilizadas para desarrollar SmartPark.

## Arduino IDE

### Descripción

Arduino IDE es un entorno de desarrollo utilizado para programar microcontroladores compatibles con el ecosistema Arduino.

### Función en SmartPark

Será utilizado para desarrollar el firmware del ESP32.

El programa se encargará de:

- Inicializar los sensores.
- Realizar las mediciones.
- Determinar el estado de los espacios.
- Conectarse a la red Wi-Fi.
- Publicar información mediante MQTT.

## Mosquitto

### Descripción

Mosquitto es un broker MQTT de código abierto.

Un broker MQTT funciona como intermediario entre los dispositivos que publican información y los dispositivos que reciben dicha información.

### Función en SmartPark

Mosquitto recibirá los mensajes enviados por los ESP32 y permitirá que el backend pueda recibirlos.

~~~text
ESP32
  |
  | MQTT Publish
  v
Mosquitto
  |
  | MQTT Subscribe
  v
Backend
~~~

## Frontend web

El frontend web mostrará el estado actual de los espacios de estacionamiento y permitirá consultar la información procesada por el backend.

<img width="1200" height="700" alt="Maqueta del dashboard de SmartPark" src="https://github.com/user-attachments/assets/37c25ed1-34c7-405b-8170-0bae4923af70" />

> La imagen es una maqueta visual; los valores mostrados son ilustrativos.
