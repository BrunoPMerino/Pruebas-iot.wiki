# Arquitectura del Sistema

## Enfoque General

La arquitectura del sistema fue diseñada bajo un modelo modular por capas, permitiendo separar claramente las funciones de medición, procesamiento y actuación. 

Este enfoque facilita:
- Organización del diseño
- Mantenimiento del sistema
- Validación independiente de cada módulo
- Escalabilidad futura

El sistema se divide en tres capas principales: **Sensado, Procesamiento y Actuación**.

---

## Diagrama General de Bloques

![Diagrama de Bloques Hardware](https://raw.githubusercontent.com/BrunoPMerino/Pruebas-iot/main/Diagrama-de-bloques.png)
[Descargar versión editable](https://github.com/BrunoPMerino/Pruebas-iot/blob/main/diagrama-bloques.drawio)

Estructura lógica:

Sensores → Arduino Uno → Evaluación del estado → Actuadores

---

## 1 Capa de Sensado

Esta capa se encarga de capturar las variables ambientales relevantes:

### PMS5003
- Mide material particulado (PM1.0, PM2.5, PM10).
- Comunicación UART mediante SoftwareSerial.
- Se validan las tramas recibidas para asegurar integridad de datos.

### MQ135
- Sensor analógico para estimación de gases.
- Conversión ADC → voltaje → resistencia → ppm aproximado.
- Requiere calibración inicial para mayor precisión.

### BME280
- Sensor digital I2C.
- Mide temperatura, humedad y presión.
- Se configura con filtros internos para reducir ruido en la medición.

Cada sensor opera de manera independiente y entrega datos que posteriormente son integrados.

---

## 2 Capa de Procesamiento

El Arduino Uno centraliza el análisis del sistema.

Funciones principales:

- Lectura periódica de sensores.
- Validación básica de valores (evitar datos inválidos).
- Cálculo de un índice compuesto de calidad del aire.
- Clasificación del estado ambiental según umbrales definidos.

El sistema utiliza temporización basada en `millis()` para evitar bloqueos y permitir que todas las tareas se ejecuten de manera concurrente (lectura, visualización y alertas).

La lógica de procesamiento combina las variables asignando mayor peso a:
- Material particulado
- Nivel estimado de gases

Debido a su impacto directo en la salud respiratoria.

---

## 3 Capa de Actuación

Esta capa traduce el resultado del procesamiento en señales comprensibles para el usuario.

### Pantalla LCD
- Alterna entre variables ambientales.
- Muestra el estado actual del aire.

### LED RGB
- Verde → Condición adecuada
- Amarillo → Advertencia
- Rojo → Riesgo alto

### Buzzer
- Silencio en estado seguro.
- Sonido intermitente en advertencia.
- Sonido continuo en condición peligrosa.

La combinación de señales visuales y sonoras permite una identificación inmediata del nivel de riesgo.

---

## Justificación de la Arquitectura

El diseño modular por capas fue seleccionado para:

- Separar claramente responsabilidades.
- Facilitar pruebas individuales por componente.
- Permitir mejoras futuras (por ejemplo, agregar comunicación inalámbrica sin modificar la lógica central).
- Mantener claridad estructural en el código y el hardware.

Este enfoque cumple con principios básicos de diseño ingenieril y organización de sistemas embebidos.