# Componentes de Software

Esta sección describe las tecnologías de software utilizadas para desarrollar SmartPark.

---

## Arduino IDE

### Descripción

Arduino IDE es un entorno de desarrollo utilizado para programar microcontroladores compatibles con el ecosistema Arduino.

### Función en SmartPark

Será utilizado para desarrollar el firmware del ESP32.

El programa se encargará de:

1. Inicializar los sensores.
2. Realizar las mediciones.
3. Determinar el estado de los espacios.
4. Conectarse a la red Wi-Fi.
5. Publicar información mediante MQTT.

---

## Mosquitto

### Descripción

Mosquitto es un broker MQTT de código abierto.

Un broker MQTT funciona como intermediario entre los dispositivos que publican información y los dispositivos que reciben dicha información.

### Función en SmartPark

Mosquitto recibirá los mensajes enviados por los ESP32 y permitirá que el backend pueda recibirlos.

```text
ESP32
  |
  | MQTT Publish
  v
Mosquitto
  |
  | MQTT Subscribe
  v
Backend