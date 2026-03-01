# 🌫️ Sistema IoT de Monitoreo de Calidad del Aire (Sabana Centro)

## Resumen general

Este proyecto desarrolla un prototipo embebido de bajo costo para monitorear en tiempo real la calidad del aire en la región Sabana Centro (Cundinamarca, Colombia). El sistema mide material particulado, presencia de gases y variables meteorológicas, y combina estas señales mediante una lógica de fusión para clasificar el estado del aire y activar alertas **in situ** (visuales y sonoras), sin uso de redes de comunicación.

El prototipo fue implementado con **Arduino Uno** y sensores de bajo costo, buscando un balance entre funcionalidad, disponibilidad de componentes y restricciones de tiempo y presupuesto.

---

## Motivación y justificación

La calidad del aire representa un riesgo directo para la salud pública, especialmente por la exposición a material particulado fino y gases irritantes. Además, el monitoreo local y continuo es útil para identificar cambios en microentornos donde no siempre se reflejan los datos de estaciones oficiales.

Bajo este contexto, un sistema IoT embebido de bajo costo permite:
- Medir variables ambientales relevantes de forma continua.
- Integrar múltiples señales para evitar depender de una sola lectura.
- Generar alertas tempranas locales que ayuden a tomar decisiones rápidas (por ejemplo, ventilación, evitar exposición o tomar medidas preventivas).

---

## Objetivo del sistema

Diseñar e implementar un sistema embebido capaz de:
- Medir material particulado (PM2.5/PM10) con PMS5003.
- Estimar presencia de gases con MQ135.
- Medir temperatura, humedad y presión con BME280.
- Fusionar las señales ambientales y clasificar la calidad del aire.
- Alertar localmente mediante pantalla LCD, LED RGB y buzzer.

---

## Alcance del prototipo

✅ El sistema:
- Opera de manera local y continua.
- Muestra variables y estado del aire en una pantalla LCD.
- Indica el nivel de riesgo con LED RGB y buzzer.
- Implementa un modelo de fusión para clasificar el estado del aire.

🚫 El sistema **no** incluye (por restricción del reto y alcance):
- Comunicación inalámbrica para alertas.
- Alimentación por batería y gestión energética avanzada.

---

## Componentes principales

- **Arduino Uno**
- **PMS5003** (material particulado)
- **MQ135** (gases)
- **BME280** (temperatura, humedad, presión)
- **Pantalla LCD I2C**
- **LED RGB**
- **Buzzer activo**

---

## Estructura de la documentación (Wiki)

Esta Wiki está organizada por etapas para documentar el diseño, implementación y validación del prototipo:

1. **Restricciones de diseño**
2. **Arquitectura del sistema (diagrama de bloques)**
3. **Diseño de hardware (conexiones y esquemático)**
4. **Diseño de software (módulos y UML)**
5. **Modelo de fusión y clasificación del aire**
6. **Configuración experimental**
7. **Resultados y análisis**
8. **Autoevaluación del protocolo de pruebas**
9. **Conclusiones, retos y trabajo futuro**
10. **Uso de Inteligencia Artificial (si aplica)**
11. **Anexos (código, capturas, material adicional)**

---

## Evidencia

- 🎥 Video demostrativo: **(pendiente de agregar enlace)**
- 📷 Fotos del prototipo: **(pendiente de agregar)**
- 📌 Repositorio (código fuente): ubicado en este mismo proyecto