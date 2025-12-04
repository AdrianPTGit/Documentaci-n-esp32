#
### 📘 Wire.h – Funciones más usadas
| Función                           | Descripción                                |
|----------------------------------|--------------------------------------------|
| `Wire.begin()`                   | Inicializa el I2C.                         |
| `Wire.beginTransmission(addr)`   | Comienza la transmisión a un dispositivo.  |
| `Wire.write(data)`               | Envía datos por I2C.                       |
| `Wire.endTransmission()`         | Finaliza la transmisión.                   |
| `Wire.requestFrom(addr, bytes)`  | Solicita datos de un dispositivo.          |
| `Wire.read()`                    | Lee un byte recibido.                      |
