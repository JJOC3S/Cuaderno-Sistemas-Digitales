# Apuntes de Procesamiento Digital de Señales (PDS)

## 1. Procesamiento Digital de Señales (PDS)

El **Procesamiento Digital de Señales (PDS)** comprende el conjunto de técnicas utilizadas para analizar, modificar, representar y procesar señales mediante sistemas digitales.

Una señal es una magnitud física que transporta información y puede variar en función del tiempo.

### Operaciones fundamentales del PDS

- **Adquisición:** Captura de señales mediante sensores o dispositivos de entrada.
- **Muestreo:** Obtención de valores de una señal analógica en intervalos de tiempo determinados.
- **Cuantificación:** Asignación de valores discretos a las muestras obtenidas.
- **Codificación:** Representación de los valores cuantificados mediante números binarios.
- **Filtrado:** Eliminación de ruido y componentes de frecuencia no deseados.
- **Análisis:** Estudio de las características y propiedades de una señal.
- **Transformación:** Conversión de una señal entre diferentes dominios, como el tiempo y la frecuencia.

## 2. FFT (Transformada Rápida de Fourier)

La **FFT (Fast Fourier Transform)** es un algoritmo que permite calcular eficientemente la Transformada Discreta de Fourier (DFT).

Su función principal es transformar una señal del dominio del tiempo al dominio de la frecuencia, permitiendo identificar las frecuencias que componen una señal.

### Conceptos fundamentales

- **Dominio del tiempo:** Representa cómo varía una señal a lo largo del tiempo.
- **Dominio de la frecuencia:** Representa las diferentes frecuencias que forman una señal.
- **Frecuencia:** Número de ciclos que ocurren por segundo. Su unidad de medida es el Hertz (Hz).
- **Amplitud:** Magnitud o intensidad de una componente de frecuencia.
- **Frecuencia dominante:** Frecuencia que presenta mayor amplitud dentro del espectro de una señal.
- **Espectro de frecuencia:** Representación de las componentes frecuenciales de una señal.

### Aplicaciones de la FFT

- Análisis de señales de audio.
- Identificación de frecuencias.
- Detección de ruido e interferencias.
- Análisis de vibraciones.
- Procesamiento de señales provenientes de sensores.

## 3. Cadena de digitalización de una señal

La cadena de digitalización es el proceso mediante el cual una señal analógica se convierte en información digital para que pueda ser procesada, almacenada y transmitida por sistemas electrónicos.

### Las 4 fases de digitalización

**1. Acondicionamiento de señal**

- Prepara la señal analógica para su procesamiento.
- Permite adaptar los niveles de voltaje.
- Incluye amplificación y filtrado.
- Reduce el ruido y las interferencias.

**2. Muestreo**

- Consiste en tomar valores de una señal analógica en intervalos de tiempo determinados.
- Convierte una señal continua en una secuencia de muestras discretas.
- La frecuencia de muestreo determina cuántas muestras se obtienen por segundo.

**3. Cuantificación**

- Consiste en asignar valores discretos a las muestras obtenidas.
- Aproxima cada muestra al nivel de amplitud disponible más cercano.
- Depende de la resolución del convertidor analógico-digital (ADC).
- Introduce un error denominado error de cuantificación.

**4. Codificación**

- Convierte los valores cuantificados en representaciones binarias.
- Utiliza bits para representar los niveles digitales.
- Permite almacenar, transmitir y procesar la información mediante sistemas digitales.

## 4. Teorema de Nyquist (teorema de muestreo)

El **teorema de Nyquist-Shannon** establece que una señal limitada en frecuencia puede reconstruirse correctamente si la frecuencia de muestreo es, como mínimo, el doble de su frecuencia máxima.

### Fórmula fundamental

```text
fs >= 2 * fmax
```

Donde:

- fs: Frecuencia de muestreo.
- fmax: Frecuencia máxima de la señal.
- 2 * fmax: Frecuencia mínima de muestreo.

### Conceptos importantes

- **Frecuencia de muestreo:** Cantidad de muestras obtenidas por segundo.
- **Frecuencia de Nyquist:** La mitad de la frecuencia de muestreo.
- **Submuestreo:** Muestreo realizado por debajo de la frecuencia mínima necesaria.
- **Aliasing:** Fenómeno que provoca una representación incorrecta de las frecuencias debido a un muestreo insuficiente.
- **Filtro antialiasing:** Filtro analógico pasa bajos que limita las frecuencias de entrada antes del muestreo para evitar el aliasing.

### Importancia del teorema

- Permite seleccionar una frecuencia de muestreo adecuada.
- Evita la pérdida de información frecuencial.
- Facilita la reconstrucción de señales.
- Es fundamental en sistemas de adquisición y procesamiento digital de señales.

## 5. Comunicación I2C con ESP32

El protocolo **I2C (Inter-Integrated Circuit)** es un sistema de comunicación serial síncrona que permite la conexión e intercambio de información entre diferentes dispositivos electrónicos mediante dos líneas principales.

### Líneas de comunicación

- **SDA (Serial Data):** Línea encargada de transmitir y recibir los datos.
- **SCL (Serial Clock):** Línea que proporciona la señal de reloj para sincronizar la comunicación.

### Características del protocolo I2C

- Utiliza únicamente dos líneas de comunicación.
- Permite conectar varios dispositivos al mismo bus.
- Cada dispositivo dispone de una dirección única dentro del bus.
- Utiliza comunicación síncrona.
- Permite la comunicación entre un controlador y diferentes dispositivos.
- Necesita resistencias pull-up en las líneas SDA y SCL.
- Admite diferentes velocidades de comunicación.

### Conexión I2C con ESP32

En el ESP32 clásico, los pines predeterminados para la comunicación I2C son:

| Pin del ESP32 | Función |
|---|---|
| GPIO 21 | SDA |
| GPIO 22 | SCL |
| 3V3 | Alimentación |
| GND | Tierra |

Los pines SDA y SCL pueden configurarse mediante software, dependiendo del modelo de ESP32 y de los requisitos del dispositivo conectado.

### Elementos importantes de I2C

- **Controlador (Controller):** Dispositivo que inicia y controla la comunicación.
- **Dispositivo (Target):** Componente que responde a las solicitudes del controlador.
- **Dirección I2C:** Identificador utilizado para reconocer cada dispositivo conectado.
- **ACK:** Señal de reconocimiento que indica que un dispositivo recibió correctamente la información.
- **NACK:** Señal que indica que no se recibió el reconocimiento esperado.
- **Bus I2C:** Conjunto de líneas compartidas por los dispositivos conectados.

### Biblioteca Wire

La biblioteca `Wire.h` permite implementar la comunicación I2C en el entorno Arduino IDE.

Funciones principales:

- `Wire.begin()`: Inicializa la comunicación I2C.
- `Wire.beginTransmission()`: Inicia una transmisión hacia un dispositivo.
- `Wire.write()`: Envía datos.
- `Wire.endTransmission()`: Finaliza la transmisión.
- `Wire.requestFrom()`: Solicita información a un dispositivo.
- `Wire.available()`: Comprueba si existen datos disponibles.
- `Wire.read()`: Lee los datos recibidos.

## 6. Resumen de conceptos fundamentales

| Concepto | Definición |
|---|---|
| PDS | Procesamiento digital de señales. |
| FFT | Algoritmo para calcular la transformada discreta de Fourier. |
| Frecuencia | Número de ciclos por segundo (Hz). |
| Muestreo | Obtención de valores discretos de una señal. |
| Cuantificación | Asignación de niveles discretos de amplitud. |
| Codificación | Representación binaria de los valores digitales. |
| ADC | Convertidor analógico-digital. |
| Nyquist | Establece la frecuencia mínima de muestreo. |
| Aliasing | Distorsión frecuencial por muestreo insuficiente. |
| I2C | Protocolo de comunicación serial síncrona. |
| SDA | Línea de transmisión de datos. |
| SCL | Línea de sincronización mediante reloj. |
| ESP32 | Microcontrolador con soporte para comunicación I2C. |

### Fórmulas importantes

**1. Frecuencia mínima de muestreo (Nyquist)**

```text
fs >= 2 * fmax
```

**2. Período de muestreo**

```text
Ts = 1 / fs
```

**3. Resolución frecuencial de la FFT**

```text
Delta_f = fs / N
```

Donde:

- Ts: Período de muestreo.
- fs: Frecuencia de muestreo.
- Delta_f: Resolución en frecuencia.
- N: Número de muestras utilizadas en la FFT.

# Apuntes de Procesamiento Digital de Señales (PDS)

## 1. Procesamiento Digital de Señales (PDS)

El **Procesamiento Digital de Señales (PDS)** comprende el conjunto de técnicas utilizadas para analizar, modificar, representar y procesar señales mediante sistemas digitales.

Una señal es una magnitud física que transporta información y puede variar en función del tiempo.

### Operaciones fundamentales del PDS

- **Adquisición:** Captura de señales mediante sensores o dispositivos de entrada.
- **Muestreo:** Obtención de valores de una señal analógica en intervalos de tiempo determinados.
- **Cuantificación:** Asignación de valores discretos a las muestras obtenidas.
- **Codificación:** Representación de los valores cuantificados mediante números binarios.
- **Filtrado:** Eliminación de ruido y componentes de frecuencia no deseados.
- **Análisis:** Estudio de las características y propiedades de una señal.
- **Transformación:** Conversión de una señal entre diferentes dominios, como el tiempo y la frecuencia.

## 2. FFT (Transformada Rápida de Fourier)

La **FFT (Fast Fourier Transform)** es un algoritmo que permite calcular eficientemente la Transformada Discreta de Fourier (DFT).

Su función principal es transformar una señal del dominio del tiempo al dominio de la frecuencia, permitiendo identificar las frecuencias que componen una señal.

### Conceptos fundamentales

- **Dominio del tiempo:** Representa cómo varía una señal a lo largo del tiempo.
- **Dominio de la frecuencia:** Representa las diferentes frecuencias que forman una señal.
- **Frecuencia:** Número de ciclos que ocurren por segundo. Su unidad de medida es el Hertz (Hz).
- **Amplitud:** Magnitud o intensidad de una componente de frecuencia.
- **Frecuencia dominante:** Frecuencia que presenta mayor amplitud dentro del espectro de una señal.
- **Espectro de frecuencia:** Representación de las componentes frecuenciales de una señal.

### Aplicaciones de la FFT

- Análisis de señales de audio.
- Identificación de frecuencias.
- Detección de ruido e interferencias.
- Análisis de vibraciones.
- Procesamiento de señales provenientes de sensores.

## 3. Cadena de digitalización de una señal

La cadena de digitalización es el proceso mediante el cual una señal analógica se convierte en información digital para que pueda ser procesada, almacenada y transmitida por sistemas electrónicos.

### Las 4 fases de digitalización

**1. Acondicionamiento de señal**

- Prepara la señal analógica para su procesamiento.
- Permite adaptar los niveles de voltaje.
- Incluye amplificación y filtrado.
- Reduce el ruido y las interferencias.

**2. Muestreo**

- Consiste en tomar valores de una señal analógica en intervalos de tiempo determinados.
- Convierte una señal continua en una secuencia de muestras discretas.
- La frecuencia de muestreo determina cuántas muestras se obtienen por segundo.

**3. Cuantificación**

- Consiste en asignar valores discretos a las muestras obtenidas.
- Aproxima cada muestra al nivel de amplitud disponible más cercano.
- Depende de la resolución del convertidor analógico-digital (ADC).
- Introduce un error denominado error de cuantificación.

**4. Codificación**

- Convierte los valores cuantificados en representaciones binarias.
- Utiliza bits para representar los niveles digitales.
- Permite almacenar, transmitir y procesar la información mediante sistemas digitales.

## 4. Teorema de Nyquist (teorema de muestreo)

El **teorema de Nyquist-Shannon** establece que una señal limitada en frecuencia puede reconstruirse correctamente si la frecuencia de muestreo es, como mínimo, el doble de su frecuencia máxima.

### Fórmula fundamental

```
fs >= 2 * fmax
```

Donde:

- fs: Frecuencia de muestreo.
- fmax: Frecuencia máxima de la señal.
- 2 * fmax: Frecuencia mínima de muestreo.

### Conceptos importantes

- **Frecuencia de muestreo:** Cantidad de muestras obtenidas por segundo.
- **Frecuencia de Nyquist:** La mitad de la frecuencia de muestreo.
- **Submuestreo:** Muestreo realizado por debajo de la frecuencia mínima necesaria.
- **Aliasing:** Fenómeno que provoca una representación incorrecta de las frecuencias debido a un muestreo insuficiente.
- **Filtro antialiasing:** Filtro analógico pasa bajos que limita las frecuencias de entrada antes del muestreo para evitar el aliasing.

### Importancia del teorema

- Permite seleccionar una frecuencia de muestreo adecuada.
- Evita la pérdida de información frecuencial.
- Facilita la reconstrucción de señales.
- Es fundamental en sistemas de adquisición y procesamiento digital de señales.

## 5. RTOS vs sistema operativo

Un **RTOS (Real-Time Operating System)** es un sistema operativo diseñado para que las tareas se ejecuten y respondan dentro de plazos de tiempo conocidos y garantizados. Lo importante no es la velocidad promedio, sino que el tiempo de respuesta sea **predecible (determinista)**.

Un **sistema operativo de propósito general (GPOS)**, como Windows, Linux de escritorio o macOS, está pensado para maximizar el rendimiento global, repartir el procesador de forma equitativa y ofrecer muchas funciones al usuario, aunque el tiempo exacto de respuesta pueda variar.

### Tiempo real: tipos

- **Hard real-time (estricto):** perder un plazo es un fallo crítico del sistema (frenos ABS, airbag, control de motores).
- **Firm real-time:** perder un plazo ocasional descarta el resultado, pero el sistema sigue funcionando.
- **Soft real-time (flexible):** perder un plazo degrada la calidad, pero no es catastrófico (audio, video, interfaces).

### Conceptos clave

- **Determinismo:** capacidad de garantizar un tiempo máximo de respuesta.
- **Latencia:** tiempo entre que ocurre un evento (por ejemplo, una interrupción) y el sistema empieza a atenderlo.
- **Jitter:** variación de la latencia o del período entre ejecuciones de una misma tarea.
- **Planificador (scheduler):** componente del kernel que decide qué tarea usa la CPU en cada momento.
- **Preemptivo:** una tarea de mayor prioridad interrumpe a una de menor prioridad de inmediato.

### Comparación

| Característica | RTOS | Sistema operativo de propósito general |
| --- | --- | --- |
| Objetivo | Cumplir plazos de tiempo | Maximizar rendimiento y comodidad de uso |
| Respuesta | Determinista y predecible | Variable, no garantizada |
| Planificación | Por prioridades, preemptiva | Reparto equitativo del tiempo de CPU |
| Tamaño (huella) | Muy pequeño (KB) | Grande (cientos de MB o GB) |
| Memoria | Poca RAM, a menudo sin MMU ni memoria virtual | Memoria virtual y MMU |
| Hardware típico | Microcontroladores (ESP32, STM32) | PC, servidores, móviles |
| Interfaz | Sin interfaz gráfica, solo el kernel y librerías | Escritorio, ventanas, sistema de archivos completo |
| Ejemplos | FreeRTOS, Zephyr, VxWorks, RTX | Windows, Linux, macOS, Android |

### Ventajas de usar un RTOS en un microcontrolador

- Permite dividir el programa en **tareas independientes** en lugar de un único `loop()` gigante.
- Facilita atender varias acciones a la vez (leer sensores, comunicar, mostrar datos).
- Garantiza que las tareas críticas tengan prioridad sobre las secundarias.
- Mejora la organización, el mantenimiento y la reutilización del código.

### Desventajas

- Consume memoria (RAM y flash) y algo de tiempo de CPU por el cambio de contexto.
- Añade complejidad: sincronización, condiciones de carrera, interbloqueos (deadlocks).
- Requiere dimensionar correctamente la pila (stack) de cada tarea.

> En el ESP32, el entorno Arduino y ESP-IDF ya se ejecutan sobre **FreeRTOS**. Aunque solo se use `setup()` y `loop()`, `loop()` corre dentro de una tarea de FreeRTOS.

## 6. Arquitectura RTOS en proyectos

En un proyecto con RTOS, la aplicación se diseña como un conjunto de **tareas** que se comunican y se sincronizan mediante mecanismos que ofrece el kernel.

### Estructura general

```
 [ Sensores / Periféricos ]
          |
   Interrupciones (ISR)  --->  avisan a las tareas
          |
 +--------+---------+----------------+
 | Tarea adquisición | Tarea proceso | Tarea comunicación |
 +--------+---------+----------------+
          |  colas, semáforos, notificaciones
          v
   Kernel RTOS (planificador, temporizadores, memoria)
          |
        Hardware (CPU, memoria, periféricos)
```

### Tareas

Una **tarea** es una función con un bucle infinito que el planificador ejecuta de forma concurrente con las demás. Cada tarea tiene su propia **pila**, su **prioridad** y su **estado**.

**Estados de una tarea:**

- **Running (en ejecución):** está usando la CPU.
- **Ready (lista):** puede ejecutarse, espera su turno.
- **Blocked (bloqueada):** espera un evento (tiempo, dato en una cola, semáforo).
- **Suspended (suspendida):** detenida hasta que otra tarea la reanude.

**Regla del planificador:** siempre se ejecuta la tarea de mayor prioridad que esté en estado Ready. Si hay varias con la misma prioridad, se reparten el tiempo (round robin por ticks).

Las tareas deben **bloquearse** (por ejemplo con `vTaskDelay`) y no esperar con bucles ocupados, para ceder la CPU a las demás.

### Mecanismos de comunicación y sincronización

| Mecanismo | Uso principal |
| --- | --- |
| **Cola (Queue)** | Enviar datos de una tarea a otra (o de una ISR a una tarea) de forma ordenada, FIFO. |
| **Semáforo binario** | Sincronizar: una ISR o tarea avisa a otra que ocurrió un evento. |
| **Semáforo contador** | Contar eventos o gestionar un número limitado de recursos. |
| **Mutex** | Proteger un recurso compartido (por ejemplo el bus I2C o el puerto serie) para que lo use una sola tarea a la vez. Incluye herencia de prioridad. |
| **Grupo de eventos (Event Group)** | Esperar una combinación de varios eventos mediante banderas (bits). |
| **Notificación de tarea** | Aviso directo y ligero a una tarea concreta. |
| **Temporizador por software** | Ejecutar una función de forma periódica o única sin dedicar una tarea. |

### Interrupciones y RTOS

- La **ISR** debe ser lo más corta posible: solo registra el evento y delega el trabajo a una tarea.
- Dentro de una ISR se usan las versiones `...FromISR()` de las funciones (`xQueueSendFromISR`, `xSemaphoreGiveFromISR`).
- Patrón recomendado: **ISR → semáforo/cola → tarea que procesa**.

### Arquitectura del ESP32 con FreeRTOS

- El ESP32 clásico tiene **2 núcleos** (Xtensa LX6): `PRO_CPU` (núcleo 0) y `APP_CPU` (núcleo 1).
- El núcleo 0 suele atender las pilas de Wi-Fi y Bluetooth; en Arduino, `setup()` y `loop()` se ejecutan en el núcleo 1.
- Con `xTaskCreatePinnedToCore()` se elige en qué núcleo corre cada tarea.
- Existen tareas del sistema (Idle, temporizadores, Wi-Fi). Una tarea que no cede la CPU puede activar el **watchdog** y reiniciar el chip.
- En ESP-IDF el tamaño de pila se indica en **bytes**; en FreeRTOS estándar se indica en palabras.

### Ejemplo: dos tareas y una cola (Arduino ESP32)

```cpp
QueueHandle_t colaDatos;

void tareaSensor(void *pv) {
  int valor;
  for (;;) {
    valor = analogRead(34);                 // adquisición
    xQueueSend(colaDatos, &valor, portMAX_DELAY);
    vTaskDelay(pdMS_TO_TICKS(100));         // se bloquea 100 ms
  }
}

void tareaSerial(void *pv) {
  int recibido;
  for (;;) {
    if (xQueueReceive(colaDatos, &recibido, portMAX_DELAY) == pdTRUE) {
      Serial.println(recibido);             // procesamiento / salida
    }
  }
}

void setup() {
  Serial.begin(115200);
  colaDatos = xQueueCreate(10, sizeof(int));
  xTaskCreatePinnedToCore(tareaSensor, "Sensor", 2048, NULL, 2, NULL, 1);
  xTaskCreatePinnedToCore(tareaSerial, "Serial", 2048, NULL, 1, NULL, 1);
}

void loop() {}
```

### Funciones principales de FreeRTOS

- `xTaskCreate()` / `xTaskCreatePinnedToCore()`: crea una tarea.
- `vTaskDelay()` / `vTaskDelayUntil()`: bloquea la tarea durante un tiempo (la segunda mantiene un período fijo).
- `vTaskDelete()`, `vTaskSuspend()`, `vTaskResume()`: controlan la vida de la tarea.
- `xQueueCreate()`, `xQueueSend()`, `xQueueReceive()`: colas.
- `xSemaphoreCreateBinary()`, `xSemaphoreCreateMutex()`, `xSemaphoreTake()`, `xSemaphoreGive()`: semáforos y mutex.

### Buenas prácticas de diseño

- Una tarea por responsabilidad (adquirir, procesar, comunicar, interfaz).
- Asignar mayor prioridad a lo que tiene plazos más estrictos.
- Evitar variables globales compartidas sin protección: usar colas o mutex.
- Dimensionar la pila con margen y verificarla con `uxTaskGetStackHighWaterMark()`.
- Mantener las ISR cortas.
- Usar un mutex para recursos compartidos como I2C, SPI o UART.

## 7. UART: comunicación serie asíncrona

**UART (Universal Asynchronous Receiver-Transmitter)** es un periférico que convierte datos paralelos en una secuencia de bits serie y viceversa. Es **asíncrona** porque **no existe una línea de reloj compartida**: el emisor y el receptor deben acordar de antemano la misma velocidad (baud rate).

### Líneas de comunicación

- **TX (Transmit):** salida de datos.
- **RX (Receive):** entrada de datos.
- **GND:** referencia común obligatoria.

La conexión es **cruzada**: el TX de un dispositivo va al RX del otro, y viceversa. Es **full duplex** (puede transmitir y recibir al mismo tiempo) y **punto a punto** (dos dispositivos).

### Trama UART

La línea permanece en nivel alto en reposo. Cada dato se envía dentro de una trama:

```
Reposo | START | D0 D1 D2 D3 D4 D5 D6 D7 | PARIDAD | STOP | Reposo
  1        0        (bit menos significativo primero)   (opc.)    1
```

- **Bit de inicio (start):** un bit en 0 que avisa el comienzo de la trama y sincroniza al receptor.
- **Bits de datos:** de 5 a 8 bits (lo habitual es 8). Se envía primero el bit menos significativo (LSB).
- **Bit de paridad (opcional):** detección simple de errores (par o impar).
- **Bit(s) de parada (stop):** 1, 1.5 o 2 bits en nivel alto que marcan el final de la trama.

La configuración más común es **8N1**: 8 bits de datos, sin paridad (No parity), 1 bit de parada.

### Parámetros importantes

- **Baud rate:** número de símbolos (bits) por segundo. Valores típicos: 9600, 19200, 57600, 115200.
- **Tiempo de bit:** `Tbit = 1 / baud`.
- **Velocidad útil:** en 8N1 cada byte ocupa 10 bits (1 inicio + 8 datos + 1 parada).

```
Bytes por segundo = baud / 10        (en 8N1)
115200 baud  ->  11520 bytes/s
```

- **Tolerancia:** como no hay reloj compartido, la diferencia de velocidad entre emisor y receptor debe ser pequeña (del orden de un par de por ciento) para que el receptor muestree cada bit en el momento correcto.

### Errores comunes

- **Error de trama (framing error):** no se detecta el bit de parada donde se esperaba (baud rate o formato distintos).
- **Error de paridad:** la paridad recibida no coincide con la calculada.
- **Desbordamiento (overrun):** llegan datos más rápido de lo que se leen y el búfer se llena.
- **Caracteres basura:** casi siempre indican velocidad o formato distintos entre los dos extremos.

### Niveles eléctricos

- **UART TTL/CMOS:** niveles de 0 V y 3.3 V (ESP32) o 5 V (Arduino UNO). No conectar 5 V directamente a un pin del ESP32.
- **RS-232:** niveles de ±3 a ±15 V y lógica invertida. Requiere un convertidor (por ejemplo MAX232).
- **RS-485:** señal diferencial para largas distancias y varios dispositivos.
- Los módulos USB-Serial (CP2102, CH340, FTDI) conectan la UART con el USB del computador.

### Ventajas y desventajas

| Ventajas | Desventajas |
| --- | --- |
| Solo 2 líneas de datos y GND | No hay reloj: requiere acordar la velocidad |
| Sencilla y muy extendida | Solo comunica 2 dispositivos (punto a punto) |
| Full duplex | Velocidad limitada frente a SPI |
| Sin dirección ni maestro | La detección de errores es básica |

### UART en el ESP32

El ESP32 clásico tiene **3 controladores UART**: UART0, UART1 y UART2. Cada uno cuenta con búfer **FIFO** por hardware para reducir la carga de la CPU.

| UART | Objeto en Arduino | TX por defecto | RX por defecto | Observación |
| --- | --- | --- | --- | --- |
| UART0 | `Serial` | GPIO 1 | GPIO 3 | Consola y programación por USB |
| UART1 | `Serial1` | GPIO 10 | GPIO 9 | Esos pines suelen estar ocupados por la flash: se deben reasignar |
| UART2 | `Serial2` | GPIO 17 | GPIO 16 | Libre para usuario |

```cpp
// UART2 con pines propios: baud 115200, formato 8N1, RX = 16, TX = 17
Serial2.begin(115200, SERIAL_8N1, 16, 17);

void loop() {
  if (Serial2.available()) {
    char c = Serial2.read();
    Serial.write(c);        // reenvía a la consola por UART0
  }
}
```

Funciones principales: `begin()`, `available()`, `read()`, `write()`, `print()`, `println()`, `flush()`, `end()`.

> UART0 se usa para cargar el programa y para el monitor serie. Si se conecta otro dispositivo a GPIO 1 y GPIO 3, puede interferir con la carga del código.

## 8. UARTs + GPIO Matrix

En el ESP32 las señales de los periféricos (UART, I2C, SPI, PWM, etc.) **no están fijas a un pin**. Existen dos caminos para conectar un periférico con un pin físico: el **IO_MUX** y la **GPIO Matrix**.

### IO_MUX (conexión directa)

- Cada pin tiene un multiplexor (IO_MUX) que permite elegir entre unas pocas funciones fijas (GPIO normal u otras funciones predeterminadas del pin).
- La señal va **directamente** del periférico al pin, con menor retardo.
- Recomendado para señales de **alta velocidad**.
- Los pines por defecto de UART0, UART1 y UART2 mostrados antes corresponden a este camino.

### GPIO Matrix (conexión flexible)

- Es una matriz de enrutamiento interna que conecta **casi cualquier señal de periférico con casi cualquier pin GPIO**.
- Permite **reasignar** los pines de TX y RX de una UART por software.
- Añade un pequeño retardo respecto al IO_MUX, por lo que no es la mejor opción para señales muy rápidas; para una UART a velocidades normales (hasta varios Mbaud) funciona sin problema.
- También permite enrutar una misma señal de entrada a varios periféricos, o fijar una entrada a un nivel constante.

```
Periférico (UART TX/RX)  --->  GPIO Matrix  --->  Pin GPIO elegido
Periférico (UART TX/RX)  --->  IO_MUX       --->  Pin predeterminado (camino directo)
```

### Reasignar pines de una UART

En Arduino, los pines se indican en `begin()`:

```cpp
// Serial2 usando GPIO 25 como RX y GPIO 26 como TX
Serial2.begin(9600, SERIAL_8N1, 25, 26);
```

En ESP-IDF se usa `uart_set_pin()`:

```c
uart_set_pin(UART_NUM_2,
             26,                  // TX
             25,                  // RX
             UART_PIN_NO_CHANGE,  // RTS
             UART_PIN_NO_CHANGE); // CTS
```

### Ventajas del GPIO Matrix

- Libera el diseño de la placa: se eligen los pines que mejor convengan al circuito impreso.
- Permite tener **varias UART** adicionales o mover una UART cuando sus pines por defecto están ocupados.
- Se puede disponer de más puertos serie de los que sugieren los pines por defecto.

### Restricciones al elegir pines

- **GPIO 34, 35, 36 y 39:** solo entrada (no sirven como TX).
- **GPIO 6 a 11:** conectados a la memoria flash en muchos módulos; no usar.
- **Pines de arranque (strapping):** GPIO 0, 2, 5, 12 y 15 influyen en el modo de arranque; evitar cargas que fuercen un nivel incorrecto durante el reinicio.
- Verificar siempre la hoja de datos del módulo o la placa concreta que se usa.

### Ejemplo: puente entre dos UART

```cpp
void setup() {
  Serial.begin(115200);                       // UART0 (consola, IO_MUX)
  Serial2.begin(9600, SERIAL_8N1, 25, 26);    // UART2 reasignada por GPIO Matrix
}

void loop() {
  if (Serial.available())  Serial2.write(Serial.read());
  if (Serial2.available()) Serial.write(Serial2.read());
}
```

## 9. Interfaz I2C en ESP32

El protocolo **I2C (Inter-Integrated Circuit)** es un sistema de comunicación serial síncrona que permite la conexión e intercambio de información entre diferentes dispositivos electrónicos mediante dos líneas principales.

### Líneas de comunicación

- **SDA (Serial Data):** Línea encargada de transmitir y recibir los datos.
- **SCL (Serial Clock):** Línea que proporciona la señal de reloj para sincronizar la comunicación.

### Características del protocolo I2C

- Utiliza únicamente dos líneas de comunicación.
- Permite conectar varios dispositivos al mismo bus.
- Cada dispositivo dispone de una dirección única dentro del bus.
- Utiliza comunicación síncrona.
- Permite la comunicación entre un controlador y diferentes dispositivos.
- Necesita resistencias pull-up en las líneas SDA y SCL.
- Admite diferentes velocidades de comunicación.
- Es **half duplex**: los datos viajan en un solo sentido a la vez por la línea SDA.

### Funcionamiento eléctrico

- Las líneas SDA y SCL son de **colector/drenador abierto**: los dispositivos solo pueden llevar la línea a nivel bajo; el nivel alto lo pone la resistencia pull-up.
- Valor típico de pull-up: **4.7 kΩ** a 3.3 V (entre 2.2 kΩ y 10 kΩ según la velocidad y la longitud del bus).
- Muchos módulos (OLED, MPU6050, BMP280) ya incluyen estas resistencias.
- Todos los dispositivos del bus deben compartir **GND** y trabajar al mismo nivel de voltaje (3.3 V con ESP32).

### Velocidades del bus

| Modo | Velocidad |
| --- | --- |
| Estándar (Standard) | 100 kHz |
| Rápido (Fast) | 400 kHz |

### Trama I2C

```
START | Dirección (7 bits) + R/W | ACK | Dato (8 bits) | ACK | ... | STOP
```

1. El controlador genera la condición **START** (SDA baja mientras SCL está en alto).
2. Envía la **dirección** del dispositivo de 7 bits más un bit **R/W** (0 = escritura, 1 = lectura).
3. El dispositivo direccionado responde con **ACK**.
4. Se transfieren bytes de datos; después de cada byte el receptor responde con ACK.
5. El controlador finaliza con la condición **STOP** (SDA sube mientras SCL está en alto).

### Conexión I2C con ESP32

En el ESP32 clásico, los pines predeterminados para la comunicación I2C son:

| Pin del ESP32 | Función      |
| ------------- | ------------ |
| GPIO 21       | SDA          |
| GPIO 22       | SCL          |
| 3V3           | Alimentación |
| GND           | Tierra       |

Los pines SDA y SCL pueden configurarse mediante software, dependiendo del modelo de ESP32 y de los requisitos del dispositivo conectado.

- El ESP32 clásico dispone de **2 controladores I2C** (`Wire` y `Wire1`), que pueden funcionar como controlador o como dispositivo.
- Gracias a la **GPIO Matrix** (sección 8), los pines de I2C se pueden reasignar a casi cualquier GPIO con salida.

### Elementos importantes de I2C

- **Controlador (Controller):** Dispositivo que inicia y controla la comunicación.
- **Dispositivo (Target):** Componente que responde a las solicitudes del controlador.
- **Dirección I2C:** Identificador utilizado para reconocer cada dispositivo conectado.
- **ACK:** Señal de reconocimiento que indica que un dispositivo recibió correctamente la información.
- **NACK:** Señal que indica que no se recibió el reconocimiento esperado.
- **Bus I2C:** Conjunto de líneas compartidas por los dispositivos conectados.
- **Clock stretching:** Un dispositivo lento puede mantener SCL en bajo para pedir más tiempo al controlador.

### Biblioteca Wire

La biblioteca `Wire.h` permite implementar la comunicación I2C en el entorno Arduino IDE.

Funciones principales:

- `Wire.begin()`: Inicializa la comunicación I2C.
- `Wire.beginTransmission()`: Inicia una transmisión hacia un dispositivo.
- `Wire.write()`: Envía datos.
- `Wire.endTransmission()`: Finaliza la transmisión.
- `Wire.requestFrom()`: Solicita información a un dispositivo.
- `Wire.available()`: Comprueba si existen datos disponibles.
- `Wire.read()`: Lee los datos recibidos.
- `Wire.setClock()`: Cambia la velocidad del bus (por ejemplo 400000).

### Ejemplo: escáner de direcciones I2C

```cpp
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);               // SDA = 21, SCL = 22

  for (uint8_t dir = 1; dir < 127; dir++) {
    Wire.beginTransmission(dir);
    if (Wire.endTransmission() == 0) {   // 0 = el dispositivo respondió con ACK
      Serial.print("Dispositivo en 0x");
      Serial.println(dir, HEX);
    }
  }
}

void loop() {}
```

### I2C dentro de un proyecto con RTOS

- Si varias tareas usan el mismo bus I2C, se debe proteger con un **mutex** para evitar que dos tareas lo usen a la vez.
- Una tarea de adquisición puede leer el sensor I2C y enviar los datos a otra tarea mediante una **cola**.

### I2C frente a UART

| Característica | UART | I2C |
| --- | --- | --- |
| Tipo | Asíncrona | Síncrona |
| Líneas | TX, RX, GND | SDA, SCL, GND |
| Dispositivos | 2 (punto a punto) | Varios en un mismo bus |
| Reloj | No | Sí (SCL) |
| Direccionamiento | No | Sí (7 bits) |
| Duplex | Full duplex | Half duplex |
| Uso típico | Consola, GPS, módulos GSM, Bluetooth | Sensores, pantallas OLED, RTC, expansores |

## 10. Resumen de conceptos fundamentales

| Concepto       | Definición                                                   |
| -------------- | ------------------------------------------------------------ |
| PDS            | Procesamiento digital de señales.                            |
| FFT            | Algoritmo para calcular la transformada discreta de Fourier. |
| Frecuencia     | Número de ciclos por segundo (Hz).                           |
| Muestreo       | Obtención de valores discretos de una señal.                 |
| Cuantificación | Asignación de niveles discretos de amplitud.                 |
| Codificación   | Representación binaria de los valores digitales.             |
| ADC            | Convertidor analógico-digital.                               |
| Nyquist        | Establece la frecuencia mínima de muestreo.                  |
| Aliasing       | Distorsión frecuencial por muestreo insuficiente.            |
| RTOS           | Sistema operativo con respuesta determinista en tiempo real. |
| Tarea          | Función con bucle infinito gestionada por el planificador.   |
| Cola           | Mecanismo FIFO para pasar datos entre tareas o desde ISR.    |
| Mutex          | Protege un recurso compartido con herencia de prioridad.     |
| FreeRTOS       | RTOS usado por el ESP32 (Arduino e ESP-IDF).                 |
| UART           | Comunicación serie asíncrona, sin reloj, con TX y RX.        |
| Baud rate      | Velocidad de la UART en bits por segundo.                    |
| 8N1            | 8 bits de datos, sin paridad, 1 bit de parada.               |
| IO_MUX         | Conexión directa periférico-pin, de menor retardo.           |
| GPIO Matrix    | Enrutamiento flexible de señales de periféricos a cualquier GPIO. |
| I2C            | Protocolo de comunicación serial síncrona.                   |
| SDA            | Línea de transmisión de datos.                               |
| SCL            | Línea de sincronización mediante reloj.                      |
| ESP32          | Microcontrolador con soporte para UART, I2C y FreeRTOS.      |

### Fórmulas importantes

**1. Frecuencia mínima de muestreo (Nyquist)**

```
fs >= 2 * fmax
```

**2. Período de muestreo**

```
Ts = 1 / fs
```

**3. Resolución frecuencial de la FFT**

```
Delta_f = fs / N
```

**4. Tiempo de bit en UART**

```
Tbit = 1 / baud
```

**5. Bytes por segundo en UART (8N1)**

```
Bytes/s = baud / 10
```

Donde:

- Ts: Período de muestreo.
- fs: Frecuencia de muestreo.
- Delta_f: Resolución en frecuencia.
- N: Número de muestras utilizadas en la FFT.
- baud: Velocidad de la UART en bits por segundo.
- Tbit: Duración de un bit.
