# `BluetoothSerial.h`

**`BluetoothSerial.h`** en el ESP32, que es la librería que permite usar el Bluetooth clásico (SPP – Serial Port Profile) para comunicar el ESP32 con otros dispositivos vía Bluetooth como si fuera un puerto serie.
## 1️⃣ Introducción

- `BluetoothSerial.h` solo funciona en ESP32, no en ESP8266.

- Permite enviar y recibir datos mediante Bluetooth clásico (no BLE).

- Emula un puerto serie (Serial) sobre Bluetooth.

  > Muy útil para enviar datos desde un móvil, PC u otro ESP32 sin cables.

## 2️⃣ Declaración y uso básico
```cpp
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;  // Crear objeto BluetoothSerial

void setup() {
  Serial.begin(115200);          // Puerto serie para depuración
  SerialBT.begin("ESP32_BT");    // Inicializa Bluetooth con nombre
  Serial.println("Bluetooth iniciado. Buscando dispositivos...");
}

void loop() {
  if (SerialBT.available()) {            // Si hay datos recibidos por BT
    char c = SerialBT.read();            // Leer un carácter
    Serial.print(c);                     // Mostrarlo por el puerto serie
    SerialBT.write(c);                   // Devolverlo (eco)
  }
}
```
## 3️⃣ Funciones principales

| Función                          | Descripción                                                                                                |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `SerialBT.begin(name)`           | Inicia el Bluetooth con el nombre indicado (visible para otros dispositivos).                              |
| `SerialBT.begin(name, isMaster)` | Inicia Bluetooth y define si el ESP32 actuará como master (conectará a otros) o slave (espera conexiones). |
| `SerialBT.available()`           | Devuelve el número de bytes disponibles para leer.                                                         |
| `SerialBT.read()`                | Lee un byte recibido.                                                                                      |
| `SerialBT.readString()`          | Lee todos los datos disponibles y los devuelve como `String`.                                              |
| `SerialBT.write(byte)`           | Envía un byte por Bluetooth.                                                                               |
| `SerialBT.write(buffer, size)`   | Envía un arreglo de bytes.                                                                                 |
| `SerialBT.println(data)`         | Envía datos y un salto de línea.                                                                           |
| `SerialBT.connected()`           | Devuelve `true` si hay un dispositivo conectado.                                                           |
| `SerialBT.end()`                 | Finaliza la conexión y apaga Bluetooth.                                                                    |
