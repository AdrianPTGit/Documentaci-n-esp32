# Introducción al ESP32

El **ESP32** es una familia de microcontroladores de la empresa **Espressif Systems**. Su analogía más clara es la de un *ESP8266 con esteroides*, ya que incluye WiFi, Bluetooth y otras características avanzadas.

Si eres nuevo en el tema, la cantidad de fabricantes que trabajan sobre esta plataforma y la información dispersa puede ser abrumadora. Por ello, en este artículo podrás conocer todas sus cualidades y elegir la **placa de desarrollo** que más te convenga.

También aprenderás a diferenciar las distintas presentaciones del ESP32, como por ejemplo:

- **Chips:** SoC, SIP  
- **Módulos**  
- **Placas de desarrollo**

---

## ESP32 frente a otros microcontroladores

El ESP32 es muy superior, en cuanto a capacidades, a un **Arduino UNO** y a un **ESP8266**. Sin embargo, esto no significa que sea ideal para cualquier proyecto, ya que para sacarle todo el potencial es recomendable un proyecto más complejo del que estamos acostumbrados.

---

## Arquitectura y características principales

En su diagrama de bloques se puede apreciar:

- Un **microprocesador de 32 bits** (dual core o single core).  
- **Comunicación inalámbrica:** WiFi y Bluetooth.  
- **Seguridad criptográfica por hardware**.  
- Un **coprocesador para modo de bajo consumo**.  
- Interfases periféricas como:
  - I2C  
  - SPI  
  - CAN  
  - PWM  
  - Entre otros

---

## Ejemplo de uso

Con un dispositivo ESP32 en su versión de **dos núcleos**, es posible realizar un proyecto que:

- Intercambie información con la nube  
- Y simultáneamente administre datos de un sensor de forma precisa  

Todo esto es lo que vamos a ver en este tutorial.

---

# ¿Qué es el ESP32?

El **ESP32** es una serie de **SoC** (*System on Chip*) y módulos de bajo costo y bajo consumo de energía, creados por **Espressif Systems**.

Esta nueva familia es la sucesora del conocido **ESP8266**, y su característica más notable es que, además de **Wi-Fi**, también soporta **Bluetooth**.

No te preocupes por los nombres que verás a continuación; más adelante se analizan cada una de estas variantes en detalle.

---

## Variantes de chips ESP32

La familia incluye los siguientes chips:

- **ESP32-D0WDQ6**
- **ESP32-D0WD**
- **ESP32-D2WD**
- **ESP32-S0WD**
- **ESP32-PICO-D4** (SiP – *System in Package*)

En esencia, todos ellos se basan en un microprocesador **Tensilica Xtensa LX6** (de uno o dos núcleos) con una frecuencia de operación de **hasta 240 MHz**.

---

## Integración y componentes internos

Los ESP32 poseen un alto nivel de integración. En su pequeño encapsulado se incluyen:

- Interruptores de antena  
- Balun de RF  
- Amplificador de potencia  
- Amplificador de recepción de bajo ruido  
- Filtros  
- Módulos de administración de energía  

Además, el ESP32 logra un **consumo de energía muy bajo** gracias a:

- Funciones de ahorro de energía  
- Sincronización de reloj  
- Múltiples modos de operación  

Todo esto convierte al ESP32 en una herramienta ideal para proyectos **alimentados por baterías** o aplicaciones **IoT**.

---

# ESP32 vs ESP8266

Como mencionamos, el **ESP32** es el sucesor del **ESP8266**. En otras palabras, puedes verlo como un *ESP8266 con esteroides*, ya que añade:

- Un **núcleo adicional**  
- **Wi-Fi más rápida**  
- Mayor número de **pines de entrada/salida**  
- Compatibilidad con **Bluetooth 4.2** y **Bluetooth Low Energy (BLE)**  

Además, el ESP32 incluye:

- **Pines táctiles** (sensibles al tacto) capaces de despertar al microcontrolador del modo *deep sleep*  
- **Sensor de efecto Hall** integrado  

Las versiones antiguas del ESP32 también incluían un **sensor de temperatura**, pero las versiones recientes ya no lo incorporan.

Aunque ambos modelos son extremadamente económicos, el ESP32 es algo más costoso, lo cual es razonable teniendo en cuenta todas las ventajas que ofrece sobre su predecesor.

---




# Comparativa técnica: ESP8266 vs ESP32

| Característica                 | ESP8266                               | ESP32                                             |
|-------------------------------|----------------------------------------|---------------------------------------------------|
| Microprocesador               | Xtensa Single-core 32-bit L106         | Xtensa Dual-Core 32-bit LX6 (600 DMIPS)           |
| Wi-Fi (802.11 b/g/n)          | HT20                                   | HT40                                              |
| Bluetooth                     | No posee                               | Bluetooth 4.2 y BLE                               |
| Frecuencia de operación       | 80 MHz                                 | 160 MHz                                           |
| SRAM                          | No posee                               | 448 KB                                            |
| Flash                         | No posee                               | 520 KB                                            |
| GPIO                          | 17                                     | 34                                                |
| PWM (hardware)                | No posee                               | No posee                                          |
| PWM (software)                | 8 canales                              | 16 canales                                        |
| SPI                           | 2                                      | 4                                                 |
| I2C                           | 1                                      | 2                                                 |
| I2S                           | 2                                      | 2                                                 |
| UART                          | 2                                      | 2                                                 |
| ADC                           | 10 bits de resolución                  | 12 bits de resolución                             |
| CAN                           | No                                     | Sí                                                |
| Interfaz MAC Ethernet         | No                                     | Sí                                                |
| Sensor de tacto               | No                                     | Sí                                                |
| Sensor de temperatura         | No                                     | Sí (solo versiones antiguas)                      |
| Sensor de efecto Hall         | No                                     | Sí                                                |
| Temperatura de trabajo        | -40ºC a 125ºC                          | -40ºC a 125ºC                                     |

# Características y especificaciones del ESP32

Aunque en la tabla anterior puedes notar algunas características clave del **ESP32**, lo cierto es que aún falta mucha información relevante. Para conocer a fondo todas las prestaciones de este magnífico SoC es necesario consultar:

- La **hoja de datos técnicos (datasheet)**
- El **manual de referencia técnica (Technical Reference Manual)**

Ambos documentos son publicados oficialmente por **Espressif**.

---

## Diagrama funcional del ESP32

En la siguiente imagen, tomada de la hoja de datos, se muestran todos los bloques funcionales que conforman un **SoC ESP32**:
# Conectividad inalámbrica

## 04 Conectividad inalámbrica ESP32

El ESP32 cuenta con conectividad **WiFi**, siendo compatible con **802.11 b/g/n** en la banda de **2.4 GHz**, alcanzando velocidades de hasta **150 Mbit/s**.

También incluye comunicación **Bluetooth**, compatible con **Bluetooth v4.2** y **Bluetooth Low Energy (BLE)**.

---

# Bloque de Radio (RF)

## 05 SIP ESP32 RF

El bloque de radio está estrechamente ligado a los módulos de comunicación inalámbrica. Este bloque es el responsable de transmitir y recibir la información.

Toma los **datos digitales** provenientes de los módulos WiFi y Bluetooth y los convierte en **señales electromagnéticas** que viajan por el aire para comunicarse con tu teléfono móvil o tu router.

A su vez, realiza la operación inversa: **traduce ondas electromagnéticas** generadas por otros dispositivos en datos digitales interpretables por los módulos WiFi y Bluetooth.

---

# Núcleo del ESP32

## 06 Núcleo ESP32

El ESP32 cuenta con **dos microprocesadores Tensilica Xtensa LX6 de 32 bits**, diseñados para bajo consumo.

Además, incorpora un **coprocesador de ultra bajo consumo**, utilizado para realizar conversiones analógico-digital y otras tareas mientras el dispositivo se encuentra en modo **deep sleep**, reduciendo drásticamente el consumo energético.

### Ventajas del procesador

- Frecuencia de operación de **hasta 240 MHz**  
  *(aproximadamente 15 veces más rápido que un Arduino UNO)*  
- Soporta operaciones con números reales (coma flotante) de forma muy eficiente  
- Realiza **multiplicaciones de números grandes** prácticamente al instante  

Aunque estas características no se perciben directamente al programar, tienen un impacto significativo en la eficiencia del código y en el rendimiento general.

---

# Memorias del ESP32

## 07 Memorias ESP32

A diferencia de muchos microcontroladores utilizados en placas Arduino, el ESP32 dispone de una variedad más amplia de tipos de memoria, divididas en **internas** y **externas**.

Las memorias **internas** están incluidas dentro del SoC; las **externas** pueden añadirse para mejorar la capacidad del sistema.

Muchas placas de desarrollo basadas en ESP32 incluyen memorias externas para ofrecer mejores prestaciones.

### Memorias internas

- **Memoria ROM (448 KiB):**  
  Solo lectura. Contiene la pila Bluetooth, control físico del WiFi, rutinas generales y el bootloader.

- **SRAM interna (520 KiB):**  
  Utilizada para datos e instrucciones. Mucho más rápida que la SRAM externa.

- **RTC SRAM (16 KiB):**  
  Usada por el coprocesador durante el modo deep sleep.

- **Efuse (1 kilobit):**  
  - 256 bits usados por el sistema  
  - 768 bits disponibles para aplicaciones

- **Flash empotrada (Embedded flash):**  
  Donde se almacena el código de la aplicación. Su tamaño depende del chip:  
  - **0 MiB:** ESP32-D0WDQ6, ESP32-D0WD, ESP32-S0WD  
  - **2 MiB:** ESP32-D2WD  
  - **4 MiB:** ESP32-PICO-D4  

### Memorias externas

- Hasta **16 MiB de memoria flash externa**  
- Hasta **8 MiB de SRAM externa**  

Con esto, es muy difícil quedarse corto de memoria al desarrollar aplicaciones en ESP32.

---

# Periféricos del ESP32

El ESP32 incluye una amplia gama de periféricos que lo hacen extremadamente versátil.

---

## Pines digitales

El ESP32 cuenta con **34 pines digitales**, compatibles con:

- Pull-up interno  
- Pull-down interno  
- Alta impedancia  

Esto los hace ideales para conectar:

- LEDs  
- Botones  
- Teclados matriciales  
- Técnicas como **Charlieplexing**

---

## Conversor Analógico-Digital (ADC)

Algunos pines permiten conectar **sensores analógicos**.

El ESP32 incluye:

- **ADC de 12 bits**
- **18 canales**

Permite leer hasta **18 sensores analógicos** simultáneamente.

---

## Conversor Digital-Analógico (DAC)

El ESP32 tiene **dos DAC** integrados, capaces de generar señales analógicas reales (no PWM).

Usos posibles:

- Controlar circuitos analógicos  
- Regular la intensidad de un LED  
- Reproducir audio mediante un pequeño amplificador y altavoz  

---

## Sensor táctil

Los ESP32 incluyen varios **pines táctiles**, ideales para interfaces sin botones mecánicos.

Estos pines detectan pequeñas variaciones capacitivas al acercar un dedo, lo que permite crear:

- Botones táctiles  
- Barras deslizantes  
- Controles interactivos sin hardware adicional  

---

## Controlador SD / SDIO / MMC

Este periférico permite al ESP32 interactuar directamente con tarjetas:

- **SD**
- **MMC**

Combinado con el DAC, permite construir reproductores de audio compactos.

---

## UART

El ESP32 incluye **tres puertos UART**:

- UART0  
- UART1  
- UART2  

Compatibles con:

- **RS-232**  
- **RS-485**  
- **IrDA**

---

## Interfaces I²C

Los ESP32 cuentan con **dos interfaces I2C**, compatibles con:

- Modo estándar: **100 kbit/s**  
- Modo rápido: **400 kbit/s**  
- Direcciones de **7 y 10 bits**  

Se pueden configurar como **maestro** o **esclavo**.

# Tabla de pines I2C del ESP32

| Pin ESP32 | Función I2C |
|-----------|-------------|
| GPIO21    | SDA         |
| GPIO22    | SCL         |


---

# Controlador remoto infrarrojo

El ESP32 permite la **transmisión y recepción de señales infrarrojas** utilizando varios protocolos, como los que emplean los controles remotos de televisores o equipos de música.

Esto significa que con un ESP32 puedes crear tu propio **control remoto inteligente**, capaz de interactuar con televisores, equipos de sonido y otros dispositivos que utilicen IR.

---

# PWM

Al igual que el ESP8266, el ESP32 soporta salidas analógicas mediante **PWM**.  
La diferencia principal es:

- **ESP8266:** 8 pines PWM  
- **Arduino UNO:** 6 pines PWM  
- **ESP32:** **hasta 16 pines PWM**

Esto lo convierte en una excelente opción para controlar:

- LEDs  
- Motores  
- Servomotores  
- Brillo y velocidad de múltiples dispositivos  

---

# SPI

El ESP32 incluye **tres buses SPI completamente funcionales**.

### Características del SPI en ESP32

- **Cuatro modos de transferencia**, compatibles con la mayoría de dispositivos SPI y QSPI del mercado.  
- Todos los puertos SPI pueden alcanzar velocidades de hasta **80 MHz**.  
- **Buffer de 64 bytes** para transmisión y recepción.

Estas capacidades permiten manejar pantallas, memorias, sensores y otros periféricos de alta velocidad.

---

# Aceleradores de hardware para criptografía

La seguridad es fundamental en sistemas conectados. Por eso, el ESP32 incluye **aceleradores de hardware** para algoritmos criptográficos:

- **AES** (FIPS PUB 197)  
- **SHA** (FIPS PUB 180-4)  
- **RSA**  
- **ETC**  

Estos aceleradores permiten:

- Mayor velocidad de cifrado y descifrado  
- Menor carga de procesamiento  
- Mejor protección contra accesos no autorizados  
- Cifrado dinámico sin comprometer el rendimiento  

---

# Formatos y presentaciones del ESP32

Al igual que la familia ESP8266, el ESP32 se encuentra en diversos formatos según su integración y uso previsto:

- **SoC (System on Chip)**  
- **SiP (System in Package)**  
- **Módulos PCB**  
- **Placas de desarrollo**

Cada modelo ofrece ventajas específicas dependiendo de si necesitas compacidad, facilidad de soldado, mayor poder de procesamiento o más opciones de conectividad.

## SoC vs SiP

Un **SoC** reúne todos los componentes de un ordenador en un solo chip.  
Mientras que un **SiP** (*System in Package*) se compone de varios circuitos integrados dentro del mismo paquete.

Un ejemplo es el **ST53G**, un SiP que combina un microcontrolador y un amplificador RF.

---

## Importancia de conocer los chips

Aunque normalmente se compra una **placa de desarrollo** y no un chip o módulo independiente, es fundamental conocer las características del chip que esta incorpora.  
Esto se debe a que las **prestaciones de la placa dependen directamente del SoC o SiP** que utiliza.

---

## Chips y módulos ESP32 con empaquetado QFN

Todos los **SoCs** y **SiPs ESP32** emplean el empaquetado **QFN** (*Quad Flat No-Lead*).  
Este es un encapsulado de montaje superficial en el que los conectores se sitúan en los cuatro lados del chip, **sin sobresalir hacia afuera** como en otros encapsulados tradicionales.

En la siguiente figura se puede ver un ejemplo del empaquetado QFN.

---

### 08 · Chips y módulos con empaquetados QFN ESP32

## Chips y módulos con empaquetados QFN (ESP32)

Todos los **SoCs** y **SiPs ESP32** utilizan el empaquetado **QFN**.  
Este es un encapsulado para montaje superficial cuyo contacto se sitúa en los cuatro lados del chip, sin sobresalir hacia el exterior.

En la siguiente figura se puede ver un ejemplo.

**08 · Chips y módulos con empaquetados QFN ESP32**

Este tipo de empaquetado permite diseños muy compactos, de ahí que muchos microcontroladores y microprocesadores recurran a él.  
Su principal desventaja es que resulta extremadamente difícil —prácticamente imposible— de soldar de forma casera.

---

## ESP32-D0WDQ6

**09 · ESP32-D0WDQ6**

El **ESP32-D0WDQ6** fue el primer chip de la familia ESP32.  
Posee un encapsulado **QFN-48** de **6 × 6 mm**, lo que significa que cuenta con **48 pines**.

En la figura siguiente (procedente de la hoja de datos) se muestra su distribución de pines.

**10 · ESP32-D0WDQ6 — Distribución de pines**

Esta primera versión incorpora **dos procesadores** y **no** incluye memoria externa, utilizando únicamente las memorias internas del chip.

---

## ESP32-D0WD

**11 · ESP32-D0WD**

El **ESP32-D0WD** también utiliza un encapsulado **QFN-48**, aunque más compacto: **5 × 5 mm**.  
Este cambio en el tamaño hace que la distribución física de los pines sea distinta, aun manteniendo la misma cantidad y funcionalidad que el ESP32-D0WDQ6.

**12 · ESP32-D0WD — Distribución de pines**

Aquí puedes apreciar cómo la posición de los pines cambia respecto al modelo anterior.

---

## ESP32-D2WD

**13 · ESP32-D2WD**

El **ESP32-D2WD** es una variante del D0WD que incorpora **2 MiB de memoria flash interna adicional**.  
Esto tiene una consecuencia importante:  
los pines **GPIO16**, **GPIO17**, **SD_CMD**, **SD_CLK**, **SD_DATA_0** y **SD_DATA_1** quedan reservados para conectar dicha memoria y **no deben usarse para otras funciones**.

---

## ESP32-S0WD

**14 · ESP32-S0WD**

El **ESP32-S0WD** es una versión simplificada que incluye **solo un procesador**, a diferencia de los otros modelos que integran dos.  
Aparte de esta diferencia, es funcionalmente equivalente al ESP32-D0WD.

---

## ESP32-PICO-D4

**15 · ESP32-PICO-D4**

El **ESP32-PICO-D4** es un módulo **SiP** con encapsulado **QFN-48** de **7 × 7 mm**.  
Su gran ventaja es que incorpora en su interior la mayoría de los componentes externos necesarios, como:

- cristal oscilador de **40 MHz**
- **4 MiB** de memoria flash adicional
- capacitores de filtrado
- adaptadores para enlaces de radiofrecuencia

Este módulo se utiliza en numerosas placas de desarrollo, entre ellas:

- ESP32-ZERO V2  
- ESP32-PICO Core Board V2  
- ESP32-PICO-KIT (versiones 3 y 4)  
- ESP32-PICO Motherboard  
- ESP32-PICO-CAM  

En la **página 19** de la hoja de datos del ESP32-PICO-D4 se muestra el **esquema interno** del módulo, donde se observan todos sus componentes y su **mapa de pines**.

## Comparativa de chips ESP32

| ID             | CPU | Flash   | Referencia           | Detalles                                                         |
|----------------|-----|---------|----------------------|------------------------------------------------------------------|
| ESP32-D0WDQ6   | 2   | 0 MiB   | 09 ESP32 D0WDQ6      | Primer chip de la familia ESP32                                  |
| ESP32-D0WD     | 2   | 0 MiB   | 11 ESP32 D0WD        | Similar al ESP32-D0WDQ6 pero de menor tamaño                     |
| ESP32-D2WD*    | 2   | 2 MiB   | 13 ESP32 D2WD        | Variación con 2 MiB de flash integrada                           |
| ESP32-S0WD     | 1   | 0 MiB   | 14 ESP32 S0WD        | Versión con un solo procesador                                   |
| ESP32-PICO-D4* | 2   | 4 MiB   | 15 ESP32 PICO D4     | Módulo SiP muy integrado; requiere pocos componentes externos    |

*En estos chips los pines GPIO16, GPIO17, SD_CMD, SD_CLK, SD_DATA_0 y SD_DATA1 son empleados para conectar la memoria adicional. Por eso se recomienda no utilizar estos pines.*

---

# Módulos PCB compactos de montaje superficial

El inconveniente de utilizar los chips anteriores es que **es necesario agregar toda la electrónica externa**.  
Además, al tratarse de chips de montaje superficial, esta tarea puede ser **muy complicada o incluso imposible** sin las herramientas adecuadas.

Para resolver esto, varias compañías fabrican **módulos PCB** basados en estos chips.

- Cada módulo es una **pequeña placa de circuito impreso** sobre la que se sueldan el chip ESP32 y otros componentes.  
- Todos los módulos contienen:
  - Chip ESP32  
  - Cristal oscilador de 40 MHz  
  - Chip de memoria flash  

Las diferencias entre módulos incluyen:

- **Configuración de la antena:** integrada o con conector externo  
- **Capacidad de la memoria flash:** desde 1 MiB hasta 16 MiB  
- **Blindaje EM:** algunos módulos incluyen blindaje para reducir interferencias electromagnéticas  

> Nota: Estos módulos están pensados para productos finales y **carecen de conversores USB-Serie o reguladores de voltaje**, presentes en placas de desarrollo.

---

## ESP-WROOM-32

El **ESP-WROOM-32** fue el primer módulo PCB creado por Espressif.

- Dimensiones: **25,5 mm × 18 mm × 3,1 mm**  
- Basado en el chip **ESP32-D0WDQ6**  
- **4 MiB de memoria flash adicional**  
- Blindaje que cubre todos los componentes del circuito  
- Antena impresa tipo **MIFA** para la interfaz de radio  

### Variaciones derivadas del ESP-WROOM-32

- **ESP32-WROOM-32D (Espressif):** igual al ESP-WROOM-32 pero con chip ESP32-D0WD.  
- **ESP32-WROOM-32U (Espressif):** sin antena impresa; utiliza conector **U.FL** para antena externa.  
- **ESP32F (Guoyun Technology):** clon con dimensiones reducidas.  

---

## ESP32-WROVER-B

El **ESP32-WROVER-B** está basado en el chip ESP32-D0WD.

- Dimensiones: **18 mm × 31,4 mm × 3,3 mm**  
- Blindaje y antena integrada  
- **4 MiB de memoria flash adicional**  
- **8 MiB de memoria SRAM externa**  

Estas características lo hacen ideal para aplicaciones desde redes de sensores de bajo consumo hasta tareas complejas como **codificación de voz o streaming de audio**.

---

# Comparativa entre placas de desarrollo ESP32

El principal inconveniente de los chips y módulos ESP32 es que **no son fáciles de programar directamente**:

- No poseen **interfaz USB** como las placas Arduino.  
- No tienen **cabezales de pines** para prototipos rápidos.

Para resolver esto existen las **placas de desarrollo**, que incluyen conectores y otros componentes que facilitan:

- Crear proyectos IoT  
- Aprovechar al máximo las características del ESP32  

En la siguiente tabla se muestra un resumen de las **placas de desarrollo basadas en ESP32** más conocidas.

# ¿Cómo seleccionar una placa de desarrollo ESP32?

Antes de elegir una placa de desarrollo ESP32, considera los siguientes aspectos:

- **Número de pines y configuración:** es importante conocer la distribución de pines de la placa para usarla correctamente.  
- **Interfaz Serie-USB y regulador de voltaje:** permiten conectar y energizar la placa desde el ordenador y programarla directamente.  
- **Conector para batería:** ideal si planeas usar sistemas portables o de bajo consumo.  
- **Funciones extras:** algunas placas incluyen cámaras, pantallas OLED, módulos LoRa, etc.

A continuación, una breve reseña de las placas más conocidas:

---

## ESP32 DEV KIT DOIT

- Dos versiones: **30 GPIOs** y **36 GPIOs**.  
- Basadas en el módulo PCB **ESP32-WROOM-32**.  
- La versión de 36 GPIOs permite acceder a los 6 pines utilizados para memoria externa, pero Espressif recomienda no utilizarlos; mejor la versión de 30 GPIOs.  
- Pines etiquetados en la parte superior, interfaz **USB-Serie** y regulador de voltaje.  
- Alimentación: micro-USB, pin VIN o pin 3.3V.  
- Compatible con **Arduino IDE** y otras plataformas.

---

## Adafruit ESP32 Feather

- Interfaz USB-Serie y regulador de voltaje.  
- Pines etiquetados en la parte superior.  
- **Conector para baterías LiPo**, ideal para aplicaciones portables.  
- Excelente documentación, tutoriales y hojas de datos disponibles.

---

## Sparkfun ESP32 Thing

- Placa orientada a **IoT (Internet of Things)**.  
- Incluye conector para baterías LiPo y cargador integrado.  
- Documentación de alta calidad disponible para desarrolladores.

---

## ESP32 con soporte de batería

- Basada en ESP32, incluye **soporte para batería 18650**.  
- Sistema de carga integrado y **LEDs indicativos** del estado de la batería.  
- Permite cargar la batería mientras la placa está funcionando.  
- Excelente opción para diseños compactos energizados por baterías.

---

## ESP32 con OLED

- Similar a la placa anterior, basada en **ESP-WROOM-32**.  
- Incluye **pantalla OLED de 0.96 pulgadas**, útil para depuración o interfaz visual del proyecto.

---

## ESP32 SX1278 (LoRa)

- Incluye **chip transceptor LoRa SX1278**.  
- Permite comunicación inalámbrica de largo alcance con **bajo consumo**.  
- Viene con **pantalla OLED** para mostrar mensajes LoRa.  
- Ideal para proyectos de comunicación LoRa con ESP32.

---

## Otras placas de desarrollo y proyectos especializados

- **ESP32-CAM:** cámara, slot para microSD y varios GPIOs.  
- **TTGO T-Call ESP32 con SIM800L GSM/GPRS:** combina ESP32 con módulo GSM/GPRS.  
- **M5Stack:** placa económica con LCD a color, carcasa, USB-C, conectividad I2C y pines GPIO.  
- **ESP-EYE:** para reconocimiento de imágenes y procesamiento de audio; incluye cámara 2 MP, micrófono, 8 MB SRAM y 4 MB flash; transmisión vía Wi-Fi y depuración con Micro-USB.

---

# Vulnerabilidades en el ESP32

- Algunas vulnerabilidades previas afectaban el protocolo de **autenticación extensible (EAP)**.  
- EAP es un framework de autenticación que permite autorizar dispositivos en una red LAN mediante métodos flexibles.  
- Hacks de EAP podían:
  - Bloquear el ESP32 o ESP8266 en la red EAP  
  - Secuestrar la sesión cifrada, accediendo a información o servicios sin autorización  

> La base de código ESP32 actual ya está parcheada, aunque versiones antiguas del SDK ESP8266 aún pueden ser vulnerables.  
> Se recomienda **actualizar firmware** en entornos críticos.

---

# Conclusión sobre el ESP32

- El ESP32 es el sucesor del **ESP8266**.  
- Destinado a **IoT, domótica y objetos conectados**.  
- Microcontrolador potente y asequible, aunque el ESP8266 seguirá siendo útil en proyectos existentes.  
- Se abre una nueva línea de contenidos relacionados con el ESP32 en el blog.  

Gracias a **Shutterstock** por la cesión de las imágenes.
