# 📊 Modelo de Fusión de Datos

## 1️⃣ Enfoque General

En lugar de evaluar cada sensor de forma independiente, el sistema implementa un modelo de **fusión de datos ponderada**, que combina múltiples variables ambientales en un único índice compuesto de calidad del aire.

Este enfoque permite:

- Reducir decisiones basadas en una sola variable.
- Considerar el impacto relativo de cada parámetro.
- Generar una clasificación más representativa del entorno.

---

## 2️⃣ Variables Consideradas

El modelo integra cuatro variables principales:

| Variable | Sensor | Impacto |
|----------|--------|---------|
| PM2.5 | PMS5003 | Alta influencia respiratoria |
| Gases (ppm estimado) | MQ135 | Calidad de ventilación / presencia de contaminantes |
| Temperatura | BME280 | Condición de confort térmico |
| Humedad | BME280 | Influencia en irritación y confort |

La presión atmosférica se registra, pero no se incluye directamente en el índice compuesto.

---

## 3️⃣ Asignación de Pesos

Cada variable genera un valor parcial de riesgo (entre 0 y 1), el cual se multiplica por un peso específico.

Distribución utilizada:

- PM2.5 → 40 %
- Gases → 35 %
- Temperatura → 15 %
- Humedad → 10 %

La mayor ponderación se asigna a material particulado y gases debido a su relación directa con riesgos respiratorios.

---

## 4️⃣ Evaluación Parcial de Riesgo

Cada variable se clasifica en tres niveles internos:

- Condición segura
- Condición intermedia (advertencia)
- Condición crítica

Estos niveles se transforman en valores numéricos normalizados:

- 0.0 → Seguro
- 0.5 → Advertencia
- 1.0 → Peligro

Ejemplo conceptual:

- PM2.5 bajo → 0.0
- PM2.5 medio → 0.5
- PM2.5 alto → 1.0

---

## 5️⃣ Cálculo del Índice Compuesto

El índice final se calcula como:

Índice =  
(PM × 0.40) +  
(Gas × 0.35) +  
(Temp × 0.15) +  
(Hum × 0.10)

El resultado es un valor continuo entre 0 y 1.

---

## 6️⃣ Clasificación Final

Con base en el valor obtenido:

- Índice < 0.25 → 🟢 Bueno  
- 0.25 – 0.60 → 🟡 Advertencia  
- > 0.60 → 🔴 Peligro  

Esta clasificación determina:

- Color del LED RGB
- Patrón del buzzer
- Estado mostrado en pantalla

---

## 7️⃣ Ventajas del Modelo Implementado

- Permite decisiones más robustas que un simple umbral individual.
- Considera múltiples condiciones simultáneamente.
- Es computacionalmente ligero, adecuado para Arduino Uno.
- Puede ajustarse modificando pesos o umbrales.

---

## 8️⃣ Limitaciones del Modelo

- Los pesos fueron definidos con criterio técnico, pero no mediante calibración estadística avanzada.
- El MQ135 proporciona estimaciones aproximadas y requiere calibración para mayor precisión.
- El modelo no considera aún correlaciones dinámicas entre variables.

Estas limitaciones pueden abordarse en futuras versiones del sistema.

---

## 9️⃣ Justificación de Ingeniería

La implementación de un modelo de fusión ponderada permite transformar un conjunto de mediciones independientes en un sistema de decisión integrado.

Esto eleva el proyecto de un simple lector de sensores a un sistema de evaluación ambiental estructurado, cumpliendo con los principios de diseño ingenieril del reto.