**Clase 10 — Manejo de pantallas LCD 16x2**  
***Asignatura:*** * Sistemas Digitales · * ***Unidad 2*** * (Semana 5)*  
 *  
 * ***Tema:*** * Cómo el ESP32 muestra información sin computadora*  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OQQmAABRAsSdYxZ4/mJjEsxE8W8GbCFuCLTOzVXsAAPzFuVZ3dXw9AQDgtesBxPEF3bv7x0IAAAAASUVORK5CYII=)  
**1. ¿Cómo funciona la pantalla LCD 16x2?**  
Tiene **16 columnas y 2 filas**, lo que nos da  **32 casillas** en total para escribir texto o números.  
Si miras una sola casilla de cerca, en realidad es una **matriz de 5 × 8 puntos** (5 columnas × 8 filas = 40 puntitos). Cada letra se forma encendiendo unos puntos y apagando otros. Un detalle curioso es que la  **última fila** (la fila 8) normalmente se deja libre para dibujar el cursor (la rayita que indica dónde se va a escribir).  
**El controlador HD44780 y el código ASCII**  
Por suerte, el ESP32 **no tiene que ir prendiendo punto por punto** para dibujar una letra. Detrás de la pantalla viene un chip controlador llamado  **HD44780** que ya sabe cómo dibujar cada carácter. Es como dictarle a una secretaria que ya sabe escribir: el ESP32 solo le dice *"escribe la A"* y el HD44780 se encarga de encender los puntos correctos.  
Pero como los micros hablan en números, lo que el ESP32 realmente manda es el **código ASCII**:  
| | | |  
|-|-|-|  
| **Carácter** | **Código ASCII** | **En binario** |   
| A | 65 | 0100 0001 |   
| B | 66 | 0100 0010 |   
| a | 97 | 0110 0001 |   
| 0 | 48 | 0011 0000 |   
| espacio | 32 | 0010 0000 |   
   
*E* *l carácter * *'5'* * tiene código ASCII * ***53*** *, no es lo mismo que mandar el número entero * *5* *. Si mandas el valor * *5* * en crudo, el controlador no va a dibujar un cinco sino un carácter especial/basura.*  
**Las tres memorias internas del HD44780**  
Para entender qué pasa adentro del controlador, sirve pensar en sus tres memorias con estas analogías:  
- **CGROM:** es el *"libro de caligrafía"*, trae grabadas de fábrica las formas de todas las letras y símbolos estándar.  
- **DDRAM:** es el *"tablero con las letras puestas"*, guarda el código ASCII que está actualmente en cada una de las 32 casillas (o sea, lo que vemos en pantalla).  
- **CGRAM:** son *"hojas en blanco"* donde podemos inventarnos hasta **8 caracteres propios** (posiciones del 0 al 7), como un ícono o el símbolo de grados.  
**Posición de cada casilla: **(columna, fila)  
Se cuenta desde **0**, igual que los arreglos en C, y ojo con el orden porque primero va la  **columna** y luego la  **fila**:  
- **Columnas:** de 0 a 15.  
- **Filas:**0 (arriba) y 1 (abajo).  
- Esquina superior izquierda: (0, 0) · Inferior izquierda: (0, 1).  
- Esquina superior derecha: (15, 0) · Última casilla abajo a la derecha: (15, 1).  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNBCkJfE1pYGfHAiAU2QtIq6DIzW7UHAMBfnGt1V8fXEwAAXrse4dwF6o2O55YAAAAASUVORK5CYII=)  
**2. Conexión directa: los 16 pines de la LCD**  
Aunque luego usaremos I2C para ahorrar cables, entender la conexión directa explica cómo se le habla realmente al HD44780:  
| | | |  
|-|-|-|  
| **Grupo** | **Pines** | **Para qué sirve** |   
| **Alimentación** | 1 VSS · 2 VDD | GND y 5 V |   
| **Contraste** | 3 V0 | Qué tan oscuros se ven los puntos (va a un potenciómetro) |   
| **Control** | 4 RS · 5 R/W · 6 E | Comando/dato · leer/escribir · *"lee ahora"* |   
| **Datos** | 7 a 14: D0–D7 | El byte (código de la letra o del comando) |   
| **Luz de fondo** | 15 A · 16 K | El LED de fondo (+ y −) |   
   
**¿Cómo le mandamos una letra? (**RS **, **R/W ** y **E **)**  
- **Pin ** **RS** ** (Register Select):** le avisa al controlador si lo que viene en los cables de datos es una orden o texto.  
  - RS = 0 → **comando** (ej. borrar la pantalla, mover el cursor: *"borra la pizarra"*).  
  - RS = 1 → **dato** (un carácter para mostrar: *"escribe la A"*).  
- **Pin ** **R/W** ** (Read/Write):** como casi siempre solo escribimos en la pantalla y nunca leemos de ella, se conecta directo a  **GND** y así nos ahorramos un pin del ESP32.  
- **Pin ** **E** ** (Enable):** funciona literalmente como el  **botón "enviar"** de un chat. Primero preparas todo (RS y los bits de datos), pero la pantalla no hace caso hasta que le das un pulso en E. El HD44780 captura el dato justo en el  **flanco de bajada** de E (lo mismo de flancos que vimos en semana 4).  
Entonces, escribir la letra 'A' se resume en 3 pasos:  
1. Poner RS = 1 (es un dato).  
2. Poner el código 65 en los pines de datos.  
3. Dar un pulso en E (*"lee ahora"*).  
Al hacerlo aparece la 'A' y el **cursor avanza solo** a la siguiente casilla porque el HD44780 actualiza la DDRAM automáticamente.  
**Modo 4 bits (partir el byte en dos mitades)**  
Mandar los 8 bits de golpe ocupa demasiado cableado. Para ahorrar pines, la LCD tiene un **modo 4 bits** donde el byte se envía en dos mitades (*nibbles*) usando solo **D4–D7**:  
- Para 'A' = 65 = 0100 0001:  
  1. Primera mitad: 0100 por D4–D7 + pulso en E.  
  2. Segunda mitad: 0001 por D4–D7 + pulso en E.  
Así dejamos D0–D3 sin conectar y ahorramos 4 pines del ESP32. Aun así, el costo de la conexión directa sigue siendo pesado: **6 pines GPIO** (RS, E, D4–D7),  **1 potenciómetro externo** para el contraste y unos  **12 cables** en la protoboard (fácil equivocarse o que se suelte alguno).  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNBCUrfDqrYGVDAgAU2QtIq6DIzW7UHAMBfHGt1V+fXEwAAXrseHCQGBEuErVgAAAAASUVORK5CYII=)  
**3. El módulo I2C: la misma pantalla con solo 4 cables**  
Para evitar ese enredo de cables se suelda atrás de la LCD un **módulo I2C** basado en el chip  **PCF8574**. Básicamente actúa como un  **intérprete / expansor de E/S**: el ESP32 le habla usando solo 2 cables de datos y el módulo se encarga de manejar las 8 salidas hacia la LCD (RS, E, D4–D7 y la luz de fondo).  
Además trae una gran ventaja práctica: **incluye su propio potenciómetro de contraste** (el tornillito azul atrás). Si enciendes la pantalla, prende la luz pero no se ve ninguna letra, casi siempre es porque hay que girar ese tornillito hasta ajustar el contraste.  
**I2C en resumen**  
I2C usa solo dos líneas de señal:  
- **SDA** **:** datos (por donde viajan los bits).  
- **SCL** **:** reloj (marca el ritmo al que se lee cada bit).  
Funciona como **un pasillo con apartamentos**: varios dispositivos pueden compartir exactamente los mismos 2 cables; cada uno tiene su dirección única y el ESP32 "toca la puerta" del que necesita.  
En el caso de estos módulos LCD, su dirección suele ser **0x27** (chip PCF8574T) o  **0x3F** (chip PCF8574AT). Si el código compila pero no muestra nada y no sabes cuál de las dos direcciones trae tu módulo, se sube un  **Escáner I2C**, que es un programita corto que prueba todas las direcciones y te imprime por serial cuál respondió.  
**Conexión al ESP32 y el tema de los 5 V vs. 3,3 V**  
Solo hacen falta **4 cables** (usando jumpers  **hembra-macho**, ya que el módulo tiene pines macho: la punta hembra va al módulo y el macho a la protoboard):  
| | |  
|-|-|  
| **Pin del módulo I2C** | **Pin en el ESP32** |   
| GND | GND |   
| VCC | VIN (5 V) |   
| SDA | GPIO21 |   
| SCL | GPIO22 |   
   
***¿No se quema el ESP32 (3,3 V) si la LCD va a 5 V?***  
- *En conexión directa no pasa nada porque la LCD solo recibe señales del ESP32 y reconoce un * *"1"* * lógico desde 2,2 V (3,3 V le sobra).*  
- *Con el módulo I2C, sus resistencias * *pull-up* * están conectadas a 5 V, pero la corriente que termina entrando al ESP32 es diminuta (\approx 0.2\text{ mA}). En un diseño profesional lo ideal sería poner un * ***conversor de nivel lógico (3,3 V ↔ 5 V)*** *, pero para las prácticas del curso la conexión directa a 5 V es aceptable.*  
**Comparativa rápida: Directa vs. Módulo I2C**  
| | | |  
|-|-|-|  
| **Característica** | **Conexión directa** | **Módulo I2C** |   
| Pines del ESP32 | 6 | 2 |   
| Cables totales | \approx 12 + potenciómetro | 4 |   
| Contraste | Potenciómetro externo | Tornillo azul integrado |   
| Velocidad | Más rápida | Suficiente para texto |   
| Simulación en Wokwi | Sí | Sí |   
   
Para mostrar lecturas de temperatura o mensajes de texto, I2C gana por goleada en orden y ahorro de pines.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OMQ2AABAAsSNhYMEBIpD4ArCJDyywEZJWQZeZOaorAAD+4l6rrTq/ngAA8Nr+AEqmA1hl45m5AAAAAElFTkSuQmCC)  
**4. Programar la pantalla con **LiquidCrystal I2C  
Para no tener que programar a mano RS, E ni partir bytes en nibbles, usamos la librería **LiquidCrystal I2C** ** (de Frank de Brabander)** desde el Administrador de librerías del Arduino IDE. Si al compilar sale un aviso diciendo que *"puede ser incompatible con ESP32"*, simplemente se ignora porque funciona sin problemas.  
**Funciones principales que vamos a usar**  
| | |  
|-|-|  
| **Función** | **Qué hace** |   
| LiquidCrystal_I2C lcd(0x27, 16, 2); | Crea el objeto pantalla (dirección I2C, columnas, filas) |   
| lcd.init(); | Inicializa el HD44780 en modo 4 bits |   
| lcd.backlight(); / lcd.noBacklight(); | Enciende o apaga el LED de luz de fondo |   
| lcd.setCursor(col, fila); | Coloca el cursor en esa casilla (empezando en 0) |   
| lcd.print("T: 21.3"); | Escribe texto o números desde la posición actual |   
| lcd.clear(); | Borra toda la pantalla *(es lento, tarda \approx 2\text{ ms})* |   
   
**Planificar las casillas antes de tirar código**  
Antes de programar conviene dibujar la cuadrícula de 16×2 para saber exactamente dónde va cada cosa y no andar adivinando coordenadas:  
Columna:  0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15  
 Fila 0:  |T|e|m|p|:| |2|1|.|3|  | C|  |  |  |  |  
 Fila 1:  |A|l|a|r|m|a|:| |N|O|  |  |  |  |  |  |  
   
La idea inteligente aquí es separar lo fijo de lo que cambia:  
- **Texto fijo (** **"Temp:"** ** y ** **"Alarma:"** **):** se escribe una sola vez en setup(). No tiene sentido volverlo a mandar mil veces.  
- **Datos variables:** solo actualizamos el número de temperatura (desde la columna 6, fila 0) y el "SI" / "NO" (desde la columna 8, fila 1) dentro de loop().  
**Cómo actualizar sin parpadeo ni "basura" vieja**  
Hay dos errores súper típicos al refrescar una LCD:  
1. **Parpadeo:** llamar a lcd.clear() en cada iteración del loop(). Como borrar tarda ~2 ms, la pantalla queda en blanco un instante cada vez y se ve parpadeando feo.  
2. **Restos de caracteres viejos:** si antes decía "25.10" (5 caracteres) y ahora la temperatura baja a "9.5" (3 caracteres), los últimos dígitos no se borran solos y en pantalla queda "9.510".  
**Solución:** nunca abusar de clear(); simplemente mover el cursor al inicio del valor y sobrescribirlo  **rellenando con espacios** al final para mantener un ancho fijo (así los espacios borran cualquier dígito sobrante sin hacer parpadear nada).  
**Caracteres personalizados (ej. el símbolo de grados **° **)**  
Como la tabla ASCII estándar de la LCD no trae el símbolo ° directamente donde uno espera, lo podemos dibujar en la **CGRAM** (recordemos que caben hasta 8 caracteres propios, del 0 al 7).  
Cada una de las 8 filas de la casilla se escribe como un número binario de **5 bits** (1 = punto encendido, 0 = apagado). Para el circulito de grados °:  
- Fila 0: 00110  
- Fila 1: 01001  
- Fila 2: 01001  
- Fila 3: 00110  
- Filas 4 a 7: 00000  
En el código se guarda ese arreglo con lcd.createChar(0, grado); y después, cada vez que queremos imprimirlo, usamos lcd.write(0);.  
**Sostenibilidad: cuidar la luz de fondo**  
Un último detalle importante: en un módulo LCD, **la luz de fondo es lo que más energía consume** porque es un LED prendido todo el tiempo. Si el dispositivo funciona a batería o está monitoreando todo el día cuando nadie lo ve, lo ideal es apagarla con lcd.noBacklight() y encenderla solo cuando salte una alarma o alguien presione un botón. Menos consumo significa menos energía gastada y más vida útil para el equipo.  
