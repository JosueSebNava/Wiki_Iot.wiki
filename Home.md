# SmartPark - Wiki

<img width="1400" height="788" alt="Vista aérea de un estacionamiento" src="https://github.com/user-attachments/assets/dd242653-96c4-41e9-bcd1-9d8613f52dc1" />

Bienvenido a la Wiki de **SmartPark**, un sistema de estacionamiento inteligente basado en tecnologías IoT.

## Descripción

SmartPark es un sistema diseñado para monitorear en tiempo real la disponibilidad de espacios de estacionamiento mediante sensores conectados a microcontroladores ESP32.

Los datos obtenidos por los sensores serán transmitidos mediante una red Wi-Fi utilizando el protocolo MQTT. Posteriormente, serán procesados y almacenados en un servidor para que puedan ser consultados mediante una interfaz web.

## Objetivo

Desarrollar un prototipo de estacionamiento inteligente capaz de detectar automáticamente si un espacio se encuentra disponible u ocupado y mostrar esta información en una interfaz digital.

## Funcionamiento general

El funcionamiento del sistema se divide en las siguientes etapas:

1. Un sensor detecta la presencia o ausencia de un vehículo.
2. El ESP32 recibe la información del sensor.
3. El ESP32 determina el estado del espacio.
4. La información se transmite mediante Wi-Fi.
5. MQTT permite la comunicación entre los dispositivos y el servidor.
6. El backend procesa la información.
7. Los datos son almacenados en PostgreSQL.
8. El dashboard muestra el estado actual del estacionamiento.

## Arquitectura general

<img width="1200" height="700" alt="Arquitectura general de SmartPark" src="https://github.com/user-attachments/assets/28c100a1-286c-4d7f-b579-218675fb6029" />

~~~text
+----------------------+
|       VEHÍCULO       |
+----------+-----------+
           |
           v
+----------------------+
|    Sensor HC-SR04    |
+----------+-----------+
           |
           v
+----------------------+
|        ESP32         |
+----------+-----------+
           |
          Wi-Fi
           |
           v
+----------------------+
|    MQTT / Mosquitto  |
+----------+-----------+
           |
           v
+----------------------+
|   Spring Boot API    |
+----------+-----------+
           |
           v
+----------------------+
|     PostgreSQL       |
+----------+-----------+
           |
           v
+----------------------+
|      Dashboard       |
+----------------------+
~~~

## Componentes principales

### Hardware

- ESP32
- HC-SR04
- LEDs
- Resistencias
- Protoboard
- Cables Dupont
- Fuente de alimentación

### Software

- Arduino IDE
- Mosquitto
- Spring Boot
- PostgreSQL
- Frontend web
- Tecnologías de comunicación
- Wi-Fi
- MQTT
- HTTP/REST

## Herramientas de desarrollo

- Git
- GitHub

## Créditos de imágenes

- Fotografía de portada: Arjun Myanger, Unsplash.
