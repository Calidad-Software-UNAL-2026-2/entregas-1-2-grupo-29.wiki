# E2-03b — KPI de Proceso Crítico: Aseguramiento de la Calidad

## 1. Identificación del proceso

- **Proceso:** Proceso de Aseguramiento de la Calidad (*Quality Assurance Process*)
- **Caracterización en la Entrega 1:** [[07c-Proceso-Aseguramiento-Calidad]]
- **Por qué fue crítico:** **Calidad** — Garantiza el cumplimiento objetivo de los atributos críticos de seguridad (`#14`, `#15`), rendimiento (`#23`, `#35`), accesibilidad (`#29`) y auditoría (`#41`) mediante revisiones y auditorías independientes antes de aprobar los hitos contractuales (`H1` a `H6`), tal como quedó registrado en [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar el proceso de aseguramiento de la calidad con el propósito de controlarlo y mejorarlo con respecto a la efectividad en la detección temprana de defectos y cumplimiento de revisiones independientes, desde el punto de vista del Líder de Calidad, en el contexto del desarrollo incremental de Paperless."*

> **Objetivo:** Analizar el proceso de aseguramiento de la calidad con el propósito de controlarlo y mejorarlo con respecto a la cobertura oportuna de auditorías y eficacia en la resolución de no conformidades, desde el punto de vista del Líder de Calidad, en el contexto de la construcción e integración de Paperless.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Qué proporción de los entregables y productos de trabajo planificados en cada hito (`H1` a `H6`) son auditados objetivamente antes de su cierre formal? | `#14`, `#15`, `#41` (verificación obligatoria de seguridad y trazabilidad en cada incremento) |
| P2 | ¿Con qué eficacia logra el proceso de revisión detectar defectos de calidad interna antes de que los módulos avancen a la fase de integración final? | `#23`, `#35` (prevención de degradación de latencia en carga y búsqueda) |
| P3 | ¿Qué tan oportuna es la resolución y cierre de las no conformidades detectadas durante las evaluaciones de proceso y producto? | `#29`, `#46` (cumplimiento de accesibilidad e integridad de respaldos antes de liberación) |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1: Cumplimiento de auditorías de hito** | P1 | `X = (A / B) * 100`<br>**A** = Número de revisiones independientes de producto y proceso ejecutadas con lista de chequeo firmada antes del cierre del hito.<br>**B** = Número total de revisiones planificadas en el plan de calidad para los hitos `H1`–`H6`.<br>**Fuente:** Actas de revisión y check-lists de calidad en GitHub.<br>**Frecuencia:** Al cierre de cada hito mensual. | Razón (`0%` a `100%`) | `100%` | `< 90%` | Exigido por **ISO 12207 (6.3.8.2 b/c)** y **CMMI PPQA SP 1.1/1.2**; omitir una auditoría de hito compromete la aprobación de desembolsos contractuales. |
| **KPI-2: Eficacia de remoción temprana de defectos (DRE)** | P2 | `X = (D_rev / (D_rev + D_int)) * 100`<br>**D_rev** = Número de defectos o incumplimientos de RNF detectados en revisiones de código/PR y pruebas de módulo antes de integrar.<br>**D_int** = Número de defectos escapados que se detectan recién en integración final (`[ACT-08]`) o pruebas de aceptación.<br>**Fuente:** Historial de Pull Requests e issues etiquetados como defecto en GitHub.<br>**Frecuencia:** Al cierre de cada incremento (`H3`, `H4`, `H5`). | Razón (`0%` a `100%`) | `>= 85%` | `< 75%` | Basado en referentes estándar de ingeniería de calidad (Jones); asegura que los problemas de seguridad (`#14`, `#15`) y rendimiento (`#23`, `#35`) se filtren antes de la ruta crítica final. |
| **KPI-3: Tiempo medio de cierre de no conformidades** | P3 | `X = sum(T_cierre_i) / N`<br>**T_cierre_i** = Días hábiles transcurridos desde el registro de la no conformidad `i` hasta su verificación de cierre conforme.<br>**N** = Número total de no conformidades registradas en el periodo.<br>**Fuente:** Marcas de tiempo de creación y cierre de issues de no conformidad en GitHub.<br>**Frecuencia:** Quincenal y al cierre de cada hito. | Razón (días hábiles, `>= 0`) | `<= 2,0 días hábiles` | `> 4,0 días hábiles` | Alineado con **CMMI PPQA SP 2.1**; en incrementos de 20 días hábiles, una no conformidad abierta por más de 4 días bloquea la integración del módulo dependiente. |