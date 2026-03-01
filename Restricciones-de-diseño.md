# 🔒 Restricciones de Diseño

El desarrollo del sistema estuvo condicionado por múltiples restricciones técnicas, económicas y operativas. Estas influyeron directamente en la selección de componentes, arquitectura y alcance del prototipo.

---

## 🔌 1️⃣ Restricción Energética

El sistema requiere alimentación externa de 5V mediante conexión USB o adaptador DC.  

No se implementó un sistema autónomo con baterías debido al alcance del proyecto y al tiempo disponible. Esto implica que el prototipo está diseñado para operación en interiores o en puntos con acceso a energía eléctrica.

---

## ⏳ 2️⃣ Restricción Temporal

El proyecto debía desarrollarse dentro del calendario académico establecido.  

Algunos sensores especializados tienen tiempos de envío prolongados desde proveedores internacionales. Esto condicionó la selección de componentes disponibles localmente o con tiempos de entrega garantizados.

La planificación del diseño se ajustó a esta limitación.

---

## 💰 3️⃣ Restricción Económica

Aunque el reto define “bajo costo” como un sistema inferior a 100 USD, el equipo estableció una meta más exigente: mantener el costo total del prototipo por debajo de 50 USD.

Esta restricción influyó en:

- Uso de Arduino Uno en lugar de plataformas más costosas.
- Selección de sensores comerciales accesibles.
- No inclusión de módulos de comunicación inalámbrica.
- Uso de protoboard en lugar de PCB personalizada.

---

## 📐 4️⃣ Restricción de Espacio

El montaje físico se realizó utilizando un Arduino Uno y una protoboard compacta.  

El tamaño mínimo del sistema corresponde al conjunto microcontrolador + protoboard + sensores, lo que limita la miniaturización del prototipo en esta etapa.

Una versión futura podría integrar los componentes en una placa personalizada.

---

## 📡 5️⃣ Restricción Funcional del Reto

Según los lineamientos del proyecto:

- No se permite el uso de Raspberry Pi.
- No se permite el uso de redes de comunicación para alertas.
- Las notificaciones deben generarse exclusivamente de forma local (visual y sonora).

Por esta razón, el sistema implementa alertas mediante LED RGB, buzzer y pantalla LCD.

---

## 🎯 Impacto de las Restricciones en el Diseño

Estas limitaciones guiaron decisiones clave del proyecto:

- Arquitectura modular simple y eficiente.
- Procesamiento completamente local.
- Modelo de fusión ligero, adecuado para Arduino Uno.
- Interfaz directa e intuitiva para el usuario.

Las restricciones no fueron obstáculos, sino parámetros que definieron el alcance y la estrategia de diseño del sistema.