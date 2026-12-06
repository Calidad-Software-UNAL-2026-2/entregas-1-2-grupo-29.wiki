# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

## Desarrollo del tailoring

El equipo del proyecto **Plataforma de Archivo Digital Paperless** aborda la estimación de esfuerzos, la estructuración del cronograma y la definición del presupuesto mediante un ejercicio de *tailoring* (adaptación normativa) basado en los procesos de la norma **ISO/IEC/IEEE 12207:2017** y las prácticas del modelo **CMMI**, tomando como insumo la línea base de requisitos aprobada (Paso 2), el mapa de procesos (Paso 3), la Estructura de Desglose del Trabajo — EDT (Paso 4) y el registro de riesgos (Paso 5).

### 1. Adaptación de ISO/IEC/IEEE 12207:2017 (Proceso 6.3.1 — Planificación del Proyecto)

Dado el contexto académico del proyecto (alcance delimitado, equipo de cinco integrantes y un horizonte de ejecución estimado de seis meses), se retoma la actividad **b) Planificar la gestión del proyecto y la gestión técnica** del proceso 6.3.1, la cual había sido diferida en el Paso 4:

| Actividad / Tarea | Decisión | Justificación |
|---|---|---|
| **Definir y mantener el cronograma del proyecto** | **Se aplica completa** | Permite organizar los entregables de la EDT en incrementos manejables dentro del plazo de seis meses, estableciendo dependencias, hitos, estimaciones PERT y ruta crítica en la vista *Roadmap* de GitHub Projects. |
| **Estimar el esfuerzo y los recursos necesarios** | **Se aplica completa** | Se emplean dos técnicas complementarias (FPA y Planning Poker) para dimensionar funcionalmente el sistema y consensuar el esfuerzo técnico requerido por el equipo. |
| **Definir el presupuesto y la asignación de costos** | **Se aplica completa** | Permite traducir el esfuerzo estimado y los recursos tecnológicos en un presupuesto estructurado, incluyendo reservas de contingencia y de gestión, así como su distribución temporal (Curva S). |
| **Planificar la adquisición y contratación externa** | **No se aplica** | Al tratarse de un desarrollo académico ejecutado íntegramente por el equipo de trabajo con herramientas disponibles o de uso gratuito, no existen procesos reales de licitación ni compra a terceros. |

### 2. Adaptación de CMMI (Área de Proceso: Planificación del Proyecto — PP)

Se adopta el objetivo específico **SG 1 (Establecer estimaciones)** y el objetivo genérico **GG 2 (Institucionalizar un proceso administrado)**, adaptando sus prácticas al entorno colaborativo de GitHub:

| Práctica CMMI | Qué exige | Cómo se cumple en Paperless |
|---|---|---|
| **SP 1.1 Estimar el alcance del proyecto** | Descomponer el trabajo para fundamentar las estimaciones. | Se utiliza la EDT/WBS definida en el Paso 4 y los 6 módulos funcionales registrados en GitHub Issues como base para el conteo de funciones. |
| **SP 1.2 Establecer estimaciones de los atributos de los productos de trabajo y tareas** | Cuantificar el tamaño y la complejidad del software. | Se aplica **Análisis de Puntos de Función (FPA)** para medir el tamaño funcional y **Planning Poker** para estimar la complejidad relativa en consenso con los 5 integrantes. |
| **SP 1.4 Determinar las estimaciones de esfuerzo y costo** | Calcular el esfuerzo y presupuesto a partir del tamaño estimado. | Se convierte el tamaño funcional ajustado a horas de desarrollo mediante un factor de productividad definido por el equipo, sirviendo de insumo para el presupuesto y el cronograma. |
| **GP 2.2 / GP 2.6 Planificar el proceso y administrar la configuración** | Ejecutar la estimación de forma ordenada y versionada. | Los cálculos detallados se consolidan en una hoja de cálculo versionada y adjunta en la wiki, vinculada con los *Milestones* e *Issues* del repositorio. |

---

## Estimación de esfuerzos (FPA + Planning Poker)

Para garantizar objetividad y reducir el sesgo en la planificación, el equipo aplicó dos técnicas independientes sobre las funcionalidades de **Paperless** (gestión de usuarios y permisos, digitalización y OCR, clasificación y metadatos, búsqueda avanzada, auditoría/reportes y copias de seguridad/recuperación), consolidando los cálculos en la hoja de cálculo adjunta

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| **FPA (Análisis de Puntos de Función)** | **72,08 PF ajustados** (**576,64 horas** de esfuerzo) | Calculado a partir del conteo de entradas externas, salidas, consultas, archivos lógicos internos e interfaces externas de los 6 módulos de Paperless, aplicando una productividad de **8 horas/PF**. 
| **Planning Poker** | **61 puntos de historia** | Estimación colaborativa y consensuada entre los cinco integrantes del equipo sobre la complejidad técnica e incertidumbre de las historias de usuario de cada módulo.

[Estimacion_Paperless_FPA_PlanningPoker.xlsx](https://github.com/user-attachments/files/35897502/Estimacion_Paperless_FPA_PlanningPoker.xlsx)

