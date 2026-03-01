# 🧪 Configuración Experimental y Resultados

## 1️⃣ Objetivo de las Pruebas

Las pruebas experimentales tuvieron como propósito:

- Verificar el correcto funcionamiento individual de cada sensor.
- Validar la integración del modelo de fusión.
- Confirmar la activación adecuada de alertas visuales y sonoras.
- Evaluar la estabilidad del sistema en operación continua.

---

## 2️⃣ Entorno de Prueba

Las pruebas se realizaron en un ambiente interior controlado, con las siguientes condiciones:

- Alimentación estable de 5V vía USB.
- Montaje sobre protoboard.
- Sistema en funcionamiento continuo durante varios ciclos de lectura.

No se utilizó red externa ni almacenamiento en la nube, de acuerdo con las restricciones del reto.

---

## 3️⃣ Pruebas por Variable

### 🔹 Prueba de Material Particulado (PMS5003)

Se expuso el sensor a un aumento controlado de partículas en el aire.

Observaciones:
- Incremento progresivo en la lectura de PM2.5.
- Activación de estado de advertencia al superar umbral intermedio.
- Activación de estado peligroso ante concentración elevada.
- Cambio correcto del LED y patrón del buzzer.

---

### 🔹 Prueba de Gases (MQ135)

Se simuló presencia de gases mediante exposición breve a vapores de alcohol.

Observaciones:
- Aumento inmediato en el valor estimado en ppm.
- Influencia directa en el índice compuesto.
- Activación de advertencia aun cuando otras variables permanecían estables.

---

### 🔹 Prueba de Variables Ambientales (BME280)

Se verificó:

- Estabilidad de temperatura y humedad en condiciones normales.
- Respuesta ante cambios manuales en el entorno (proximidad corporal o variación de ventilación).

El sensor mostró lecturas consistentes y sin valores erráticos significativos.

---

## 4️⃣ Validación del Modelo de Fusión

Se realizaron escenarios combinados:

- Incremento simultáneo de PM2.5 y gases.
- Variaciones leves en temperatura.
- Condiciones normales sin perturbaciones.

Resultados observados:

- El sistema no reaccionó ante pequeñas fluctuaciones aisladas.
- El estado cambió únicamente cuando el índice compuesto superó los umbrales definidos.
- La ponderación asignada a PM2.5 y gases influyó correctamente en la clasificación final.

Esto confirma que el modelo no depende de una sola variable, sino del comportamiento conjunto.

---

## 5️⃣ Evaluación de Actuadores

Se verificó que:

- El LED RGB cambia de color de forma inmediata según el estado.
- El buzzer genera patrón intermitente en advertencia.
- El buzzer genera tono continuo en peligro.
- La pantalla alterna correctamente entre vistas sin parpadeo excesivo.

---

## 6️⃣ Estabilidad del Sistema

Durante pruebas prolongadas:

- No se detectaron bloqueos del sistema.
- El uso de temporización con `millis()` permitió ejecución continua.
- El bus I2C operó de forma estable a 100 kHz.
- No se observaron reinicios espontáneos.

---

## 7️⃣ Conclusiones Experimentales

El sistema:

✔ Responde a variaciones ambientales reales  
✔ Integra múltiples variables correctamente  
✔ Genera alertas coherentes con el nivel de riesgo  
✔ Mantiene estabilidad operativa  

Las pruebas demuestran que el prototipo cumple con el objetivo planteado dentro del alcance del reto académico.