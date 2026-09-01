# Comunicación IoT

Esta sección describe las tecnologías utilizadas para la comunicación entre los dispositivos IoT y el servidor.

## Wi-Fi

### Descripción

Wi-Fi es una tecnología de comunicación inalámbrica que permite conectar dispositivos a una red.

### Función en SmartPark

El ESP32 utilizará Wi-Fi para comunicarse con el servidor y transmitir la información obtenida de los sensores.

<img width="1200" height="700" alt="Topología Wi-Fi de SmartPark" src="https://github.com/user-attachments/assets/f25ec786-87e6-4223-9c78-bcbd7cc9b824" />

## MQTT

### Descripción

MQTT es un protocolo ligero de publicación y suscripción utilizado para intercambiar mensajes entre los ESP32, Mosquitto y el backend.

### Función en SmartPark

Cada ESP32 publicará el estado de su espacio. Mosquitto recibirá los mensajes y los distribuirá a los servicios suscritos, como el backend y el dashboard.

<img width="1200" height="700" alt="Comunicación MQTT de SmartPark" src="https://github.com/user-attachments/assets/452cc864-e436-4def-8750-861ad9eac004" />

~~~text
Tópico de ejemplo: smartpark/espacio/01
Payload: {"espacio": "01", "ocupado": true}
~~~
