# Paso 7d — Caracterización del Proceso: Implementación del Software

## 1. Identificación del proceso

- **Nombre del proceso:** Implementación del software (correspondiente al proceso *6.4.5 Implementation* de ISO/IEC/IEEE 12207:2017 y *Product Integration (PI)* / *Technical Solution (TS) SG 3* de CMMI).
- **Relacionado con (de la tabla de selección de 07a):** Calidad (`RNF-01` a `RNF-09`) / Riesgos (`RSG-01`, `RSG-02`, `RSG-03`, `RSG-05`, `RSG-06`) / Ruta crítica (`[ACT-04]`, `[ACT-05]`, `[ACT-06]`).
- **Justificación de la selección:** Concentra el 50% de la duración de la ruta crítica (60 de los 120 días hábiles) y el mayor volumen de esfuerzo estimado (576,64 horas FPA). Errores de codificación en la validación de archivos, manejo de respuestas del OCR, cifrado o restauración de respaldos impactan simultáneamente la seguridad, los tiempos de respuesta y el cumplimiento de las fechas de entrega de cada incremento.

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.4.5.1 Purpose (Implementation):** *"The purpose of the Implementation process is to realize a specified system element."* | **Se aplica completa** | Orienta la construcción progresiva de los seis módulos funcionales (`MOD-01` a `MOD-06`) en tres incrementos iterativos (`[ACT-04]`, `[ACT-05]` y `[ACT-06]`), transformando el diseño en código ejecutable. |
| **6.4.5.3 a) Prepare for implementation:** *"Define an implementation strategy based on the system architecture and design, including constraints, standards, and tools."* | **Se aplica completa** | Se establecen estándares de codificación limpios, estructura de ramas en GitHub, políticas de *Pull Request* y configuración de entornos de desarrollo locales antes de iniciar la codificación del Incremento 1. |
| **6.4.5.3 b) Perform implementation:** *"Develop or fabricate the system elements according to the architecture, design, and implementation strategy. Record implementation results and anomalies encountered."* | **Se aplica completa** | Cada integrante desarrolla los componentes asignados (autenticación/roles, carga documental, conector OCR, buscador avanzado, auditoría y copias de seguridad), documentando incidencias técnicas en GitHub Issues. |
| **6.4.5.3 c) Manage results of implementation:** *"Record implementation data and provide traceability to requirements, design, and verification criteria."* | **Se aplica completa** | Cada *commit* y *Pull Request* se vincula directamente con el identificador del Issue correspondiente (`[RF-XX]` o `[RNF-XX]`), asegurando trazabilidad bidireccional entre código y requisitos. |

---

## 3. Caracterización según CMMI

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **TS SG 3 Implement the Product Design:** *"Product components, and associated support documentation, are implemented from their designs."* | **Se aplica completa** | Asegura que todos los módulos de Paperless (incluyendo validaciones de seguridad, manejo de errores OCR y generación de respaldos) se codifiquen fielmente según las especificaciones arquitectónicas del Paso 4 y Paso 7c. |
| **TS SP 3.1 Implement the Design:** *"Implement the designs of the product components."* | **Se aplica completa** | Se codifican las capas de presentación, lógica de negocio y acceso a datos SQL, incorporando pruebas unitarias de desarrollador antes de integrar cada funcionalidad. |
| **TS SP 3.2 Develop Product Support Documentation:** *"Develop and maintain the end-user documentation."* | **Se aplica completa** | Se elaboran los manuales de usuario y guías técnicas de operación en la actividad `[ACT-07]`, documentando los flujos de digitalización, búsqueda y restauración de copias de seguridad. |
| **PI SP 1.1 Determine Integration Sequence:** *"Determine the product component integration sequence."* | **Se aplica completa** | Se define una secuencia incremental en tres entregas (`H3` usuarios/carga → `H4` OCR/búsqueda → `H5` auditoría/backups) para minimizar dependencias bloqueantes y detectar fallos temprano. |
| **GG 2 / GP 2.4 Assign Responsibilities:** *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* | **Se aplica completa** | Cada módulo e incremento tiene responsables asignados explícitamente en GitHub Projects (`Assignees`) para garantizar el cumplimiento de los tiempos de la ruta crítica. |

---

## 4. Narrativa de implementación consolidada

Al iniciar la fase de construcción de **Paperless** a lo largo de las actividades críticas `[ACT-04]`, `[ACT-05]` y `[ACT-06]` (20 días hábiles cada una), el equipo ejecuta el proceso **6.4.5 (Implementation)** de ISO/IEC/IEEE 12207:2017 en conjunto con **Technical Solution (SG 3)** y **Product Integration (PI)** de CMMI.

Siguiendo la estrategia de implementación definida (**6.4.5.3 a**) y la secuencia de integración incremental (**PI SP 1.1**), el equipo distribuye responsabilidades por módulo en GitHub Projects (**GP 2.4**). Por ejemplo, durante el desarrollo del Incremento 2 (`[ACT-05]`) y el Incremento 3 (`[ACT-06]`), los desarrolladores implementan el servicio de integración OCR y el módulo de copias de seguridad (**6.4.5.3 b** / **TS SP 3.1**), incorporando reintentos automáticos y manejo controlado de excepciones cuando el motor OCR no responde (`RSG-03`), así como verificación de integridad de archivos respaldados (`RNF-09` / `RSG-05`). Cada cambio en el código se sube mediante *Pull Requests* enlazados a los sub-issues `[RF-10]` a `[RF-24]` (**6.4.5.3 c**), mientras en paralelo se redactan los manuales de operación para administradores y empleados (**TS SP 3.2**), manteniendo intacta la ruta crítica del cronograma.
