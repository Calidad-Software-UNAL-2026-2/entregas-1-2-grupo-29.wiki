# Paso 7e — Caracterización del Proceso: Testing (Verificación y Validación)

## 1. Identificación del proceso

- **Nombre del proceso:** Testing — Verificación y validación (correspondiente a los procesos *6.4.9 Verification* y *6.4.11 Validation* de ISO/IEC/IEEE 12207:2017, y *Verification (VER)* / *Validation (VAL)* de CMMI).
- **Relacionado con (de la tabla de selección de 07a):** Calidad (`RNF-01` a `RNF-09`) / Riesgos (`RSG-02`, `RSG-03`, `RSG-05`, `RSG-06`) / Ruta crítica (`[ACT-08]`).
- **Justificación de la selección:** Constituye la última barrera de control antes de la liberación de cada incremento y del cierre final del proyecto (`[ACT-08]`, holgura 0). Sin un proceso riguroso y normado de verificación y validación, podrían pasar inadvertidas vulnerabilidades de acceso no autorizado, fallos en la restauración de copias de seguridad (< 99%) o incumplimientos en los tiempos de búsqueda (< 2 s) y usabilidad (SUS ≥ 80).

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.4.9.1 Purpose (Verification):** *"The purpose of the Verification process is to provide objective evidence that a system or system element fulfills its specified requirements and characteristics."* | **Se aplica completa** | Permite comprobar objetivamente que cada módulo implementado cumple los criterios de aceptación de los requisitos funcionales (`RF-01` a `RF-24`) y los umbrales cuantitativos de los requisitos no funcionales (`RNF-01` a `RNF-09`). |
| **6.4.9.3 a) Prepare for verification:** *"Define a verification strategy, select verification methods and techniques, and establish the verification environment."* | **Se aplica completa** | Se diseña un plan de pruebas que combina pruebas unitarias, de integración, de carga/rendimiento (< 2 s), de seguridad (control de permisos) y pruebas de restauración de copias de seguridad (≥ 99%). |
| **6.4.9.3 b) Perform verification:** *"Conduct verification according to the verification strategy and procedures. Record verification data and anomalies."* | **Se aplica completa** | Se ejecutan los casos de prueba al cierre de cada incremento (`H3`, `H4`, `H5`) y en la fase final (`[ACT-08]`), registrando los defectos encontrados como Issues para su corrección inmediata. |
| **6.4.11.1 Purpose (Validation):** *"The purpose of the Validation process is to provide objective evidence that the system, when in use, fulfills its business or mission objectives and stakeholder requirements, achieving its intended use in its intended operational environment."* | **Se aplica completa** | Permite validar que Paperless resuelve las necesidades de negocio (`N-1` a `N-7`) y alcanza la meta de usabilidad (puntuación mínima de 80 en la escala SUS) mediante escenarios reales de digitalización, búsqueda y recuperación. |
| **6.4.11.3 b) Perform validation:** *"Conduct validation to demonstrate that the system satisfies the stakeholder requirements in the operational or representative environment."* | **Se aplica parcialmente** | Dado el contexto académico sin despliegue en una empresa real, la validación se ejecuta en un entorno representativo controlado con conjuntos de documentos de prueba y evaluaciones de usabilidad simuladas con usuarios tipo. |

---

## 3. Caracterización según CMMI

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **VER SG 1 Prepare for Verification:** *"Preparation for verification is conducted."* | **Se aplica completa** | Se preparan los conjuntos de datos de prueba (documentos escaneados, metadatos, usuarios con distintos roles y copias de seguridad) y el entorno de ejecución antes de iniciar las pruebas. |
| **VER SP 1.1 Select Work Products for Verification:** *"Select work products to be verified and verification methods to be used."* | **Se aplica completa** | Se seleccionan los 6 módulos funcionales, la base de datos SQL y los entregables documentales, asignando pruebas automatizadas, pruebas de estrés y revisiones por pares. |
| **VER SG 3 Verify Selected Work Products:** *"Selected work products are verified against their specified requirements."* | **Se aplica completa** | Se ejecutan las pruebas de verificación funcional y no funcional, midiendo tiempos de respuesta (< 2 s), tasas de recuperación (≥ 99%) y ausencia de brechas de acceso no autorizado (`RSG-02`). |
| **VER SP 3.2 Analyze Verification Results:** *"Analyze results of all verification activities."* | **Se aplica completa** | Se analizan los registros de ejecución y métricas obtenidas para determinar si el incremento cumple los criterios de salida del hito (`H3` a `H6`) o requiere retrabajo. |
| **VAL SG 2 Validate Product or Product Components:** *"The product or product components are validated to ensure that they are suitable for use in their intended operating environment."* | **Se aplica completa** | Se validan los flujos completos de extremo a extremo (escaneo → OCR → clasificación → búsqueda → auditoría → respaldo/restauración) y se aplica el cuestionario SUS para confirmar una puntuación ≥ 80. |

---

## 4. Narrativa de implementación consolidada

Al cierre de cada incremento iterativo y durante la actividad terminal de la ruta crítica `[ACT-08]` (*Verificación integral, pruebas no funcionales y entrega final*, 20 días hábiles), el equipo de calidad ejecuta los procesos **6.4.9 (Verification)** y **6.4.11 (Validation)** de ISO/IEC/IEEE 12207:2017 junto con las áreas **Verification (VER)** y **Validation (VAL)** de CMMI.

En la fase de preparación (**6.4.9.3 a** / **VER SG 1**), el equipo selecciona los módulos críticos a evaluar (**VER SP 1.1**) y construye un repositorio representativo de documentos PDF e imágenes escaneadas, junto con perfiles de usuario (empleado, administrador, gerente de TI). Durante la ejecución de pruebas (**6.4.9.3 b** / **VER SG 3**), se somete el buscador a consultas concurrentes para comprobar tiempos de respuesta inferiores a 2 segundos (`RNF-07`), se realizan intentos de acceso sin privilegios para verificar la mitigación del riesgo `RSG-02`, y se simula una pérdida de datos para ejecutar una restauración desde copia de seguridad, comprobando que al menos el 99% de los documentos y metadatos se recuperen íntegramente (`RNF-09` / `RSG-05`). Posteriormente, los resultados se analizan (**VER SP 3.2**) y se realiza la validación de extremo a extremo en un entorno representativo (**6.4.11.3 b** / **VAL SG 2**), aplicando la escala de usabilidad SUS (meta ≥ 80) para autorizar el cierre formal del hito `H6` y la entrega de **Paperless**.
