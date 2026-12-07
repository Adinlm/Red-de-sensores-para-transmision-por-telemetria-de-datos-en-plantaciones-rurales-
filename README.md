# Red de sensores LoRa para telemetría rural

Tesis de Ingeniería Civil Informática, Universidad San Sebastián (2020), desarrollada con apoyo del laboratorio MakeIT. El prototipo recoge datos ambientales en una plantación y los lleva a un punto de lectura sin depender de que cada sensor tenga acceso directo a Internet.

## Cómo funciona

```mermaid
flowchart LR
    A["Sensores HiGrow · ESP32<br/>Temperatura, humedad del aire y del suelo"] -->|Wi-Fi local| B["Heltec LoRa32 emisor<br/>Recibe y etiqueta por sensor"]
    B -->|LoRa punto a punto| C["Heltec LoRa32 receptor<br/>Separa datos por sensor"]
    C -->|Wi-Fi local| D["Navegador<br/>Tabla de lecturas"]
```

**Mi aporte.** Diseñé y programé en C++ (Arduino/ESP32) el recorrido de las lecturas: captura en los HiGrow, envío por Wi-Fi al primer Heltec, identificación de cada sensor en los paquetes LoRa y reconstrucción de las lecturas en el receptor para mostrarlas en una página web.

## Qué aprendí en las pruebas

Probé el recorrido completo con tres sensores. El tramo LoRa alcanzó aproximadamente **1 km en una prueba urbana**, con señal débil (−120 dBm) y algunas lecturas intermitentes. En una prueba exterior separada, el tramo Wi-Fi entre sensores y emisor empezó a perder paquetes alrededor de **22 m**. La lección: el largo alcance del enlace LoRa no elimina el límite de cobertura del Wi-Fi local. Son resultados del prototipo en esas condiciones, no garantías de alcance.

[Leer la memoria completa](https://docs.google.com/document/d/1pMi-GTCx2iYEBd2H8q4eNdH5N4wzq6ir/edit?usp=sharing)
