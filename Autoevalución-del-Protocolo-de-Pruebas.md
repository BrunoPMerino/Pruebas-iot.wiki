# Autoevaluación del Protocolo de Pruebas

## Evaluación General del Protocolo

El protocolo de pruebas fue diseñado con el objetivo de validar el correcto funcionamiento del sistema IoT en tres niveles: adquisición de datos, procesamiento y respuesta mediante actuadores. Se realizaron pruebas en condiciones normales, condiciones alteradas (incremento de partículas y gases) y escenarios de transición entre estados.

En términos generales, el protocolo permitió verificar la estabilidad del sistema, la coherencia del modelo de fusión y la correcta activación de los actuadores según el estado ambiental detectado.

---

## Aspectos Positivos del Protocolo

- Se evaluaron múltiples escenarios ambientales (ambiente limpio, presencia de material particulado, presencia de gases).
- Se verificó la comunicación de cada sensor de forma individual antes de integrar el sistema completo.
- Se realizaron pruebas de integración hardware–software.
- Se comprobó la respuesta del sistema ante cambios progresivos en las variables.
- Se validó la consistencia del modelo de clasificación (Normal, Advertencia, Peligro).

Estas pruebas permitieron detectar fallos tempranos en lectura de sensores y problemas de estabilidad en la comunicación I2C.

---

## Limitaciones Identificadas

A pesar de que el protocolo permitió validar el funcionamiento general del sistema, se identificaron las siguientes limitaciones:

- No se realizó calibración formal contra instrumentos de referencia certificados.
- El número de repeticiones por escenario fue limitado.
- No se controlaron completamente variables externas como flujo de aire o temperatura ambiente.
- El sensor MQ135 presenta variabilidad inherente y requiere tiempo de estabilización prolongado.
- No se realizó registro automatizado de datos para análisis estadístico posterior.

Estas limitaciones pueden afectar la precisión absoluta de las mediciones, aunque no comprometen la lógica funcional del sistema.

---

## Riesgos Técnicos Detectados

Durante el desarrollo y pruebas se identificaron posibles riesgos técnicos:

- Lecturas atípicas ocasionales en sensores ambientales.
- Posibles interferencias en comunicación I2C debido a longitud de cables.
- Dependencia de umbrales empíricos en el modelo de fusión.
- Sensibilidad del sistema a variaciones rápidas en el entorno.

La identificación temprana de estos riesgos permitió implementar mejoras en validación de datos y estabilidad del código.

---

## Mejoras Propuestas al Protocolo

Para futuras iteraciones del proyecto, se proponen las siguientes mejoras:

- Implementar registro continuo de datos en formato CSV para análisis posterior.
- Realizar calibración comparativa con estaciones o sensores certificados.
- Aumentar el número de repeticiones por escenario.
- Incorporar filtrado estadístico adicional (media móvil o suavizado).
- Documentar cuantitativamente tiempo de respuesta ante cambios ambientales.

Estas mejoras permitirían aumentar la robustez experimental y la confiabilidad de los resultados.

---

## Conclusión de la Autoevaluación

El protocolo de pruebas fue suficiente para validar el funcionamiento funcional del sistema IoT y demostrar la correcta integración de sensores, procesamiento y actuadores. No obstante, desde una perspectiva ingenieril rigurosa, se reconoce la necesidad de fortalecer la validación cuantitativa y la calibración externa para elevar el nivel experimental del proyecto.

La autoevaluación realizada demuestra un análisis crítico del proceso y evidencia oportunidades claras de mejora para futuras versiones del sistema.