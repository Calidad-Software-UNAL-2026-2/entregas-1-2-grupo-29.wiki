# E2-03d — KPI de Proceso Crítico: Implementación e Integración

## 1. Identificación del proceso

- **Proceso:** Proceso de Implementación e Integración (*Implementation and Integration Processes*)
- **Caracterización en la Entrega 1:** [[07e-Proceso-Implementacion-Integracion]]
- **Por qué fue crítico:** **Ruta crítica** — Soporta directamente las actividades de holgura cero (`[ACT-04]`, `[ACT-05]`, `[ACT-06]` y `[ACT-08]`) que concentran el 67% de la duración de la ruta crítica (`80 de 120 días hábiles`), por lo que cualquier retrabajo o fallo de integración desplaza la fecha de entrega contractual según [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar el proceso de implementación e integración con el propósito de controlarlo y mejorarlo con respecto a la velocidad de entrega incremental, calidad de integración y estabilidad del código, desde el punto de vista del Líder Técnico / Arquitecto, en el contexto de las actividades de ruta crítica de Paperless."*

> **Objetivo:** Analizar el proceso de implementación e integración con el propósito de controlarlo y mejorarlo con respecto al cumplimiento de plazos en actividades de holgura cero, estabilidad de integración y reducción de retrabajo, desde el punto de vista del Líder Técnico / Arquitecto, en el contexto del desarrollo de Paperless.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Cumplen las actividades de implementación e integración de la ruta crítica (`[ACT-04]`, `[ACT-05]`, `[ACT-06]`, `[ACT-08]`) con sus duraciones planificadas sin consumir holgura negativa? | Actividad `[ACT-04]` (`#NN`), `[ACT-05]` (`#NN`), `[ACT-06]` (`#NN`), `[ACT-08]` (`#NN`) |
| P2 | ¿Qué proporción de las integraciones de módulos (Pull Requests hacia `develop`/`main`) pasan las pruebas automatizadas y verificación de interfaces en el primer intento? | `#23`, `#30`, `#35` (acoplamiento de carga, OCR externo e índice de búsqueda) |
| P3 | ¿Cuál es el porcentaje de esfuerzo de desarrollo invertido en retrabajo por defectos de integración o incumplimiento de estándares respecto al esfuerzo total codificado? | Actividad `[ACT-08]` (`#NN`), `#41` (estabilidad de integración entre núcleo y auditoría) |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1: Índice de desempeño del cronograma en ruta crítica (SPI_RC)** | P1 | `X = EV_RC / PV_RC`<br>**EV_RC** = Valor ganado (en días-persona o puntos completados) de las actividades de implementación e integración de ruta crítica (`[ACT-04]`, `[ACT-05]`, `[ACT-06]`, `[ACT-08]`) a la fecha de corte.<br>**PV_RC** = Valor planificado acumulado para dichas actividades en la línea base del cronograma PERT.<br>**Fuente:** Tablero de cronograma en GitHub Projects y seguimiento semanal.<br>**Frecuencia:** Semanal. | Razón (`>= 0,0`) | `>= 1,00` | `< 0,92` | Al tener **holgura cero (`0 días`)**, un `SPI_RC < 0,92` equivale a más de `1,5 días` de retraso en un incremento de 20 días, amenazando el hito contractual correspondiente. |
| **KPI-2: Tasa de éxito de integración en primer intento** | P2 | `X = (A / B) * 100`<br>**A** = Número de Pull Requests de integración hacia `develop`/`main` que superan las pruebas unitarias, de contrato de interfaz y revisión de código sin ser rechazados por fallos de ensamblaje.<br>**B** = Número total de Pull Requests abiertos para integrar módulos (`[MOD-01]` a `[MOD-06]`).<br>**Fuente:** Historial de Pull Requests y checks de CI en GitHub.<br>**Frecuencia:** Semanal y al cierre de cada incremento. | Razón (`0%` a `100%`) | `>= 90%` | `< 75%` | Basado en **CMMI PI SP 2.1/3.2**; evita cuellos de botella al ensamblar el servicio OCR externo (`[MOD-03]`) y el buscador (`[MOD-04]`). |
| **KPI-3: Porcentaje de esfuerzo en retrabajo de código** | P3 | `X = (H_retrabajo / H_total) * 100`<br>**H_retrabajo** = Horas invertidas en corregir defectos de implementación, refactorizar código rechazado o resolver conflictos de integración.<br>**H_total** = Horas totales de ingeniería invertidas en el incremento (construcción + retrabajo).<br>**Fuente:** Registro de tiempo por issue (`bug` / `rework` vs `feature`) en GitHub.<br>**Frecuencia:** Al cierre de cada incremento (`H3`, `H4`, `H5`, `H6`). | Razón (`0%` a `100%`) | `<= 10%` | `> 18%` | Referente de productividad en desarrollo ágil/incremental; superar el `18%` de retrabajo compromete la capacidad de horas-hombre presupuestada para el equipo de 5 personas. |