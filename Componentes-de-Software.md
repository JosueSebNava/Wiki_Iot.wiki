# Componentes de Software

Esta sección describe las tecnologías de software utilizadas para desarrollar SmartPark.

## Arduino IDE

<img width="960" height="590" alt="Arduino IDE con el ejemplo Blink" src="https://github.com/user-attachments/assets/0073c125-80ce-40a2-b9bf-a85fe7809069" />

> **Descripción:** Captura del entorno Arduino IDE mostrando el ejemplo Blink. Este entorno se utiliza para escribir, compilar y cargar el firmware en el ESP32.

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

<img width="339" height="68" alt="Logotipo de Eclipse Mosquitto" src="https://github.com/user-attachments/assets/e9acfa84-a247-4e58-b829-c0da69d8ae28" />

> **Descripción:** Mosquitto es un broker MQTT que recibe y distribuye los mensajes publicados por los dispositivos del sistema.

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

> **Descripción:** La maqueta representa la interfaz web que consulta el backend y muestra al usuario el estado de los espacios de estacionamiento.

> La imagen es una maqueta visual; los valores mostrados son ilustrativos.


## Spring Boot

<img width="960" height="960" alt="Logotipo de Spring Boot" src="https://github.com/user-attachments/assets/2a14d209-2be2-4bb2-aff9-e387710562ef" />

> **Descripción:** Spring Boot es un framework de Java utilizado para construir el backend, exponer servicios y procesar la información recibida de los dispositivos.

## PostgreSQL

<img width="576" height="594" alt="Logotipo de PostgreSQL" src="https://github.com/user-attachments/assets/7b0c2610-966d-4ea1-bf79-de962186561c" />

> **Descripción:** PostgreSQL es el sistema gestor de base de datos donde se pueden almacenar los espacios, mediciones, estados e información histórica de SmartPark.

## Herramientas de desarrollo

### Git

<img width="960" height="401" alt="Logotipo de Git" src="https://github.com/user-attachments/assets/fcb2808e-dab4-4852-b36b-8607244deec4" />

> **Descripción:** Git es el sistema de control de versiones utilizado para registrar cambios, trabajar con ramas y recuperar versiones del proyecto.

### GitHub

<img width="560" height="560" alt="Logotipo de GitHub" src="https://github.com/user-attachments/assets/9ad2874d-08c0-4e9d-a78e-f4dbdf941f0c" />

> **Descripción:** GitHub es la plataforma donde se aloja el repositorio, se administra la wiki y se facilita la colaboración sobre el proyecto.

## Créditos de imágenes

- [Arduino IDE 2.x Blink](https://commons.wikimedia.org/wiki/File:Arduino-IDE-2x-Blink.png) — Damp11113, CC0, Wikimedia Commons.
- Logotipo de Eclipse Mosquitto — recurso oficial del proyecto [Eclipse Mosquitto](https://github.com/eclipse-mosquitto/mosquitto/tree/master/logo).
- [Logotipo de Spring Boot](https://commons.wikimedia.org/wiki/File:Spring_Boot.svg) — Pivotal Software, Inc., CC BY-SA 2.0, Wikimedia Commons.
- [Logotipo de PostgreSQL](https://commons.wikimedia.org/wiki/File:Postgresql_elephant.svg) — PostgreSQL Global Development Group, licencia BSD.
- [Logotipo de Git](https://commons.wikimedia.org/wiki/File:Git-logo.svg) — Jason Long, CC BY 3.0, Wikimedia Commons.
- Logotipo de GitHub — recurso oficial de GitHub; sujeto a sus directrices de marca.
