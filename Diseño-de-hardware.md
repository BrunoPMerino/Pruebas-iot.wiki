# Diseño de Hardware

## Descripción General

El sistema fue implementado utilizando un **Arduino Uno** como unidad central de procesamiento, conectado a tres sensores ambientales y a un conjunto de actuadores para notificación local.

El diseño se realizó sobre protoboard, priorizando simplicidad, organización del cableado y estabilidad eléctrica.

---

## Esquemático / Diagrama

![Esquemático del Prototipo](https://raw.githubusercontent.com/BrunoPMerino/Pruebas-iot/main/Esquematico-prototipo.BMP)

El cableado es el siguiente:

- PMS5003: RX/TX + 5V/GND
- MQ135: A0 + 5V/GND
- BME280: SDA/SCL + 3.3V/5V según módulo
- LCD: SDA/SCL + dirección I2C
- LED RGB: pines PWM
- Buzzer: pin digital

---

## Microcontrolador: Arduino Uno

El Arduino Uno actúa como núcleo del sistema, encargándose de:

- Leer señales digitales y analógicas.
- Gestionar el bus I2C compartido.
- Procesar las variables ambientales.
- Controlar los actuadores (LCD, LED RGB y buzzer).

### Especificaciones técnicas relevantes

- Microcontrolador: ATmega328P
- Voltaje de operación: 5V
- Voltaje de entrada recomendado: 7–12V
- Entradas analógicas: 6 (10 bits de resolución)
- Pines digitales: 14 (6 PWM)
- Frecuencia de reloj: 16 MHz
- Memoria Flash: 32 KB

Se seleccionó esta plataforma por:

- Disponibilidad inmediata.
- Facilidad de programación.
- Compatibilidad con múltiples sensores.
- Bajo costo.

---

## Sensores Utilizados

---

### PMS5003 – Sensor de Material Particulado

- Comunicación: UART (9600 bps).
- Voltaje de operación: 5V.
- Corriente típica: ~100 mA.
- Rango de medición: 0 – 500 µg/m³.
- Tiempo de respuesta: < 10 segundos.
- Tamaño de partícula detectada: PM1.0, PM2.5 y PM10.
- Método de medición: Dispersión láser.

Se conecta a pines digitales configurados como RX/TX mediante `SoftwareSerial`.

El sistema valida las tramas recibidas (estructura de 32 bytes) para evitar errores de lectura o corrupción de datos.

---

### MQ135 – Sensor de Gases

- Tipo: Sensor analógico basado en resistencia sensible a gases.
- Voltaje de operación: 5V.
- Consumo típico: ~150 mA (incluye calentador interno).
- Tiempo de precalentamiento recomendado: 24–48 horas (estabilización inicial).
- Rango estimado: 10 – 1000 ppm (dependiente de calibración).
- Sensible a: NH3, NOx, alcohol, benceno, humo y CO₂.

Conexión: Pin A0 del Arduino.

Entrega una señal analógica proporcional a la concentración de gases.  
El valor leído es convertido a voltaje y estimado en ppm utilizando curva de calibración empírica.

Debido a su naturaleza resistiva, presenta variabilidad ambiental y requiere calibración cuidadosa.

---

### BME280 – Sensor Ambiental (Temperatura, Humedad y Presión)

- Comunicación: I2C (dirección típica 0x76 o 0x77).
- Voltaje de operación: 3.3V (muchos módulos incluyen regulador para 5V).
- Rango de temperatura: -40°C a 85°C.
- Precisión temperatura: ±1°C.
- Rango de humedad: 0 – 100 %RH.
- Precisión humedad: ±3 %RH.
- Rango de presión: 300 – 1100 hPa.
- Precisión presión: ±1 hPa.
- Resolución configurable mediante oversampling.

Se conecta a SDA (A4) y SCL (A5).

Incluye filtrado digital interno configurable para mejorar estabilidad de medición.

El uso de I2C permite reducir el número de cables y simplificar el montaje.

---

## Actuadores

---

### Pantalla LCD 16x2 (I2C)

- Comunicación: I2C compartido con BME280.
- Dirección típica: 0x27 o 0x3F.
- Voltaje de operación: 5V.
- Muestra variables ambientales y estado del aire.

Reduce el número de pines utilizados gracias al módulo I2C integrado.

---

### LED RGB (Cátodo Común)

- Conexión: Pines PWM.
- Voltaje típico por canal: ~2V (R), ~3V (G/B).
- Requiere resistencias limitadoras de corriente (220–330Ω).

Permite representar visualmente el estado del aire:

- Verde → Bueno
- Amarillo → Moderado
- Rojo → Peligroso

---

### Buzzer Activo

- Voltaje de operación: 5V.
- Conexión digital directa.
- Consumo bajo.
- Genera:
  - Silencio en estado seguro.
  - Sonido intermitente en advertencia.
  - Sonido continuo en peligro.

---

## Bus I2C Compartido

El sistema utiliza un único bus I2C para:

- BME280
- Pantalla LCD

Ambos dispositivos operan con direcciones distintas, permitiendo coexistencia sin conflicto.

Se fijó la velocidad del bus en 100 kHz para mayor estabilidad y compatibilidad.

---

## Alimentación y Consideraciones Eléctricas

- Fuente de alimentación: 5V vía USB.
- Distribución común de GND.
- Se recomienda el uso de resistencias pull-up en el bus I2C si la longitud del cableado es considerable.
- El MQ135 requiere período de precalentamiento para lecturas estables.
- Se recomienda evitar cables largos en UART e I2C para reducir interferencias.
- El PMS5003 puede generar ruido eléctrico momentáneo al activar el ventilador interno.

---

## Justificación del Diseño Físico

El diseño sobre protoboard permitió:

- Flexibilidad para pruebas.
- Modificación rápida de conexiones.
- Validación progresiva por módulos.

Como mejora futura, el sistema podría migrarse a una PCB dedicada para:

- Reducir tamaño.
- Mejorar robustez mecánica.
- Optimizar distribución eléctrica.
- Reducir interferencias electromagnéticas.

---

## Referencias Técnicas (Datasheets)

Las especificaciones técnicas presentadas en esta sección fueron consultadas a partir de los siguientes documentos:

- **PMS5003 – Plantower Particulate Matter Sensor**  
  Datasheet:  
  https://es.scribd.com/document/365912000/Datasheet-Sensor-PMS5003

- **MQ135 – Gas Sensor**  
  Hoja de datos:  
  https://www.alldatasheet.com/datasheet-pdf/view/1307647/WINSEN/MQ135.html

- **BME280 – Bosch Environmental Sensor**  
  Datasheet:  
  https://www.alldatasheet.com/datasheet-pdf/view/1132060/BOSCH/BME280.html

- **ATmega328P – Microcontrolador del Arduino Uno**  
  Datasheet oficial:  
  https://docs.arduino.cc/resources/datasheets/A000066-datasheet.pdf