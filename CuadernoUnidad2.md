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
