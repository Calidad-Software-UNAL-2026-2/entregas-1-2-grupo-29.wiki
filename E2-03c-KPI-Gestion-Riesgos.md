# E2-03c — KPI de Proceso Crítico: Gestión de Riesgos

## 1. Identificación del proceso

- **Proceso:** Proceso de Gestión de Riesgos (*Risk Management Process*)
- **Caracterización en la Entrega 1:** [[07d-Proceso-Gestion-Riesgos]]
- **Por qué fue crítico:** **Riesgos** — Mitiga de forma proactiva los riesgos técnicos y operativos de mayor exposición del proyecto (`RSG-01` falla/latencia del motor OCR externo, `RSG-02` exposición de documentos confidenciales y `RSG-03` corrupción de respaldos), protegiendo la línea base de costo y tiempo según [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar el proceso de gestión de riesgos con el propósito de controlarlo y mejorarlo con respecto a la oportunidad en el monitoreo y efectividad de las mitigaciones aplicadas, desde el punto de vista del Gerente de Proyecto, en el contexto de la ejecución de Paperless."*

> **Objetivo:** Analizar el proceso de gestión de riesgos con el propósito de controlarlo y mejorarlo con respecto a la disciplina de monitoreo periódico y la reducción efectiva de exposición residual, desde el punto de vista del Gerente de Proyecto, en el contexto de la ejecución de Paperless.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Con qué puntualidad realiza el equipo las sesiones quincenales de revisión del perfil de riesgos y actualización de disparadores (*triggers*)? | Riesgo `RSG-01` (`#NN`), Riesgo `RSG-02` (`#NN`) — monitoreo continuo exigido por ISO 12207 (`6.3.4.2 e`) |
| P2 | ¿Qué porcentaje de los riesgos con severidad Alta o Crítica cuentan con planes de mitigación implementados y verificados antes del hito donde pueden materializarse? | Riesgo `RSG-01` (`#NN`), Riesgo `RSG-03` (`#NN`), `#15`, `#46` |
| P3 | ¿En qué proporción se logra evitar la materialización de riesgos identificados (o absorber su impacto dentro de la reserva de contingencia del 10%) sin afectar el cronograma? | Riesgo `RSG-04` (`#NN`), `#23`, `#30` |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1: Puntualidad de revisiones del perfil de riesgos** | P1 | `X = (A / B) * 100`<br>**A** = Número de sesiones quincenales de revisión y actualización del Registro de Riesgos ejecutadas en la fecha programada en el PMP.<br>**B** = Número total de sesiones quincenales planificadas durante los 6 meses del proyecto (`12` sesiones).<br>**Fuente:** Bitácora de actualizaciones en la vista *Riesgos* de GitHub Projects y actas de seguimiento.<br>**Frecuencia:** Mensual. | Razón (`0%` a `100%`) | `100%` | `< 85%` | Exigido por **ISO 12207 (6.3.4.2 b/e)**; perder dos revisiones seguidas deja sin vigilancia los disparadores de latencia OCR (`RSG-01`) o sobrecarga SQL (`RSG-04`). |
| **KPI-2: Cobertura de mitigación preventiva en riesgos altos/críticos** | P2 | `X = (A / B) * 100`<br>**A** = Número de riesgos con exposición inicial Alta o Crítica (`>= 12`) cuyas acciones preventivas fueron implementadas y probadas antes del hito objetivo.<br>**B** = Número total de riesgos identificados con exposición Alta o Crítica (`>= 12`).<br>**Fuente:** Registro de Riesgos en GitHub Projects e issues de tareas técnicas vinculadas.<br>**Frecuencia:** Al cierre de `H2`, `H3`, `H4` y `H5`. | Razón (`0%` a `100%`) | `100%` | `< 80%` | Derivado de **CMMI RSKM SP 3.1/3.2**; los riesgos críticos de seguridad (`#15`) y respaldos (`#46`) deben estar mitigados estructuralmente antes del cierre de construcción. |
| **KPI-3: Tasa de contención de riesgos sin desviación de cronograma** | P3 | `X = (1 - (M / T)) * 100`<br>**M** = Número de riesgos materializados que provocan retraso en hitos contractuales o superan la reserva de contingencia asignada.<br>**T** = Número total de riesgos activos monitoreados en el proyecto.<br>**Fuente:** Registro de Riesgos y control de avance de hitos (`H1`–`H6`).<br>**Frecuencia:** Al cierre de cada incremento. | Razón (`0%` a `100%`) | `>= 90%` | `< 80%` | Protege la línea base de tiempo (`120 días hábiles`) y la reserva de contingencia del 10% (`$1.441.600 COP`) establecida en el presupuesto del proyecto. |