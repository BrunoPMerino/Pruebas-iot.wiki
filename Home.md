---

# Conclusiones y Trabajo Futuro

## Conclusiones

El sistema IoT desarrollado logró integrar exitosamente múltiples sensores ambientales de bajo costo en una arquitectura embebida funcional y estable. Se validó la correcta adquisición de datos mediante protocolos UART, I2C y lectura analógica, así como la correcta activación de actuadores locales en función del estado ambiental detectado.

La implementación del modelo de fusión permitió evitar decisiones basadas en una única variable, aumentando la coherencia del sistema ante variaciones ambientales. La clasificación en estados (Normal, Advertencia y Peligro) demostró ser consistente durante las pruebas experimentales realizadas.

Desde el punto de vista ingenieril, el proyecto evidenció:

- Integración efectiva hardware–software.
- Gestión adecuada de buses compartidos (I2C).
- Validación funcional del flujo completo: sensado → procesamiento → actuación.
- Identificación y mitigación de riesgos técnicos (lecturas atípicas, estabilidad del bus, umbrales empíricos).

Aunque no se realizó calibración contra equipos certificados, el sistema cumple con el objetivo del reto: demostrar la viabilidad de un prototipo embebido de bajo costo para monitoreo local de calidad del aire.

El proyecto también permitió aplicar principios de diseño modular, facilitando mantenimiento, escalabilidad y comprensión estructurada del sistema.

---

## Retos Encontrados

Durante el desarrollo se identificaron desafíos técnicos relevantes:

- Variabilidad en lecturas del sensor MQ135.
- Manejo adecuado del bus I2C compartido.
- Necesidad de estabilización eléctrica y organización del cableado.
- Ajuste empírico de umbrales del modelo de clasificación.

Estos retos fueron abordados mediante pruebas iterativas y ajustes progresivos en hardware y software.

---

## Trabajo Futuro

Como posibles mejoras y extensiones del sistema se proponen:

- Implementar almacenamiento de datos en formato CSV o tarjeta SD para análisis posterior.
- Incorporar conectividad inalámbrica (WiFi o LoRa) para monitoreo remoto.
- Realizar calibración comparativa contra estaciones certificadas.
- Implementar filtrado estadístico avanzado (media móvil, suavizado exponencial).
- Migrar el diseño a PCB dedicada para mejorar robustez y reducir interferencias.
- Incorporar alimentación autónoma mediante batería y gestión energética optimizada.

Estas mejoras permitirían evolucionar el prototipo hacia una solución más robusta y cercana a una implementación real en campo.

---
