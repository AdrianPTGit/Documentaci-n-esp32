## 1️⃣`Wifi.h`
> **`WiFi.h`** es la librería principal del ESP32 para manejar conexiones Wi-Fi, tanto en modo estación (STA) como punto de acceso (AP), o incluso combinando ambos.

- **Modo `STA` (Station):** El ESP32 se conecta a un router como cliente.

- **Modo `AP` (Access Point):** El ESP32 crea su propia red Wi-Fi para que otros dispositivos se conecten.

- **Modo `STA` + `AP`:** Ambos modos al mismo tiempo.

## 2️⃣ Principales funciones
> Conexión a una red Wi-Fi (`STA`)

```cpp
#include <WiFi.h>

const char* ssid = "TU_SSID";
const char* password = "TU_PASSWORD";

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);  // Conecta a la red

  while (WiFi.status() != WL_CONNECTED) {  // Espera hasta conectarse
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nConectado!");
  Serial.println(WiFi.localIP());  // Muestra la IP asignada
}

void loop() {
  // Aquí tu código principal
}
```

### 📘 WiFi.h – Funciones más usadas
| Función               | Descripción                                          |
|----------------------|------------------------------------------------------|
| `WiFi.begin(ssid, pass)` | Conecta el ESP32 a una red WiFi.                  |
| `WiFi.status()`      | Devuelve el estado actual del WiFi.                  |
| `WiFi.localIP()`     | Obtiene la IP asignada.                              |
| `WiFi.disconnect()`  | Desconecta del WiFi.                                 |
| `WiFi.softAP(ssid, pass)` | Crea un punto de acceso WiFi.                   |
| `WiFi.softAPIP()`    | Devuelve la IP del punto de acceso.                  |


### Modo Punto de Acceso (AP)

```cpp
#include <WiFi.h>

const char* ssid = "MiESP32";
const char* password = "12345678";

void setup() {
  Serial.begin(115200);
  WiFi.softAP(ssid, password);  // Crea una red Wi-Fi
  Serial.println("AP creado");
  Serial.println(WiFi.softAPIP()); // IP del ESP32 en modo AP
}

void loop() {}

```
#### 📘 Funciones clave AP:
| Función                       | Descripción                                                 |
| ----------------------------- | ----------------------------------------------------------- |
| `WiFi.softAP(ssid, password)` | Crea una red Wi-Fi para que otros dispositivos se conecten. |
| `WiFi.softAPIP()`             | Devuelve la IP del ESP32 en modo AP.                        |
| `WiFi.softAPgetStationNum()`  | Número de dispositivos conectados al AP.                    |


## Escaneo de redes Wi-Fi

``` cpp
int n = WiFi.scanNetworks();
Serial.println("Redes encontradas:");
for (int i = 0; i < n; ++i) {
  Serial.print(WiFi.SSID(i));
  Serial.print(" (");
  Serial.print(WiFi.RSSI(i));
  Serial.println(" dBm)");
}
```
#### 📘 Funciones clave de escaneo:

| Función                  | Descripción                              |
| ------------------------ | ---------------------------------------- |
| `WiFi.scanNetworks()`    | Devuelve el número de redes disponibles. |
| `WiFi.SSID(i)`           | Nombre de la i-ésima red detectada.      |
| `WiFi.RSSI(i)`           | Potencia de señal de la i-ésima red.     |
| `WiFi.encryptionType(i)` | Tipo de encriptación de la red.          |

#### 📘 Otras funciones útiles
| Función                       | Descripción                                            |
| ----------------------------- | ------------------------------------------------------ |
| `WiFi.disconnect()`           | Desconecta de la red actual.                           |
| `WiFi.mode(WIFI_STA)`         | Cambia el modo del ESP32 (STA, AP o STA+AP).           |
| `WiFi.setHostname("MiESP32")` | Define un nombre para el dispositivo en la red.        |
| `WiFi.persistent(true)`       | Guarda la configuración Wi-Fi en la memoria del ESP32. |
