# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

A partir de los procesos caracterizados en el mapa de procesos del proyecto (`[[03a-Mapa-Procesos-Caracterizacion]]`), se analiza su relación directa con el cumplimiento de los requisitos no funcionales (calidad), la mitigación de los riesgos críticos y la ejecución de las actividades de la ruta crítica de **Paperless**.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| **Análisis y gestión de requisitos** | **Sí** (`RNF-01` a `RNF-09`) | Define, formaliza y establece las métricas y umbrales verificables de rendimiento (< 2 s), disponibilidad (99,9%), MTBF (≥ 1.000 h), usabilidad (SUS ≥ 80), accesibilidad (WCAG 2.1 AA), seguridad e integridad de respaldos (≥ 99%). |
| **Diseño y arquitectura del sistema** | **Sí** (`RNF-01`, `RNF-02`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`) | Establece la estructura técnica, indexación SQL, cifrado, autenticación multifactor (MFA), tolerancia a fallos y mecanismos de respaldo necesarios para alcanzar los umbrales de seguridad, escalabilidad, rendimiento y disponibilidad. |
| **Implementación del software** | **Sí** (`RNF-01` a `RNF-09`) | Materializa en código los controles de acceso, consultas optimizadas, estándares de accesibilidad en interfaz, registros inmutables de auditoría y rutinas automáticas de respaldo y restauración. |
| **Testing (Verificación y validación)** | **Sí** (`RNF-01` a `RNF-09`) | Ejecuta pruebas de carga, rendimiento, seguridad, usabilidad (encuesta SUS) y pruebas de restauración de copias de seguridad para comprobar objetivamente el cumplimiento de cada umbral antes de liberar cada incremento. |
| **Gestión de la calidad** | **Sí** (`RNF-01` a `RNF-09`) | Supervisa los criterios de aceptación no funcionales, audita el cumplimiento de métricas en cada iteración y define acciones correctivas ante desviaciones. |
| **Gestión de infraestructura y herramientas** | **Sí** (`RNF-06`, `RNF-07`, `RNF-09`) | Provee los entornos de pruebas y despliegue, la configuración del servidor y almacenamiento necesarios para garantizar la disponibilidad del 99,9% y el almacenamiento seguro de los respaldos. |

---

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| **Gestión de riesgos** | **Sí** (`RSG-01` a `RSG-06`) | Identifica, evalúa (probabilidad/impacto), asigna responsables y monitorea la ejecución de los planes preventivos y de contingencia en GitHub Issues. |
| **Diseño y arquitectura del sistema** | **Sí** (`RSG-01`, `RSG-02`, `RSG-03`, `RSG-05`) | Mitiga desde el diseño la pérdida de datos (`RSG-01`), accesos no autorizados (`RSG-02`), incompatibilidades con el motor OCR (`RSG-03`) y fallos de respaldo (`RSG-05`) mediante desacoplamiento de interfaces, cifrado y validación de integridad. |
| **Implementación del software** | **Sí** (`RSG-01`, `RSG-02`, `RSG-03`, `RSG-05`, `RSG-06`) | Aplica validaciones de entrada, manejo de excepciones con el servicio OCR, control de permisos por rol y verificación de hash/integridad en copias de seguridad para evitar defectos críticos. |
| **Testing (Verificación y validación)** | **Sí** (`RSG-02`, `RSG-03`, `RSG-05`, `RSG-06`) | Detecta tempranamente vulnerabilidades de permisos, fallos de comunicación con OCR, errores en restauración de respaldos y defectos de integración antes de la entrega final. |
| **Gestión y dirección del proyecto** | **Sí** (`RSG-04`) | Controla la asignación de tareas, el avance de las iteraciones y el cumplimiento del cronograma de 6 meses para evitar retrasos en el desarrollo. |
| **Gestión de configuración** | **Sí** (`RSG-01`, `RSG-06`) | Mantiene el control de versiones del código y líneas base en GitHub, permitiendo revertir cambios defectuosos y preservar la integridad de los entregables. |

---

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| **Gestión y dirección del proyecto** | **Sí** (`[ACT-01]`) | Ejecuta la planificación inicial, definición de alcance, EDT y línea base de cronograma (10 días hábiles, holgura 0), cuya demora retrasa el inicio de todo el proyecto. |
| **Análisis y gestión de requisitos** | **Sí** (`[ACT-02]`) | Formaliza y aprueba la línea base de requisitos (10 días hábiles, holgura 0), constituyendo el insumo obligatorio para iniciar el diseño arquitectónico. |
| **Diseño y arquitectura del sistema** | **Sí** (`[ACT-03]`) | Define la arquitectura, base de datos SQL, seguridad e integraciones (20 días hábiles, holgura 0); cualquier retraso desplaza directamente los tres incrementos de construcción. |
| **Implementación del software** | **Sí** (`[ACT-04]`, `[ACT-05]`, `[ACT-06]`) | Ejecuta la construcción secuencial de los tres incrementos funcionales de Paperless (60 días hábiles acumulados, holgura 0), concentrando el mayor esfuerzo técnico de la ruta crítica. |
| **Testing (Verificación y validación)** | **Sí** (`[ACT-08]`) | Realiza las pruebas integrales, validación no funcional y cierre final del sistema (20 días hábiles, holgura 0); es la actividad terminal que determina la fecha de entrega. |

---

### 1.4 Análisis de Pareto: ¿qué procesos concentran la mayor parte de los vínculos?

Para aplicar el principio de Pareto de forma verificable, se contó cuántos vínculos tiene cada proceso con los requisitos no funcionales (tabla 1.1), los riesgos (tabla 1.2) y las actividades de la ruta crítica (tabla 1.3). Cada celda "Sí" de esas tablas cuenta como un vínculo por cada RNF, RSG o ACT que se menciona; en total hay **74 vínculos**. Los procesos se ordenan de mayor a menor número de vínculos:

| Proceso | RNF | RSG | ACT | Vínculos | % del total | % acumulado |
|---|---:|---:|---:|---:|---:|---:|
| Implementación del software | 9 | 5 | 3 | **17** | 23.0 % | 23.0 % |
| Integración y pruebas (Testing) | 9 | 4 | 1 | **14** | 18.9 % | 41.9 % |
| Diseño y arquitectura del sistema | 6 | 4 | 1 | **11** | 14.9 % | 56.8 % |
| Análisis y gestión de requisitos | 9 | 0 | 1 | **10** | 13.5 % | 70.3 % |
| Gestión de la calidad | 9 | 0 | 0 | **9** | 12.2 % | 82.4 % |
| Gestión de riesgos | 0 | 6 | 0 | **6** | 8.1 % | 90.5 % |
| Gestión de infraestructura y herramientas | 3 | 0 | 0 | **3** | 4.1 % | 94.6 % |
| Gestión y dirección del proyecto | 0 | 1 | 1 | **2** | 2.7 % | 97.3 % |
| Gestión de configuración | 0 | 2 | 0 | **2** | 2.7 % | 100.0 % |

**Lectura del resultado.** Los tres primeros procesos (Implementación, Testing y Diseño) concentran el **56,8 %** de los vínculos, y se necesitan cinco procesos para superar el 80 % que sugiere la regla de Pareto. El conteo es sin ponderar (todos los vínculos pesan igual), por lo que sirve como criterio de priorización y no como medida exacta de riesgo.

**Decisión del equipo.** Se mantienen tres procesos, que es el mínimo exigido, y se seleccionan los tres con más vínculos. Los dos procesos siguientes que completarían el 80 % no se caracterizan aquí por razones distintas:

- *Análisis y gestión de requisitos* ya cuenta con un ejercicio de *tailoring* resuelto como referencia del curso (`02a-Tailoring-Normativo-Requisitos`).
- *Gestión de la calidad* se desarrolla en la Entrega 2 (plan de calidad, KPI de proceso y ciclo PDCA).

---

## 2. Selección consolidada (mínimo 3, principio de Pareto)

Aplicando el principio de Pareto (ver análisis cuantitativo en 1.4), se seleccionan **tres (3) procesos clave críticos** que concentran el mayor impacto transversal sobre el cumplimiento de los atributos de calidad (rendimiento, disponibilidad, seguridad e integridad), la mitigación de los riesgos de severidad alta y la estabilidad de la ruta crítica de 120 días hábiles:

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| **1. Diseño y arquitectura del sistema** (`[[07c-Proceso-Diseño-Arquitectura]]`) | **Calidad** (`RNF-01`, `RNF-02`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`), **Riesgos** (`RSG-01`, `RSG-02`, `RSG-03`, `RSG-05`) y **Ruta Crítica** (`[ACT-03]`) | Es el habilitador técnico central de Paperless. Una decisión arquitectónica deficiente en el esquema SQL, el control de permisos, la integración con el motor OCR o la estrategia de copias de seguridad genera defectos estructurales que comprometen la disponibilidad (99,9%), el rendimiento (< 2 s) y la integridad documental, además de provocar retrabajo severo en los tres incrementos posteriores de la ruta crítica. |
| **2. Implementación del software** (`[[07d-Proceso-Implementacion]]`) | **Calidad** (`RNF-01` a `RNF-09`), **Riesgos** (`RSG-01`, `RSG-02`, `RSG-03`, `RSG-05`, `RSG-06`) y **Ruta Crítica** (`[ACT-04]`, `[ACT-05]`, `[ACT-06]`) | Concentra el 50% de la duración de la ruta crítica (60 de los 120 días hábiles) y el mayor volumen de esfuerzo estimado (576,64 horas FPA). Errores de codificación en la validación de archivos, manejo de respuestas del OCR, cifrado o restauración de respaldos impactan simultáneamente la seguridad, los tiempos de respuesta y el cumplimiento de las fechas de entrega de cada incremento. |
| **3. Testing (Verificación y validación)** (`[[07e-Proceso-Testing]]`) | **Calidad** (`RNF-01` a `RNF-09`), **Riesgos** (`RSG-02`, `RSG-03`, `RSG-05`, `RSG-06`) y **Ruta Crítica** (`[ACT-08]`) | Constituye la última barrera de control antes de la liberación de cada incremento y del cierre final del proyecto (`[ACT-08]`, holgura 0). Sin un proceso riguroso y normado de verificación y validación, podrían pasar inadvertidas vulnerabilidades de acceso no autorizado, fallos en la restauración de copias de seguridad (< 99%) o incumplimientos en los tiempos de búsqueda (< 2 s) y usabilidad (SUS ≥ 80). |
