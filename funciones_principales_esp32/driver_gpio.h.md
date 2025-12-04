# `driver/gpio.h`

> **`driver/gpio.h`** para ESP32. Esta cabecera pertenece al ESP-IDF (el framework oficial de Espressif) y se utiliza para controlar los pines GPIO (General Purpose Input/Output) del ESP32. Te haré un resumen organizado y claro:

## 1️⃣ Función general

- driver/gpio.h proporciona funciones y macros para:

- Configurar pines como entrada o salida.

- Leer y escribir valores en los pines.

- Configurar interrupciones en los pines.

- Habilitar resistencias pull-up o pull-down internas.

- Controlar la polaridad y el tipo de señal de los pines.
## 2️⃣ Conceptos clave
| Concepto                | Descripción                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| **GPIO**                | Pin de propósito general del microcontrolador.                                                 |
| **Modo de pin**         | Puede ser `INPUT`, `OUTPUT`, `INPUT_OUTPUT`.                                                   |
| **Pull-up / Pull-down** | Resistencias internas que evitan señales flotantes.                                            |
| **Interrupción**        | Evento que se dispara cuando cambia el estado de un pin (ej. flanco ascendente o descendente). |

## 3️⃣ Funciones principales
| Función                                                                         | Descripción                                                           |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `gpio_config()`                                                                 | Configura uno o varios pines (modo, pull-up/pull-down, interrupción). |
| `gpio_set_level(gpio_num_t gpio_num, uint32_t level)`                           | Escribe `0` o `1` en un pin de salida.                                |
| `gpio_get_level(gpio_num_t gpio_num)`                                           | Lee el valor de un pin de entrada (`0` o `1`).                        |
| `gpio_install_isr_service(int intr_alloc_flags)`                                | Inicializa el servicio de interrupciones GPIO.                        |
| `gpio_isr_handler_add(gpio_num_t gpio_num, gpio_isr_t isr_handler, void* args)` | Asigna un handler a un pin para interrupciones.                       |
| `gpio_isr_handler_remove(gpio_num_t gpio_num)`                                  | Elimina el handler de interrupción de un pin.                         |
| `gpio_reset_pin(gpio_num_t gpio_num)`                                           | Resetea la configuración de un pin a su estado por defecto.           |

## 4️⃣ Macros útiles
| Macro                                                           | Descripción                               |
| --------------------------------------------------------------- | ----------------------------------------- |
| `GPIO_MODE_INPUT`                                               | Configura el pin como entrada.            |
| `GPIO_MODE_OUTPUT`                                              | Configura el pin como salida.             |
| `GPIO_MODE_INPUT_OUTPUT`                                        | Pin configurable como entrada y salida.   |
| `GPIO_PULLUP_ENABLE` / `GPIO_PULLUP_DISABLE`                    | Habilita o deshabilita pull-up interno.   |
| `GPIO_PULLDOWN_ENABLE` / `GPIO_PULLDOWN_DISABLE`                | Habilita o deshabilita pull-down interno. |
| `GPIO_INTR_DISABLE`                                             | Deshabilita interrupciones.               |
| `GPIO_INTR_POSEDGE` / `GPIO_INTR_NEGEDGE` / `GPIO_INTR_ANYEDGE` | Configura flancos de interrupción.        |

## 5️⃣ Ejemplo básico
```c
#include "driver/gpio.h"

#define LED_PIN 2
#define BUTTON_PIN 0

void app_main(void)
{
    // Configurar pin LED como salida
    gpio_config_t io_conf = {
        .pin_bit_mask = (1ULL << LED_PIN),
        .mode = GPIO_MODE_OUTPUT,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .intr_type = GPIO_INTR_DISABLE
    };
    gpio_config(&io_conf);

    // Configurar pin botón como entrada con pull-up
    io_conf.pin_bit_mask = (1ULL << BUTTON_PIN);
    io_conf.mode = GPIO_MODE_INPUT;
    io_conf.pull_up_en = GPIO_PULLUP_ENABLE;
    gpio_config(&io_conf);

    while(1) {
        int button_state = gpio_get_level(BUTTON_PIN);
        gpio_set_level(LED_PIN, button_state); // LED sigue al botón
    }
}
```