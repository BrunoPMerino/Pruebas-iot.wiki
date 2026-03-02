# Diseño de Software

## Enfoque General

El software del sistema fue diseñado bajo una estructura modular, donde cada función cumple una responsabilidad específica: adquisición de datos, procesamiento, clasificación y control de actuadores.

El programa fue desarrollado en el entorno Arduino (C/C++) y organizado para mantener claridad y separación lógica entre tareas.

---

## Estructura del Programa

El código se organiza en:

- Declaración de pines y configuración de hardware.
- Inicialización de sensores en `setup()`.
- Bucle principal `loop()` con ejecución continua.
- Funciones auxiliares para:
  - Lectura de sensores.
  - Cálculo del estado del aire.
  - Control de LED.
  - Control de buzzer.
  - Actualización de pantalla.

Esta organización facilita la lectura, mantenimiento y ampliación futura del sistema.

![Diagrama UML de actividad](https://raw.githubusercontent.com/BrunoPMerino/Pruebas-iot/main/Diagrama-UML-de-actividad.png)

---

## Inicialización del Sistema (setup)

En la fase de inicialización se realizan las siguientes acciones:

- Configuración del puerto serial.
- Inicialización del bus I2C.
- Inicio del sensor BME280.
- Configuración de pines digitales y PWM.
- Inicialización de la pantalla LCD.
- Preparación del módulo de comunicación con PMS5003.

En caso de error crítico (por ejemplo, sensor no detectado), el sistema detiene su ejecución para evitar funcionamiento incorrecto.

---

## Lógica No Bloqueante

El sistema utiliza temporización basada en `millis()` en lugar de múltiples `delay()`, lo que permite:

- Leer sensores en intervalos definidos.
- Alternar pantallas cada cierto tiempo.
- Controlar el patrón intermitente del buzzer.
- Mantener el sistema reactivo en todo momento.

Este enfoque evita bloqueos y mejora la estabilidad general.

---

## Gestión de Sensores

### PMS5003
- Lectura continua de datos.
- Validación de tramas recibidas.
- Actualización de valores de PM2.5.

### MQ135
- Lectura analógica periódica.
- Conversión a estimación de ppm.

### BME280
- Lectura digital vía I2C.
- Validación de valores antes de actualización.

Cada sensor es leído de forma independiente y sus valores son almacenados en variables globales para su posterior procesamiento.

---

## Cálculo del Estado del Aire

El sistema integra las variables ambientales mediante una función que:

1. Evalúa cada variable.
2. Asigna un nivel parcial de riesgo.
3. Combina los resultados.
4. Determina el estado final del aire.

El resultado puede ser:
- OK
- Advertencia
- Peligro

Este estado es utilizado por los módulos de actuación.

---

## Control de Actuadores

### LED RGB
Controlado mediante señales PWM para representar visualmente el nivel de riesgo.

### Buzzer
Control digital que genera:
- Silencio en estado seguro.
- Sonido intermitente en advertencia.
- Sonido continuo en peligro.

### Pantalla LCD
Alterna entre dos vistas:
- Variables meteorológicas.
- Material particulado y gases.

La pantalla se limpia únicamente al cambiar de vista para evitar parpadeo.

---

## Manejo de Errores y Estabilidad

El sistema incluye:

- Validación básica de valores fuera de rango.
- Protección ante lecturas inválidas.
- Control de frecuencia del bus I2C.
- Estructura de ejecución estable y continua.

Estas medidas permiten mantener un funcionamiento consistente durante las pruebas.

---

## Justificación del Diseño de Software

El diseño fue planteado para:

- Mantener claridad estructural.
- Facilitar depuración.
- Permitir ampliaciones futuras.
- Adaptarse a las limitaciones del Arduino Uno.

El enfoque modular y no bloqueante garantiza que el sistema pueda operar de manera continua sin interrupciones significativas.