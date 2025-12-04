### 📘 Métodos de WiFiClient.h
| Método                     | Descripción                                         |
|-----------------------------|-----------------------------------------------------|
| `client.connect(server, port)` | Conecta a un servidor TCP/IP. Devuelve true/false. |
| `client.connected()`        | Comprueba si la conexión sigue activa.             |
| `client.print(data)`        | Envía datos como texto.                             |
| `client.println(data)`      | Envía datos con salto de línea.                     |
| `client.write(buf, len)`    | Envía datos binarios.                               |
| `client.available()`        | Devuelve el número de bytes listos para leer.      |
| `client.read()`             | Lee un byte.                                        |
| `client.read(buf, len)`     | Lee varios bytes a un buffer.                       |
| `client.readString()`       | Lee datos como String.                               |
| `client.stop()`             | Cierra la conexión.                                 |
| `client.setTimeout(seconds)`| Configura timeout de lectura.                        |
| `client.flush()`            | Descarta datos pendientes de lectura.               |
