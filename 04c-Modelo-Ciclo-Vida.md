# Paso 4.4 — Modelo de Ciclo de Vida

## Modelo seleccionado

Para el desarrollo de la Plataforma de Archivo Digital Paperless se selecciona un **modelo de ciclo de vida iterativo e incremental con enfoque ágil**.

Este modelo permite desarrollar el sistema mediante incrementos funcionales, construidos progresivamente. Cada incremento contempla una secuencia de procesos de requisitos, diseño, implementación y pruebas, de manera que se obtiene una versión parcial y verificable del sistema antes de continuar con el siguiente incremento.

La selección de este modelo permite organizar el desarrollo de forma progresiva, evaluar los resultados de cada iteración y realizar ajustes cuando se identifiquen necesidades o problemas durante el proceso.

## Orden y relación entre los procesos seleccionados

De acuerdo con el mapa de procesos generado en el Paso 3 (`docs/mapa-procesos.md`), los procesos clave del ciclo de vida de Paperless siguen un flujo secuencial dentro de cada iteración:

1. **Requisitos:** se identifican, analizan y documentan las necesidades del sistema, definiendo las funcionalidades y características que debe cumplir el incremento correspondiente.

2. **Diseño:** a partir de los requisitos establecidos, se define la solución técnica, incluyendo los componentes, estructuras, interfaces y elementos necesarios para implementar las funcionalidades.

3. **Implementación:** se desarrolla el incremento del sistema de acuerdo con los requisitos y diseños definidos en los procesos anteriores.

4. **Testing (pruebas):** se verifica que las funcionalidades implementadas cumplan los requisitos establecidos y que el incremento funcione correctamente. Los resultados de las pruebas permiten identificar errores y determinar si es necesario realizar correcciones.

Una vez finalizadas las pruebas, los resultados obtenidos sirven como retroalimentación para las siguientes iteraciones. Si se identifican errores o cambios necesarios, estos pueden generar ajustes en los requisitos, el diseño o la implementación. Posteriormente, se inicia un nuevo ciclo para desarrollar otro incremento de la plataforma.

De esta manera, los procesos mantienen un orden dentro de cada iteración, pero el ciclo completo se repite progresivamente hasta alcanzar la versión final de Paperless.

## Justificación

El modelo iterativo e incremental con enfoque ágil se adapta al dominio y alcance del proyecto Paperless porque permite desarrollar una plataforma con diferentes funcionalidades relacionadas con la gestión documental, sin necesidad de implementar todo el sistema en una única etapa.

El proyecto contempla funcionalidades como la carga y digitalización de documentos, integración con servicios OCR, clasificación documental, búsqueda y consulta de información, gestión de usuarios y permisos, auditoría y generación de reportes. Debido a esta variedad de componentes, resulta conveniente construir y verificar las funcionalidades progresivamente.

Además, este modelo ofrece las siguientes ventajas para el proyecto:

- **Desarrollo progresivo:** permite implementar las funcionalidades por incrementos, priorizando los componentes principales de la plataforma.
- **Detección temprana de errores:** las pruebas realizadas en cada iteración permiten identificar y corregir problemas antes de avanzar con nuevos incrementos.
- **Flexibilidad ante cambios:** facilita realizar ajustes en los requisitos o diseños cuando se identifican nuevas necesidades o dificultades técnicas.
- **Validación continua:** permite revisar el funcionamiento de las funcionalidades desarrolladas y comprobar que respondan a las necesidades identificadas.
- **Control del desarrollo:** facilita realizar seguimiento al avance del proyecto y verificar los resultados obtenidos en cada iteración.

## Diagrama del modelo de ciclo de vida

![Ciclo de vida](imagenes/ciclo-vida.png)
