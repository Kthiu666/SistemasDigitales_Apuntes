**Clase 09 — Introducción al procesamiento digital de señales (DSP)**  
***Sistemas Digitales · Unidad 2 (Semana 5)*** * · Ing. Luis Sinche Cueva · UNL*  
 *  
 * ***Tema:*** * Del sensor analógico al número en el ESP32 (base para la práctica del viernes: monitor de temperatura con LM35 y LCD).*  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OMQ2AABAAsSNBCkJfFSqwwIgHRiywEZJWQZeZ2ao9AAD+4lyruzq+ngAA8Nr1AOH8BeZxN/IIAAAAAElFTkSuQmCC)  
**Arranque: ¿cuántos números caben en N bits?**  
Con N bits tenemos 2^N valores posibles: 1 bit → 2, 3 bits → 8, **10 bits (Arduino UNO)** → 1024 (0..1023),  **12 bits (ESP32)** → 4096 (0..4095). Más bits significa partir la medición en pedazos más finos.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OUQmAABBAsSdYxKYXx1gmEBOIFfwTYUuwZWa2ag8AgL841uquzq8nAAC8dj05WgYLQTzjnAAAAABJRU5ErkJggg==)  
**1. Señales analógicas, digitales y DSP**  
El mundo real es continuo, pero el micro solo entiende números:  
- **Analógica = rampa:** cualquier valor en cualquier instante.  
- **Digital = escalera:** solo ciertos valores en instantes separados.  
El **DSP** consiste en convertir la señal en una lista de números y trabajar con ellos:  **convertir** (mV → °C),  **limpiar** (filtrar ruido),  **decidir** (activar alarma) y  **mostrar/enviar** (LCD, LED o red).  
Sensor (LM35: °C → mV) → ADC (muestrea y cuantiza) → Código (escala, filtra, decide) → Salida (LED, LCD, red)  
   
El **ADC** (*Analog to Digital Converter*) es el periférico que mide un voltaje y lo entrega como número; sin él el ESP32 no podría leer sensores analógicos.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNhwgJWEPcbJpnRgQU2QtIq6DIze3UGAMBf3Gu1VcfXEwAAXrseaIkEMIPgIvAAAAAASUVORK5CYII=)  
**2. Muestreo**  
Como no se puede medir en infinitos instantes, el ADC toma "fotos" a intervalos fijos (como una película de 24 fps):  
- **Muestra ** **x[n]** **:** valor en un instante (x[0], x[1], x[2]…).  
- **T_s (periodo):** tiempo entre muestras (s).  **f_s (frecuencia):** muestras por segundo (Hz).  
f_s = \frac{1}{T_s} \qquad \text{(ej. } T_s = 100\text{ ms} = 0.1\text{ s} \Rightarrow f_s = 10\text{ Hz)}  
Entre dos muestras el ADC no ve nada. Para no perder información se debe cumplir el **Teorema de Nyquist**:  
f_s > 2 \cdot f_{\max}  
Si muestreamos muy lento aparece el **aliasing**: el ADC "inventa" una señal lenta falsa (como las ruedas que parecen girar al revés en video). Su frecuencia falsa es f_{\text{falsa}} = |f - k \cdot f_s| (con el entero k que dé el menor resultado; ej. señal de 3 Hz con f_s = 4\text{ Hz} < 6\text{ Hz} → |3 - 4| = 1\text{ Hz}).  
**Caso temperatura:** cambia muy despacio (< 1\text{ Hz}), así que con 1 Hz ya cumple Nyquist, pero usaremos  **10 Hz** para promediar y quitar ruido. Ojo con la  **sostenibilidad**: muestrear más rápido de lo necesario no da más información y solo gasta CPU y energía.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNBCkJfE1pYGfHAiAU2QtIq6DIzW7UHAMBfnGt1V8fXEwAAXrse4dwF6o2O55YAAAAASUVORK5CYII=)  
**3. Cuantización**  
Cuantizar es redondear cada muestra al escalón más cercano (como medir 5,3 cm con una regla en cm y anotar 5: el 0,3 se pierde). Ese **error de cuantización** es como máximo  **\pm \frac{1}{2} escalón**.  
La **resolución** son los escalones disponibles (2^N), y la altura de un escalón es el  **LSB**:  
\text{LSB} = \frac{\text{fondo de escala}}{2^N}  
- **Arduino UNO (10 bits, 5 V):**5000\text{ mV} \div 1024 \approx 4.9\text{ mV} por escalón.  
- **ESP32 (12 bits, 0 dB, 1.1 V):**1100\text{ mV} \div 4096 \approx 0.27\text{ mV} por escalón.  
***Resolución ≠ Exactitud:*** * escalones pequeños dan mucho detalle, pero no garantizan estar cerca del valor real (como una balanza con 3 decimales descalibrada 50 g; en el ESP32 pasa algo parecido por el ruido).*  
**¿Cómo encuentra el número? (ADC tipo SAR):** hace una  **búsqueda binaria**, una pregunta por bit. En 3 bits con entrada 5,3: ¿\ge 4? Sí (1) → ¿\ge 6? No (0) → ¿\ge 5? Sí (1) → 101 = 5. Con 12 bits el ESP32 hace 12 preguntas para sacar un valor entre 0 y 4095.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNhwgJGkPcrHpnRgQU2QtIq6DIze3UGAMBf3Gu1VcfXEwAAXrseaJkELjbMzy0AAAAASUVORK5CYII=)  
**4. El ADC del ESP32**  
- **ADC1 (GPIO 32–39):** 8 canales, funciona con Wi-Fi →  **el que usaremos** (en concreto  **GPIO34**, solo entrada).  
- **ADC2 (GPIO 0, 2, 4, 12–15, 25–27):** 10 canales,  **no funciona con Wi-Fi** y tiene pines de *strapping* → evitarlo.  
**V_{\text{ref}} y atenuación ("el zoom")**  
El ESP32 se alimenta a 3,3 V pero su ADC tiene una regla interna de solo **\approx 1.1\text{ V}**. Para medir voltajes mayores usa un  **atenuador** interno que achica la señal (como el zoom de una cámara):  
| | | |  
|-|-|-|  
| **Atenuación** | **Rango confiable (medido por Espressif)** | **Zoom / Detalle** |   
| ADC_0db | 100 a 950 mV | Más cerca (escalones más finos) |   
| ADC_2_5db | 100 a 1250 mV | Intermedio |   
| ADC_6db | 150 a 1750 mV | Intermedio |   
| ADC_11db*(defecto)* | 150 a 3100 mV | Más lejos (achica ~3,5x) |   
   
*Nota:* cerca de 0 V y del máximo el ADC es impreciso. **Regla:** elegir la atenuación más baja que cubra el voltaje máximo del sensor (LM35 en aula < 950\text{ mV} → 0 dB; señal de 1,5 V → 6 dB; potenciómetro a 3V3 → 11 dB).  
**Calibración y ruido**  
Cada chip tiene pequeñas diferencias guardadas de fábrica en el **eFuse**:  
- ❌ analogRead(pin) → valor crudo (0–4095) sin calibrar.  
- ✅ analogReadMilliVolts(pin) → devuelve mV ya calibrados con el eFuse.  
Para el **ruido** (lecturas que tiemblan sin cambiar la temperatura):  **hardware** → condensador cerámico de  **100 nF (** **104** **)** entre el pin del sensor y GND, cerca del pin;  **software** → promediar muestras.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OMQ0AIAwAwZIgBKn1gjJsdGLBABMhuZt+/JaZIyJmAADwi9VP1NMNAABu1AaU4gUeBSGW2wAAAABJRU5ErkJggg==)  
**5. El sensor LM35**  
Entrega **10 mV por cada °C**, calibrado de fábrica (\approx 0.5\text{ °C} a 25 °C, mide de 2 a 150 °C):  
V = 10\text{ mV} \times T \qquad \Longrightarrow \qquad T = \frac{\text{mV}}{10}  
*(Ej.: 25 °C = 250 mV, 100 °C = 1000 mV, 150 °C = 1500 mV).*  
- **Conexión (cara plana de frente):**+Vs → VIN (5 V)*(exige mínimo 4 V; con 3V3 falla)* · Vout → GPIO34 *(máx. 1,5 V, totalmente seguro para el ESP32)* · GND → GND. ⚠️ Al revés se calienta al instante: desconectar enseguida.  
- **¿Por qué ** **0 dB** ** en Loja?** Con 11 dB (defecto) el rango confiable empieza en 150 mV ( **15 °C**) y en una mañana fría de Loja leería mal. Con 0 dB cubre  **10 a 95 °C** y con mejor resolución.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNhwgJWEPcbJpnRgQU2QtIq6DIze3UGAMBf3Gu1VcfXEwAAXrseaIkEMIPgIvAAAAAASUVORK5CYII=)  
**6. Procesar los números: escalar, filtrar y decidir**  
1. **Escalar a °C:** dividir entre 10.0 (no 10) para evitar la división entera en C (213 / 10 = 21 vs. 213 / 10.0 = 21.3).  
2. **Filtrar (media móvil + búfer circular):** promediar las últimas N muestras (y[n] = (x[n] + \dots + x[n-N+1]) \div N). Como el promedio de tus últimas 10 notas, un pico de ruido no mueve mucho el resultado. Con N = 10 a 10\text{ Hz} promediamos el último segundo.  
  - En un **búfer circular** (arreglo fijo de 10 posiciones donde lo nuevo reemplaza a lo más viejo), basta hacer suma = suma - vieja + nueva.  
  - **Trade-off (retardo):**\text{Tiempo de respuesta} = N \times T_s (10 \times 0.1\text{ s} = 1\text{ s}). N grande = señal lisa pero lenta; N pequeño = rápido pero con ruido.  
3. **Decidir con histéresis:** con un solo umbral (ej. 27 °C) el ruido hace parpadear la alarma (26,9 → 27,1 → 26,95). Usando  **dos umbrales** (enciende a 28 °C, apaga a 26 °C), el ruido no cruza ese margen de 2 °C — igual que la boya de una cisterna (arranca al 20 %, para al 90 %).  
