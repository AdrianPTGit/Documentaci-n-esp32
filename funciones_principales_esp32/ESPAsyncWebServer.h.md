### 📘 Métodos de ESPAsyncWebServer.h
| Método                                   | Descripción                                             |
|-----------------------------------------|---------------------------------------------------------|
| `AsyncWebServer server(port)`           | Crea un servidor en el puerto indicado.               |
| `server.on(url, HTTP_GET, handler)`     | Define handler para peticiones GET.                    |
| `server.on(url, HTTP_POST, handler)`    | Define handler para peticiones POST.                   |
| `server.onNotFound(handler)`            | Handler para URLs no encontradas (404).                |
| `server.onFileUpload(handler)`          | Maneja subida de archivos.                              |
| `server.onRequestBody(handler)`         | Maneja el body de la petición.                          |
| `request->send(code, type, content)`    | Envía respuesta HTTP al cliente.                        |
| `server.serveStatic(url, FS, path)`     | Sirve archivos estáticos desde un sistema de archivos.  |
| `server.begin()`                        | Inicia el servidor.                                     |
| `server.end()`                          | Detiene el servidor.                                    |
| `server.addHandler(handler)`            | Añade un handler personalizado.                         |
| `server.reset()`                        | Reinicia todas las rutas definidas.                     |
