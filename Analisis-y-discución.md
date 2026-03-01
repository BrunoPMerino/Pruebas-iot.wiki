# 📈 Análisis y Discusión

## 1️⃣ Interpretación de Resultados

Los resultados experimentales muestran que el sistema responde de manera coherente ante variaciones reales en el entorno.

El modelo de fusión permitió evitar activaciones innecesarias ante fluctuaciones leves, ya que el índice compuesto requiere que varias condiciones contribuyan al aumento del riesgo antes de cambiar el estado general.

Esto confirma que el enfoque multivariable es más robusto que un sistema basado en umbrales individuales.

---

## 2️⃣ Comportamiento del Modelo de Fusión

Se observó que:

- El material particulado y los gases influyen de manera dominante en el índice final, como fue diseñado.
- Variaciones leves en temperatura o humedad no generan cambios drásticos en la clasificación.
- El sistema responde de forma progresiva (Bueno → Advertencia → Peligro).

La ponderación utilizada cumple el objetivo de priorizar variables de mayor impacto respiratorio.

---

## 3️⃣ Precisión y Limitaciones de Sensores

### PMS5003
Presenta buena estabilidad y coherencia en lecturas de PM2.5, aunque depende de flujo de aire constante.

### MQ135
Es un sensor económico que entrega estimaciones aproximadas.  
Requiere calibración más rigurosa para aplicaciones críticas.

### BME280
Ofrece lecturas confiables y estables para temperatura y humedad.

El desempeño general es adecuado para un prototipo académico, pero no sustituye equipos certificados de medición ambiental.

---

## 4️⃣ Robustez del Sistema

Desde el punto de vista de ingeniería:

- La arquitectura modular facilita mantenimiento.
- El uso de temporización no bloqueante mejora estabilidad.
- El procesamiento local elimina dependencia de red.
- El sistema cumple la restricción de alertas in situ.

No se detectaron fallas críticas durante pruebas controladas.

---

## 5️⃣ Impacto del Diseño Bajo Restricciones

Las restricciones económicas y funcionales influyeron en:

- Uso de sensores de bajo costo.
- Ausencia de almacenamiento o transmisión remota.
- Implementación de modelo de fusión ligero.

A pesar de estas limitaciones, el sistema logra integrar múltiples variables y generar decisiones coherentes.

---

## 6️⃣ Valor Ingenieril del Proyecto

El proyecto trasciende un simple sistema de lectura de sensores al:

- Implementar un modelo de decisión estructurado.
- Integrar múltiples protocolos de comunicación (UART, I2C, ADC).
- Diseñar un flujo de software no bloqueante.
- Mantener coherencia entre arquitectura, hardware y lógica.

Esto evidencia un enfoque de ingeniería integral dentro del alcance académico del curso.

---

## 7️⃣ Discusión Final

El prototipo demuestra que es posible construir un sistema de monitoreo ambiental funcional, de bajo costo y con procesamiento local, utilizando plataformas accesibles como Arduino Uno.

Si bien existen limitaciones inherentes a sensores económicos, el diseño modular y el modelo de fusión implementado constituyen una base sólida para futuras mejoras y escalabilidad del sistema.