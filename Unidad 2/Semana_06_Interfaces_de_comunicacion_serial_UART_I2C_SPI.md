# Semana 6 — Interfaces de comunicación serial: UART, I2C y SPI

> **Asignatura:** Sistemas Digitales · **Unidad 2** (Semana 2)  
> **Docente:** Ing. Luis Sinche Cueva · Carrera de Computación · UNL  
> **Objetivo (R2):** Entender cómo viajan los bits entre el ESP32 y otros dispositivos usando UART, I2C y SPI, y saber cuál conviene elegir en cada proyecto.

---

## Arranque de clase

Desde la semana 1 venimos poniendo `Serial.begin(115200);` y `Serial.println("Hola");`, pero recién hoy vimos qué pasa realmente por dentro. Como el ESP32 tiene pocos pines libres, no conviene mandar 8 bits a la vez en paralelo (8 cables); por eso casi todo se conecta en **serie**, mandando un bit detrás de otro por muy pocos cables:

```text
  PC / Otro ESP32  <-- UART -->  [ ESP32 ]  <-- I2C -->  LCD 16x2 / Sensores
  Tarjeta SD       <-- SPI  -->  [       ]  <-- SPI -->  Memoria flash / TFT
```

---

## 1. Fundamentos (vocabulario base)

Antes de comparar las tres interfaces, anotamos lo mínimo para no perdernos:

- **Bit, byte y voltajes:** un bit es `0` o `1` (en el ESP32: `0 V` = `0`, `3,3 V` = `1`). Un byte son 8 bits; por ejemplo `'A'` = `65` = `01000001`, donde `b7` es el **MSB** (más significativo) y `b0` el **LSB** (menos significativo).
- **GND común (clave):** `GND` es la referencia de `0 V`. Si dos placas se comunican **deben unir sus GND**, porque si no, "3,3 V" no significa lo mismo para las dos (es como medir la altura de dos personas sin pararse en el mismo piso).
- **Protocolo y trama:** el **protocolo** son las reglas que acuerdan ambos lados (cables, velocidad, orden) y la **trama** es el paquete completo que viaja (`Control | DATOS | Control`), como una carta metida en su sobre.
- **TX, RX y buffer:** `TX` transmite (*la boca*), `RX` recibe (*el oído*) y el **buffer** es una memoria pequeña (*el buzón*) donde esperan los bytes que llegaron hasta que el código los lee.
- **Síncrono vs. asíncrono:**
  - **Síncrono** (*I2C, SPI*): lleva un cable de reloj que marca cada tic, como una orquesta con director.
  - **Asíncrono** (*UART*): no lleva cable de reloj; ambos lados acuerdan la velocidad antes de empezar, como dos músicos que pactan el mismo ritmo.
- **Baudios y tiempo de bit:** baudios = bits por segundo en el cable.
  $$\text{Tiempo de bit} = \frac{1}{\text{baudios}}$$
  A `9600` baudios cada bit dura `104 µs`; a `115 200` baudios dura `8,7 µs`.
- **Sentido:**
  - **Simplex:** un solo sentido (radio comercial).
  - **Half-duplex:** ambos sentidos, pero por turnos (walkie-talkie -> **I2C**).
  - **Full-duplex:** ambos sentidos a la vez (llamada telefónica -> **UART** y **SPI**).
- **Punto a punto vs. Bus:** punto a punto conecta solo dos equipos (`A` y `B`). En un **bus**, un **maestro** dirige y varios **esclavos (periféricos)** responden solo cuando los llaman por su **dirección** (como el profe llamando por número de lista).

---

## 2. UART (*Universal Asynchronous Receiver-Transmitter*)

Es la que usamos con el Monitor Serie. Me ayudó bastante la analogía de **comunicarse con una linterna**: ambos acuerdan cuánto dura cada destello (baudios); mientras no hay mensaje la linterna queda encendida (`1`, reposo), y cuando se apaga (`0`) avisa que empieza un dato.

### Trama `8N1` y orden de envío

`8N1` significa **8 bits de datos**, **N**ingún bit de paridad y **1 bit de parada**. Ojo con esto porque es fácil equivocarse: **UART manda primero el LSB (`b0`)**, así que los bits salen al revés de como los escribimos (como leer `2026` de derecha a izquierda: `6, 2, 0, 2`).

Ejemplo con `'A'` (`65` = `01000001`):

```text
Reposo | Inicio | D0  D1  D2  D3  D4  D5  D6  D7 | Parada | Reposo
   1   |   0    |  1   0   0   0   0   0   1   0 |   1    |   1
```

- Cada byte termina ocupando **10 bits** en el cable (`1 inicio + 8 datos + 1 parada`; el reposo no cuenta como bit).
- Por eso la fórmula práctica es **$\text{bytes/s} = \text{baudios} \div 10$**:
  - A **9600 baudios**: `104 µs/bit` -> `≈ 1,04 ms/byte` -> **960 bytes/s**.
  - A **115 200 baudios**: `8,7 µs/bit` -> **11 520 bytes/s**.

### ¿Cómo lee sin reloj?
1. Detecta la bajada del bit de inicio (`1 -> 0`).
2. Espera **medio tiempo de bit** para quedar justo en el centro.
3. Desde ahí, muestrea un bit cada tiempo de bit.

Aunque aguanta un desfase pequeño ($\approx 2\text{–}3\%$), si pongo `115200` en el código y `9600` en el Monitor Serie, lee en los instantes equivocados y por eso salen caracteres basura (`⸮⸮⸮`).

### Conexión, voltajes y UART en el ESP32

- **Conexión física:** los cables **se cruzan** (`TX -> RX` y `RX -> TX`, boca con oído), más **GND común** y misma velocidad.
- **Cuidado con los voltajes (sostenibilidad):** el ESP32 trabaja a **3,3 V**. El `TX` de un **Arduino UNO** entrega **5 V**, así que hacia el `RX` del ESP32 hay que poner un divisor de voltaje o conversor de nivel. **RS-232** usa `±3` a `±15 V` con lógica invertida y nunca se conecta directo. Quemar una placa por voltaje termina generando basura electrónica (*e-waste*).
- **USB no es UART:** `PC <-- USB --> Chip CP2102 / CH340 <-- UART0 (GPIO1/3) --> ESP32`. El chip de la placa traduce entre USB y UART.

| UART | En Arduino | Pines | Uso en el ESP32 |
| :--- | :--- | :--- | :--- |
| **UART0** | `Serial` | `GPIO1` (TX), `GPIO3` (RX) | Monitor Serie y carga del programa (no tocar) |
| **UART1** | `Serial1` | Se indican al iniciar | Sus pines por defecto (`GPIO9–10`) son de la flash: siempre reasignar |
| **UART2** | `Serial2` | `GPIO16` (RX2), `GPIO17` (TX2) | **Libre: el más cómodo para las prácticas** |

Además, UART es un periférico de hardware: arma la trama, mide tiempos y llena el buffer solo, sin ocupar a la CPU.

---

## 3. I2C (*Inter-Integrated Circuit*)

Sirve para conectar **muchos dispositivos con solo 2 cables** compartidos (`SDA` datos y `SCL` reloj, más `GND`). Aquí **no se cruzan** (`SDA–SDA`, `SCL–SCL`). Funciona como un **aula con número de lista**: el maestro marca el ritmo (`SCL`), llama por dirección y quien recibe confirma con un **ACK**.

### Drenaje abierto y resistencias *pull-up*
Ningún dispositivo empuja la línea a `3,3 V`; solo pueden **bajarla a `0 V` o soltarla** (*drenaje abierto*). Una resistencia **pull-up** (`4,7` a `10 kΩ`) vuelve a subir el cable cuando todos lo sueltan (como una puerta con resorte). Gracias a esto, si dos dispositivos bajan la línea a la vez, **no hay cortocircuito**.

### Conversación paso a paso y regla de oro

```text
[ START ] -> [ Dirección (7 bits) + R/W ] -> [ ACK ] -> [ Dato (8 bits, MSB primero) ] -> [ ACK ] -> [ STOP ]
```

- **Regla de oro del reloj:** `SDA` solo puede cambiar mientras `SCL` está en **bajo**, y se lee mientras `SCL` está en **alto**. La única excepción son **`START`** y **`STOP`** (`SDA` cambia con `SCL` en alto), para que nadie los confunda con bits de datos.
- **Bit R/W:** `0` = escribir, `1` = leer.
- **ACK y NACK (9.º tic):** si quien recibe baja `SDA` a `0` es **ACK** (*"recibido"*); si nadie la baja y queda en `1` por la *pull-up* es **NACK** (*"nadie respondió"* o *"no quiero más datos"*). Por eso cada byte ocupa **9 bits** en el cable (`8 + ACK`).

### Direcciones, velocidad y el ESP32
- **Direcciones (7 bits):** 128 combinaciones, $\approx 112$ útiles (en hex; ej. la LCD suele ser `0x27` con `PCF8574` o `0x3F` con `PCF8574A`). Si dos módulos coinciden, muchos traen puentes (`A0–A2`) para cambiarla.
- **Velocidades:** `100 kHz` (estándar, sobra para LCD) y `400 kHz` (modo rápido).
- **Cómo funciona nuestra LCD por dentro:** el ESP32 habla por 2 cables I2C con el `PCF8574`, y ese chip convierte el byte a 8 pines en paralelo para el `HD44780` (el potenciómetro azul solo ajusta contraste, no la comunicación).
- **I2C en el ESP32:** trae 2 controladores de hardware, en Arduino se usa `Wire` y sus pines por defecto son **`GPIO21` (SDA)** y **`GPIO22` (SCL)** (se pueden cambiar). Es para distancias cortas porque el estándar admite hasta `400 pF` de capacitancia acumulada.

---

## 4. SPI (*Serial Peripheral Interface*)

Cuando hace falta **mucha velocidad** (decenas de MHz) se usa SPI. La idea es **tocar el hombro (`CS`) y pasarse pelotas al ritmo del reloj**: no hay direcciones ni ACK, solo selección por cable e intercambio continuo.

### Los 4 cables (no se cruzan: `MOSI–MOSI`, `MISO–MISO`)

| Cable | Nombre *(nuevo)* | Sentido | Función |
| :--- | :--- | :--- | :--- |
| **SCK** | Serial Clock | Maestro -> esclavo | Reloj; solo lo genera el maestro |
| **MOSI** | Master Out, Slave In *(COPI)* | Maestro -> esclavo | Datos que envía el maestro |
| **MISO** | Master In, Slave Out *(CIPO)* | Esclavo -> maestro | Datos que devuelve el esclavo |
| **CS / SS** | Chip Select | Maestro -> 1 esclavo | Activo en bajo (`0 V`): *"te hablo a ti"* |

- **Varios esclavos:** comparten `SCK`, `MOSI` y `MISO`, pero cada uno necesita su propio cable `CS` (3 esclavos = `3 + 3 = 6` cables + GND). Ese es el precio de SPI: gasta más pines.

### Por dentro: dos registros en anillo y los 4 modos

Maestro y esclavo tienen cada uno un registro de desplazamiento de 8 bits conectados en anillo (`MOSI` ida, `MISO` vuelta). Tras **8 tics**, los dos intercambiaron su byte completo:
- Es **full-duplex real**: siempre se envía y se recibe en cada tic.
- **Para leer hay que enviar:** si el maestro solo quiere leer, manda un byte de relleno (`0x00` o `0xFF`) para generar los tics.
- Lo normal es **MSB primero** y sin bits de inicio/parada (`CS` marca inicio y fin).

**Los 4 modos de SPI** combinan `CPOL` (reloj en reposo: `0` o `1`) y `CPHA` (flanco en que se lee: `0` = 1.º, `1` = 2.º):
- **Modo 0 (`CPOL 0, CPHA 0`):** el más común (usar por defecto si no se sabe).
- **Modo 3 (`CPOL 1, CPHA 1`):** usado en algunas tarjetas SD y sensores.
- Siempre hay que revisar el datasheet del esclavo; si no coincide el modo, llegan datos corridos o basura.

### SPI en el ESP32
- **`SPI0` y `SPI1`:** ocupados por la memoria flash (**`GPIO6` al `11` prohibidos**).
- **`SPI2` (HSPI)** y **`SPI3` (VSPI):** libres. Arduino usa `VSPI` por defecto:
  - `SCK = GPIO18` · `MISO = GPIO19` · `MOSI = GPIO23` · `CS = GPIO5`

---

## 5. Comparación final y cuándo usar cada una

| Característica | UART | I2C | SPI |
| :--- | :--- | :--- | :--- |
| **Cables (sin GND)** | 2 (`TX`, `RX`) | 2 (`SDA`, `SCL`) | `3 + 1 CS` por esclavo |
| **Reloj** | No (asíncrono) | Sí (síncrono) | Sí (síncrono) |
| **Sentido** | Full-duplex | Half-duplex | Full-duplex |
| **Elige destino** | Punto a punto (solo 2) | Dirección de 7 bits | Cable `CS` |
| **Confirma (ACK)** | No | Sí (`ACK`) | No |
| **Orden de bits** | LSB primero | MSB primero | MSB primero |
| **Velocidad típica** | `9600–115 200` bps | `100–400` kHz | Varios / decenas de MHz |
| **¿Se cruzan cables?** | **Sí** (`TX -> RX`) | No | No |

**Resumen para elegir rápido:**
- **UART:** dos equipos conversando entre sí (PC, GPS, GSM, otro micro).
- **I2C:** muchos dispositivos lentos y pocos pines libres (sensores, LCD con adaptador, reloj RTC, EEPROM).
- **SPI:** cuando se necesita velocidad para mover muchos datos (tarjeta SD, pantalla TFT a color, memoria flash, RFID).

---

## Actividad en clase (ejercicios resueltos)

1. **¿Cuánto tarda en enviarse `"Hola"` a 9600 baudios en `8N1`?**  
   Son 4 caracteres = 4 bytes × 10 bits = 40 bits. A `104 µs` por bit: $40 \times 104\ \mu\text{s} \approx 4.17\text{ ms}$ (o $4 / 960\text{ s} \approx 4.17\text{ ms}$).
2. **Trama `8N1` completa de la letra `'B'` (`0x42` = `01000010`):**  
   Recordando que sale LSB primero (`b0 -> b7`): `Inicio (0)` | `0 1 0 0 0 0 1 0` | `Parada (1)` -> **`0 01000010 1`**.
3. **5 sensores al ESP32 y solo 2 pines libres:** **I2C**, porque todos comparten `SDA` y `SCL` y cada uno responde a su dirección.
4. **Pantalla a color que se redibuja muchas veces por segundo:** **SPI**, porque alcanza decenas de MHz y soporta un volumen alto de datos.

---

## Declaración de uso de IA

Para este documento utilicé **Google Gemini** (mediante Antigravity) únicamente como herramienta de apoyo para pasar mis apuntes de clase a formato Markdown y organizarlos con tablas, esquemas y secciones claras que me faciliten repasar y estudiar para evaluaciones y prácticas. Todo el contenido corresponde a los temas vistos en clase y a mi propia comprensión.

- **Modelo utilizado:** Google Gemini (Antigravity)
- **Prompt utilizado:** *"Pasa mis apuntes de clase sobre UART, I2C y SPI a formato Markdown, ordénalos por temas con tablas y esquemas sencillos, sin emojis y manteniendo un tono natural de apuntes de estudiante para poder usarlos para estudiar."*
