# SmartPark - Wiki

Bienvenido a la Wiki de **SmartPark**, un sistema de estacionamiento inteligente basado en tecnologías IoT.

## Descripción

SmartPark es un sistema diseñado para monitorear en tiempo real la disponibilidad de espacios de estacionamiento mediante sensores conectados a microcontroladores ESP32.

Los datos obtenidos por los sensores serán transmitidos mediante una red Wi-Fi utilizando el protocolo MQTT. Posteriormente, serán procesados y almacenados en un servidor para que puedan ser consultados mediante una interfaz web.

## Problema que resuelve

En los estacionamientos convencionales, los usuarios deben buscar manualmente un espacio disponible. Esto puede provocar pérdida de tiempo, congestión y un uso poco eficiente de los espacios.

SmartPark automatiza la detección de vehículos y muestra la disponibilidad de cada espacio en tiempo real.

## Objetivo

Desarrollar un prototipo de estacionamiento inteligente capaz de detectar automáticamente si un espacio se encuentra disponible u ocupado y mostrar esta información en una interfaz digital.

## Funcionamiento general

El funcionamiento del sistema se divide en las siguientes etapas:

1. El sensor HC-SR04 detecta la presencia o ausencia de un vehículo.
2. El ESP32 recibe la información del sensor.
3. El ESP32 determina el estado del espacio.
4. La información se transmite mediante Wi-Fi.
5. MQTT permite la comunicación entre los dispositivos y el servidor.
6. El backend procesa la información.
7. Los datos son almacenados en PostgreSQL.
8. El dashboard muestra el estado actual del estacionamiento.

## Arquitectura general

Vehículo → Sensor HC-SR04 → ESP32 → Wi-Fi → MQTT/Mosquitto → Spring Boot API → PostgreSQL → Dashboard

## Componentes principales

### Hardware

- ESP32
- Sensor HC-SR04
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
- Wi-Fi
- MQTT
- HTTP/REST

## Herramientas de desarrollo

- Git
- GitHub

## Navegación

- [Componentes de Hardware](Componentes-de-Hardware)
- [Componentes de Software](Componentes-de-Software)
- [Comunicación IoT](Comunicaci%C3%B3n-IoT)