# Monitor IoT con ESP32 (Wokwi + ThingSpeak)

Sistema IoT simulado en Wokwi que mide temperatura, humedad y luminosidad, envía los datos por Internet a ThingSpeak y controla automáticamente un LED según las mediciones.

## Objetivo

Diseñar y programar un sistema IoT con un ESP32 que:

- Monitoree variables del ambiente con dos sensores.
- Transmita la información a la nube (ThingSpeak) por WiFi.
- Controle automáticamente un actuador (LED) según las mediciones.

## Componentes utilizados

| Componente | Función |
|---|---|
| ESP32 DevKit | Microcontrolador con WiFi |
| DHT22 | Sensor de temperatura y humedad |
| Módulo LDR (fotorresistencia) | Sensor de luminosidad (salida analógica AO) |
| LED rojo | Actuador |
| Resistor de 220 Ω | Limita la corriente del LED |

### Conexiones

| Componente | Pin del componente | Pin del ESP32 |
|---|---|---|
| DHT22 | VCC | 3V3 |
| DHT22 | SDA | GPIO 15 |
| DHT22 | GND | GND |
| Módulo LDR | VCC | 3V3 |
| Módulo LDR | AO | GPIO 34 |
| Módulo LDR | GND | GND |
| LED | Ánodo (A), a través del resistor de 220 Ω | GPIO 13 |
| LED | Cátodo (C) | GND |

El pin DO del módulo LDR no se utiliza.

![Circuito en Wokwi](docs/circuito.png)

## Funcionamiento general

1. El ESP32 se conecta a la red WiFi simulada de Wokwi (`Wokwi-GUEST`).
2. Cada **2 segundos** lee la temperatura, la humedad y la luminosidad (el valor del LDR se convierte a lux).
3. Con esas mediciones decide si enciende o apaga el LED.
4. Cada **30 segundos** envía cuatro variables a ThingSpeak en una sola petición.
5. En el monitor serie se muestran las lecturas y el resultado del envío (`Enviado OK` si el servidor responde HTTP 200).

Los intervalos se controlan con `millis()`; no se usa `delay()` dentro de `loop()`.

### Variables enviadas a ThingSpeak

| Campo | Variable |
|---|---|
| Field 1 | Temperatura (°C) |
| Field 2 | Humedad (%) |
| Field 3 | Luminosidad (lux) |
| Field 4 | Estado del LED (1 = encendido, 0 = apagado) |

## Condiciones de activación del actuador

El LED se enciende cuando se cumple **cualquiera** de estas condiciones:

- Temperatura **mayor o igual a 30 °C**.
- Luminosidad **menor o igual a 100 lux**.

Se apaga cuando la condición correspondiente deja de cumplirse con un margen (histéresis), para evitar que parpadee cerca del límite:

- La condición de calor se desactiva con temperatura **menor o igual a 28 °C**.
- La condición de poca luz se desactiva con luminosidad **mayor o igual a 150 lux**.

El LED permanece encendido mientras alguna de las dos condiciones siga activa.

## Configuración de ThingSpeak

1. Crear una cuenta en [thingspeak.com](https://thingspeak.com).
2. Ir a **Channels → My Channels → New Channel**.
3. Completar los campos con el tilde marcado, en este orden:
   - Field 1: `Temperatura`
   - Field 2: `Humedad`
   - Field 3: `Luminosidad`
   - Field 4: `LED`
4. Guardar con **Save Channel**.
5. Copiar el **Channel ID** y, en la pestaña **API Keys**, la **Write API Key**.
6. Agregar gráficos con **Add Visualizations → Line Chart** (al menos uno para temperatura y otro para luminosidad).
7. Para compartir el canal, en la pestaña **Sharing** elegir *Share channel view with everyone*.

![Gráficos en ThingSpeak](docs/thingspeak.png)

## Instrucciones para ejecutar la simulación

1. Crear un proyecto nuevo de **ESP32** en [wokwi.com](https://wokwi.com).
2. Reemplazar el contenido de `sketch.ino` y de `diagram.json` por los de este repositorio.
3. Agregar las librerías de `libraries.txt` (pestaña `libraries.txt` o *Library Manager*).
4. Crear un archivo llamado `credenciales.h`, copiando el contenido de `credenciales.h.example`, y completar:
   - `channelID`: el Channel ID de tu canal.
   - `apiKey`: la Write API Key de tu canal.
5. Ejecutar la simulación con el botón verde.
6. En el monitor serie debe aparecer `Conectado!` y luego `Enviado OK` cada 30 segundos. Los gráficos de ThingSpeak se actualizan con cada envío.

Para probar el actuador, hacer clic en el DHT22 y subir la temperatura a 30 °C o más, o hacer clic en el módulo LDR y bajar la luz.

![Monitor serie](docs/monitor-serie.png)

## Archivos del repositorio

| Archivo | Descripción |
|---|---|
| `sketch.ino` | Código fuente (Arduino/C++) |
| `diagram.json` | Circuito de Wokwi |
| `libraries.txt` | Librerías necesarias |
| `credenciales.h.example` | Plantilla de credenciales (con valores de ejemplo) |
| `.gitignore` | Excluye `credenciales.h` del repositorio |

## Seguridad

El archivo `credenciales.h` contiene la Write API Key de ThingSpeak y **no se sube a GitHub** (está en el `.gitignore`). Para usar el proyecto, copiar `credenciales.h.example` como `credenciales.h` y completar los datos propios.

## Enlaces

- Proyecto en Wokwi: *(pegar el enlace)*
- Canal de ThingSpeak: *(pegar el enlace)*
