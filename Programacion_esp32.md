# 1. Estructura básica de un programa ESP32

```cpp
// ==== Inclusión de librerías opcionales ====
#include <WiFi.h>          // Solo si usas WiFi
#include <BluetoothSerial.h> // Solo si usas Bluetooth, etc.

// ==== Declaración de variables globales ====
int contador = 0;
const int pinLED = 2;   // GPIO 2 (LED integrado en muchas placas)

// ==== Configuración inicial ====
void setup() {
  Serial.begin(115200);     // Iniciar puerto serie
  pinMode(pinLED, OUTPUT);  // Configurar pin como salida

  // Ejemplo: conectar al WiFi
  // WiFi.begin("SSID", "password");
  // while (WiFi.status() != WL_CONNECTED) {
  //   delay(500);
  //   Serial.print(".");
  // }
  // Serial.println("Conectado al WiFi!");
}

// ==== Bucle principal ====
void loop() {
  digitalWrite(pinLED, HIGH);   // Encender LED
  delay(500);                   // Esperar 0.5 seg

  digitalWrite(pinLED, LOW);    // Apagar LED
  delay(500);                   // Esperar 0.5 seg

  contador++;
  Serial.println(contador);     // Mostrar contador por Serial
}
```

# 2. Explicación de cada parte
## 2.1. Librerías

- Opcionales. Aportan funcionalidades extra:

```cpp
#include <WiFi.h>
#include <BluetoothSerial.h>
#include <Wire.h>
#include <ESP32Servo.h>
```

## 2.2. Variables globales

- Definen lo que usarán `setup()` y `loop()`:

```cpp
int contador;
const int pinLED = 2;
```

## 2.3. `setup()`

> Se ejecuta una sola vez al encender o resetear la placa.

- Aquí configuras:

  - Baud rate para Serial

  - Pines de entrada/salida

  - Conexión a WiFi / Bluetooth

  - Sensores

  - Configurar timers, interrupciones, etc.

## 2.4. `loop()`

> Se ejecuta en bucle infinito.

- Aquí pones:

  - ógica del programa

  - Lectura de sensores

  - Acciones como encender motores, LED, enviar datos

  - Comunicación con Internet

  - Lógica de estados

# 3. Librerías principales del ESP32

> Estas vienen incluidas al instalar el soporte de ESP32 en Arduino IDE:

| Librería                                         | Uso                                                       |
| ------------------------------------------------ | --------------------------------------------------------- |
| **[WiFi.h](funciones_principales_esp32/WiFi.h.md)`**                                       | Conexión WiFi (modo STA/AP, cliente/servidor).            |
| **[BluetoothSerial.h](funciones_principales_esp32/BluetoothSerial.h.md)**                            | Bluetooth clásico (Serial BT).                            |
|  **[BLEDevice.h, BLEServer.h, BLEUtils.h](funciones_principales_esp32/BLEDevice_BLEServer_BLEUtils.md)**| BLE (Bluetooth Low Energy).                               |
| **[ESPmDNS.h](funciones_principales_esp32/ESPmDNS.h.md)**                                    | DNS local (mDNS) para usar nombres tipo `esp32.local`.    |
| **[WiFiClient.h](funciones_principales_esp32/WiFiClient.h.md)**                        | Cliente TCP/IP usando WiFi.                               |
| **[WiFiAP.h](funciones_principales_esp32/WiFiAP.h.md)**                                     | Crear punto de acceso WiFi.                               |
| **[HTTPClient.h](funciones_principales_esp32/HTTPClient.h.md)**                                 | Realizar peticiones HTTP (GET/POST).                      |
| **[WebServer.h](funciones_principales_esp32/WebServer.h.md)**                                  | Servidor Web simple integrado.                            |
| **`ESPAsyncWebServer.h`**                          | Servidor web mejorado, asincrónico. *(se instala aparte)* |
| **[esp_task_wdt.h](funciones_principales_esp32/esp_task_wdt.h.md)**                               | Watchdog del ESP32.                                       |
| **[esp_system.h](funciones_principales_esp32/esp_system.h.md)**                                 | Info del sistema, reset, chip ID, etc.                    |
| **[SPI.h](funciones_principales_esp32/SPI.h.md)**                                        | Comunicación SPI.                                         |
| **[Wire.h](funciones_principales_esp32/Wire.h_(I2C).md)**                                      | I²C.                                                      |
| **[FS.h](funciones_principales_esp32/LittleFS.h.md)**                                         | Sistema de archivos genérico.                             |
| **[SPIFFS.h](funciones_principales_esp32/SPI.h.md)**                                     | Sistema de archivos SPIFFS.                               |
| **[LittleFS.h](funciones_principales_esp32/LittleFS.h.md)**                                   | Alternativa moderna a SPIFFS.                             |
| **[driver/adc.h](funciones_principales_esp32/adc.h.md)**                                 | Control avanzado del ADC.                                 |
| **[driver/gpio.h](funciones_principales_esp32/driver_gpio.h.md)**                                | Control de GPIO a bajo nivel.                             |

# 4. 🔌 Librerías externas comunes.

> hay que instalarlas por Library Manager

### 4.1. 📟 Pantallas / LCD / OLED
| Librería            | Uso                                |
|--------------------|-------------------------------------|
| `Adafruit SSD1306`   | Pantallas OLED 128×64.              |
| `Adafruit GFX`       | Gráficos básicos para OLED/TFT.     |
| `TFT_eSPI`           | Pantallas TFT rápidas para ESP32.   |
| `LiquidCrystal_I2C`  | Pantallas LCD 16x2/20x4 por I2C.    |

### 4.2. 🧭 Sensores
| Librería              | Sensor                        |
|-----------------------|-------------------------------|
| `DHT sensor library`    | DHT11 / DHT22.                |
| `Adafruit BME280`       | Temp, humedad, presión.       |
| `Adafruit BMP280`       | Barómetro.                    |
| `OneWire`               | Sensores DS18B20.             |
| `DallasTemperature`     | Gestión DS18B20.              |
| `Adafruit MPU6050`      | Acelerómetro/giroscopio.      |
| `Adafruit TSL2561 `     | Sensor de luz.                |

### 4.3. ⚙️ Motores / Servos
| Librería             | Uso                                |
|----------------------|-------------------------------------|
| `ESP32Servo`           | Control de servos con ESP32.        |
| `AccelStepper`         | Motores paso a paso.                |
| `Adafruit Motor Shield` | Shield motores DC/stepper.         |

### 4.4. 🌐 Comunicaciones
| Librería             | Uso                                    |
|----------------------|-----------------------------------------|
| PubSubClient`         | MQTT (conexión a brokers).              |
| `WebSocketsServer`     | WebSockets en servidor.                 |
| `ArduinoJson`          | Parsear/crear JSON (muy usada).         |
| `ESPAsyncWebServer`    | Servidor web asincrónico.               |

### 4.5. 🧠 Memoria / Almacenamiento
| Librería       | Uso                                      |
|----------------|-------------------------------------------|
| `Preferences.h`  | Guardar configuración en flash (NVS).      |
| `SPIFFS.h`       | Guardar archivos (deprecated pero funciona). |
| `LittleFS.h`     | Reemplazo moderno a SPIFFS.               |
| `SD.h`           | Lectura/escritura en tarjetas SD.         |

### 4.6. 🎮 Especializadas / Avanzadas
| Librería       | Uso                                         |
|----------------|----------------------------------------------|
| `FastLED`        | Tiras LED RGB (WS2812, Neopixel).            |
| `ESP32Cam`       | Control de la cámara en módulos ESP32-CAM.   |
| `ESP32PWM`       | Control PWM avanzado.                        |
| `AsyncTCP`       | TCP asincrónico para proyectos web rápidos.  |