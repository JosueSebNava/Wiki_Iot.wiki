# Comunicación IoT

Esta sección describe las tecnologías utilizadas para la comunicación entre los dispositivos IoT y el servidor.

## Flujo general de comunicación

El sistema utiliza diferentes tecnologías para transmitir la información desde el sensor hasta la interfaz web:

1. El sensor HC-SR04 mide la distancia y detecta la presencia de un vehículo.
2. El ESP32 interpreta la medición y determina si el espacio está libre u ocupado.
3. El ESP32 se conecta a la red mediante Wi-Fi.
4. Los datos se envían utilizando el protocolo MQTT.
5. Mosquitto recibe y distribuye los mensajes MQTT.
6. El backend desarrollado con Spring Boot procesa la información.
7. PostgreSQL almacena los datos.
8. El frontend consulta el backend mediante HTTP/REST.
9. El dashboard muestra el estado actualizado de los espacios.

## Wi-Fi

### Descripción

Wi-Fi es una tecnología de comunicación inalámbrica que permite conectar dispositivos a una red.

### Función en SmartPark

El ESP32 utiliza Wi-Fi para comunicarse con el servidor y transmitir la información obtenida de los sensores.

Flujo de conexión:

ESP32 → Wi-Fi → Router → Servidor

## MQTT

### Descripción

MQTT es un protocolo de comunicación ligero basado en el modelo publicador/suscriptor. Es adecuado para dispositivos IoT porque utiliza mensajes pequeños y requiere pocos recursos.

### Función en SmartPark

El ESP32 publica el estado de los espacios y el backend recibe esa información mediante una suscripción.

## Mosquitto

### Descripción

Mosquitto es el broker MQTT utilizado para gestionar los mensajes entre los dispositivos y el backend.

### Función en SmartPark

Recibe los mensajes publicados por el ESP32 y los distribuye a los servicios que están suscritos.

Flujo básico:

ESP32 → MQTT Publish → Mosquitto → MQTT Subscribe → Backend

## Backend y HTTP/REST

Spring Boot procesa la información recibida mediante MQTT y la almacena en PostgreSQL. Después, el frontend consulta esa información mediante servicios HTTP/REST.

## Arquitectura de comunicación

ESP32 → Wi-Fi → MQTT/Mosquitto → Spring Boot → PostgreSQL → HTTP/REST → Dashboard