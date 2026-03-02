# Diseño de Hardware

## Descripción General

El sistema fue implementado utilizando un **Arduino Uno** como unidad central de procesamiento, conectado a tres sensores ambientales y a un conjunto de actuadores para notificación local.

El diseño se realizó sobre protoboard, priorizando simplicidad, organización del cableado y estabilidad eléctrica.

---
## Esquematico / Diagrama
![Diagrama UML Clases](https://raw.githubusercontent.com/BrunoPMerino/Pruebas-iot/main/Esquematico-prototipo.BMP)
El cableado es el siguiente:

- PMS5003: RX/TX + 5V/GND
- MQ135: A0 + 5V/GND
- BME280: SDA/SCL + 3.3/5V según módulo
- LCD: SDA/SCL + dirección I2C
- LED: pines PWM
- Buzzer: pin digital

---

## Microcontrolador: Arduino Uno

El Arduino Uno actúa como núcleo del sistema, encargándose de:

- Leer señales digitales y analógicas.
- Gestionar el bus I2C compartido.
- Procesar las variables ambientales.
- Controlar los actuadores (LCD, LED RGB y buzzer).

Se seleccionó esta plataforma por:

- Disponibilidad inmediata.
- Facilidad de programación.
- Compatibilidad con múltiples sensores.
- Bajo costo.

---

## Sensores Utilizados

### PMS5003 – Material Particulado

- Comunicación: UART mediante SoftwareSerial.
- Mide: PM1.0, PM2.5 y PM10.
- Se conecta a pines digitales configurados como RX/TX virtuales.
- Opera a 5V.

El sistema valida las tramas recibidas para evitar errores de lectura.

---

### MQ135 – Gases

- Tipo: Sensor analógico.
- Conexión: Pin A0 del Arduino.
- Entrega señal proporcional a concentración de gases.
- Requiere resistencia de carga y calibración inicial.

El valor analógico es convertido a voltaje y posteriormente estimado en ppm.

---

### BME280 – Temperatura, Humedad y Presión

- Comunicación: I2C (SDA A4 / SCL A5).
- Opera en bus compartido.
- Incluye filtrado interno configurable.

El uso de I2C permite reducir el número de cables y simplificar el montaje.

---

## Actuadores

### Pantalla LCD 16x2 (I2C)

- Comunicación: I2C compartido con BME280.
- Muestra variables ambientales y estado del aire.
- Reduce pines utilizados gracias al módulo I2C integrado.

---

### LED RGB

- Conexión: Pines PWM.
- Permite representar visualmente el estado del aire:
  - Verde → Bueno
  - Amarillo → Moderado
  - Rojo → Peligroso

Se asume configuración de cátodo común.

---

###  Buzzer Activo

- Conexión digital directa.
- Genera:
  - Silencio en estado seguro.
  - Sonido intermitente en advertencia.
  - Sonido continuo en peligro.

---

##  Bus I2C Compartido

El sistema utiliza un único bus I2C para:

- BME280
- Pantalla LCD

Ambos dispositivos operan con direcciones distintas, permitiendo coexistencia sin conflicto.

Se fijó la velocidad del bus en 100 kHz para mayor estabilidad.

---

##  Alimentación y Consideraciones Eléctricas

- Fuente de alimentación: 5V vía USB.
- Distribución común de GND.
- Se recomienda el uso de resistencias pull-up en el bus I2C si la longitud del cableado es considerable.
- El MQ135 requiere período de precalentamiento para lecturas estables.

---

##  Justificación del Diseño Físico

El diseño sobre protoboard permitió:

- Flexibilidad para pruebas.
- Modificación rápida de conexiones.
- Validación progresiva por módulos.

Como mejora futura, el sistema podría migrarse a una PCB dedicada para:

- Reducir tamaño.
- Mejorar robustez mecánica.
- Optimizar distribución eléctrica.