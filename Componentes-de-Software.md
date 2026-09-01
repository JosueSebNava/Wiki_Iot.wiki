# Componentes de Software

Esta sección describe las tecnologías de software utilizadas para desarrollar SmartPark.

## Arduino IDE

### Descripción

Arduino IDE es un entorno de desarrollo utilizado para programar microcontroladores compatibles con el ecosistema Arduino.

### Función en SmartPark

Se utiliza para desarrollar el firmware del ESP32. El programa se encarga de:

- Inicializar los sensores.
- Realizar las mediciones.
- Determinar el estado de los espacios.
- Conectarse a la red Wi-Fi.
- Publicar información mediante MQTT.

## Mosquitto

### Descripción

Mosquitto es un broker MQTT de código abierto. Un broker funciona como intermediario entre los dispositivos que publican información y los dispositivos que reciben dicha información.

### Función en SmartPark

Mosquitto recibe los mensajes enviados por el ESP32 y permite que el backend pueda recibirlos.

Flujo básico:

ESP32 → MQTT Publish → Mosquitto → MQTT Subscribe → Backend

## Spring Boot

### Descripción

Spring Boot es un framework para desarrollar aplicaciones backend con Java.

### Función en SmartPark

Se utiliza para procesar los datos recibidos, proporcionar servicios para el dashboard y comunicarse con la base de datos PostgreSQL.

## PostgreSQL

### Descripción

PostgreSQL es un sistema gestor de bases de datos relacional y de código abierto.

### Función en SmartPark

Almacena la información de los espacios de estacionamiento, sus estados y los datos recibidos del sistema.

## Frontend web

### Descripción

El frontend web es la parte visual de la aplicación que utiliza el usuario.

### Función en SmartPark

Muestra el estado actualizado de los espacios de estacionamiento y permite consultar la información proporcionada por el backend.

## Wi-Fi

Wi-Fi permite conectar de forma inalámbrica el ESP32 con la red del sistema.

### Función en SmartPark

Transporta la información obtenida por los sensores desde el ESP32 hasta el servidor.

## MQTT

MQTT es un protocolo de comunicación ligero diseñado para dispositivos IoT.

### Función en SmartPark

Permite enviar los datos del ESP32 al broker Mosquitto de manera eficiente.

## HTTP/REST

HTTP/REST permite la comunicación entre el frontend y el backend.

### Función en SmartPark

Permite consultar los datos procesados por Spring Boot para mostrarlos en el dashboard.

Para conocer el flujo completo de comunicación, consulta la página [Comunicación IoT](Comunicaci%C3%B3n-IoT).