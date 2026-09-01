# Comunicación IoT

Esta sección describe las tecnologías utilizadas para la comunicación entre los dispositivos IoT y el servidor.

---

## Wi-Fi

### Descripción

Wi-Fi es una tecnología de comunicación inalámbrica que permite conectar dispositivos a una red.

### Función en SmartPark

El ESP32 utilizará Wi-Fi para comunicarse con el servidor y transmitir la información obtenida de los sensores.

```text
+----------------+
|     ESP32      |
+-------+--------+
        |
       Wi-Fi
        |
        v
+----------------+
|     Router     |
+-------+--------+
        |
        v
+----------------+
|    Servidor    |
+----------------+
```