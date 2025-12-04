# `driver/adc.h` Entradas analógicas.
>`driver/adc.h` en el ESP32. Esta librería forma parte del ESP-IDF, no de Arduino, y se usa para manejar el ADC (Analog to Digital Converter) del ESP32.
## 1️⃣ Introducción

- El ESP32 tiene 2 ADCs de 12 bits:

  - **ADC1:** 8 canales (GPIOs 32-39)

  - **ADC2:** 10 canales (GPIOs 0, 2, 4, 12-15, 25-27)

> Se usa para leer voltajes analógicos y convertirlos a valores digitales **(0-4095 en modo 12 bits).**

- El header `driver/adc.h` permite:

  - Configurar canales ADC

  - Ajustar la resolución y el atenuador

  - Leer valores crudos

Trabajar con ADCs de manera más precisa usando el ESP-IDF

### 📘 driver/adc.h – Funciones más usadas
| Función                                                                | Descripción                                |
| ---------------------------------------------------------------------- | ------------------------------------------ |
| `adc1_config_width(adc_bits_width_t width)`                            | Define la resolución del ADC1 (9-12 bits). |
| `adc1_config_channel_atten(adc1_channel_t channel, adc_atten_t atten)` | Configura la atenuación de un canal ADC1.  |
| `adc2_config_channel_atten(adc2_channel_t channel, adc_atten_t atten)` | Configura la atenuación de un canal ADC2.  |

#### 📘 Atenuadores (`attenuation`)

- Los atenuadores permiten leer distintos rangos de voltaje:

| Atenuador          | Voltaje máximo aproximado |
| ------------------ | ------------------------- |
| `ADC_ATTEN_DB_0`   | 1.1 V                     |
| `ADC_ATTEN_DB_2_5` | 1.5 V                     |
| `ADC_ATTEN_DB_6`   | 2.2 V                     |
| `ADC_ATTEN_DB_11`  | 3.9 V                     |

#### Lectura de valores ADC:

> **ADC1 (más simple, sin bloqueo):**
```c
int val = adc1_get_raw(ADC1_CHANNEL_6);
printf("Valor ADC: %d\n", val);
```

> **ADC2 (requiere bloqueo de Wi-Fi si se usa Wi-Fi):**

```c
int val;
adc2_get_raw(ADC2_CHANNEL_2, ADC_WIDTH_BIT_12, &val);
printf("Valor ADC2: %d\n", val);
```
#### 📘 Funciones clave:

| Función                                                                  | Descripción                                |
| ------------------------------------------------------------------------ | ------------------------------------------ |
| `adc1_get_raw(adc1_channel_t channel)`                                   | Lee valor crudo de un canal ADC1.          |
| `adc2_get_raw(adc2_channel_t channel, adc_bits_width_t width, int *raw)` | Lee valor crudo de un canal ADC2.          |
| `adc1_pad_get_io_num(adc1_channel_t channel)`                            | Devuelve el GPIO asociado a un canal ADC1. |

- Resoluciones posibles

```c
typedef enum {
    ADC_WIDTH_BIT_9  = 0,
    ADC_WIDTH_BIT_10 = 1,
    ADC_WIDTH_BIT_11 = 2,
    ADC_WIDTH_BIT_12 = 3
} adc_bits_width_t;
```

#### Uso avanzado

  - **Calibración:** Para **lecturas más precisas**, el ESP32 soporta características de calibración, usando `esp_adc_cal.h`.

  - **DMA:** Para **lecturas rápidas o continuas**.

  - **Multicanal:** Se pueden **leer varios canales en secuencia con el ADC.**