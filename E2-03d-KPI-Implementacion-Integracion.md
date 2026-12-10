# E2-03d — KPI de Proceso Crítico: Testing (Verificación y Validación)

## 1. Identificación del proceso

- **Proceso:** Testing — Verificación y validación (correspondiente a los procesos *6.4.9 Verification* y *6.4.11 Validation* de ISO/IEC/IEEE 12207:2017, y *Verification (VER)* / *Validation (VAL)* de CMMI).
- **Caracterización en la Entrega 1:** [[07e-Proceso-Testing]]
- **Por qué fue crítico:** **Calidad, Riesgos y Ruta crítica** — Constituye la última barrera de control para validar los 24 RF y 9 RNF (`RNF-01` a `RNF-09`: tiempos `< 2 s`, disponibilidad `99,9%`, recuperación `>= 99%` y usabilidad `SUS >= 75`, meta `>= 80`), mitiga los riesgos de acceso no autorizado (`#3` `[RSG-02]`), fallos OCR (`#4` `[RSG-03]`), pérdida de respaldos (`#6` `[RSG-05]`) y defectos tardíos (`#7` `[RSG-06]`), y cierra la actividad terminal de la ruta crítica `#54` (`[ACT-08]`, holgura cero, 20 días hábiles), tal como quedó registrado en [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar el proceso de testing (verificación y validación) con el propósito de controlarlo y mejorarlo con respecto a la cobertura de requisitos críticos, eficacia de detección temprana de defectos y oportunidad de cierre de fallos, desde el punto de vista del Responsable de Calidad (QA), en el contexto de la verificación incremental y final de Paperless."*

> **Objetivo:** Analizar el proceso de testing (verificación y validación) con el propósito de controlarlo y mejorarlo con respecto a la cobertura de criterios de aceptación, eficacia de remoción temprana de defectos y velocidad de cierre de hallazgos críticos, desde el punto de vista del Responsable de Calidad (QA), en el contexto de Paperless.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Qué porcentaje de los productos de trabajo seleccionados (`VER SP 1.1`), criterios de aceptación funcionales (`RF-01` a `RF-24`) y atributos no funcionales (`#14` a `#46`) cuentan con casos de prueba ejecutados y evidencia objetiva (`6.4.9.1` / `6.4.11.1`) al cierre de cada hito? | `#14`, `#15`, `#22`, `#23`, `#29`, `#30`, `#35`, `#41`, `#46`, `#54` (`[ACT-08]`) |
| P2 | ¿Con qué eficacia logra el proceso de verificación incremental (`H3`, `H4`, `H5`) detectar y eliminar defectos antes de llegar a la verificación integral final (`#54` `[ACT-08]`)? | `#7` (`[RSG-06]`), `#54` (`[ACT-08]`) |
| P3 | ¿Qué tan oportuna es la resolución y verificación de regresión de los defectos críticos o bloqueantes reportados durante las pruebas de seguridad, OCR y copias de seguridad? | `#3` (`[RSG-02]`), `#4` (`[RSG-03]`), `#6` (`[RSG-05]`), `#7` (`[RSG-06]`) |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1: Cobertura de ejecución de pruebas y validación con evidencia** | P1 | `X = (A / B) * 100`<br>**A** = Número de requisitos (`RF` y `RNF`) y flujos extremo a extremo del incremento con pruebas ejecutadas y evidencia objetiva adjunta (logs de carga `< 2 s`, matriz RBAC, prueba de restauración `>= 99%` y encuesta `SUS`).<br>**B** = Número total de requisitos planificados para verificación/validación en el hito (`H3` a `H6`).<br>**Fuente:** Registros de ejecución (`VER SP 3.2`) y checklists de cierre de hito en GitHub.<br>**Frecuencia:** Al cierre de cada incremento (`H3`, `H4`, `H5`) y en `#54` (`H6`). | Razón (`0%` a `100%`) | `100%` | `< 90%` | Derivado de **ISO 12207 (6.4.9.3 b / 6.4.11.3 b)** y **CMMI VER SG 3 / VAL SG 2**; garantiza que ningún atributo no funcional quede sin evidencia objetiva antes de cerrar `#54` (`[ACT-08]`). |
| **KPI-2: Eficacia de remoción temprana de defectos (DRE)** | P2 | `X = (D_inc / (D_inc + D_fin)) * 100`<br>**D_inc** = Número de defectos detectados y cerrados durante las pruebas de los incrementos 1, 2 y 3 (`H3`, `H4`, `H5`).<br>**D_fin** = Número de defectos escapados que se descubren recién en la verificación integral final (`#54` `[ACT-08]`).<br>**Fuente:** Issues etiquetados como defecto/bug por milestone en GitHub.<br>**Frecuencia:** Consolidado al cierre de `#54` (`H6`). | Razón (`0%` a `100%`) | `>= 85%` | `< 75%` | Mitiga directamente el riesgo `#7` (`[RSG-06]`), evitando una acumulación de fallos críticos en los últimos 20 días hábiles de ruta crítica (`#54`). |
| **KPI-3: Tiempo medio de resolución y re-test de defectos críticos** | P3 | `X = sum(T_res_i) / N`<br>**T_res_i** = Días hábiles transcurridos desde que QA reporta un defecto crítico/bloqueante (brecha RBAC, fallo OCR o restauración `< 99%`) hasta que se corrige y supera la prueba de regresión.<br>**N** = Número total de defectos críticos reportados en el periodo.<br>**Fuente:** Marcas de tiempo de apertura y cierre de issues de defecto en GitHub.<br>**Frecuencia:** Semanal durante fases de prueba. | Razón (días hábiles, `>= 0`) | `<= 2,0 días hábiles` | `> 4,0 días hábiles` | En un equipo de **3 integrantes** y ciclos de 20 días hábiles, un defecto bloqueante abierto por más de 4 días detiene la validación del hito (`H3`–`H6`). |