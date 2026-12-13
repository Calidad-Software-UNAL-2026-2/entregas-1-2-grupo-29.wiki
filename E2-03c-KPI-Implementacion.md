# E2-03c — KPI de Proceso Crítico: Implementación del Software

## 1. Identificación del proceso

- **Proceso:** Implementación del software (correspondiente al proceso *6.4.7 Implementation* de ISO/IEC/IEEE 12207:2017 y *Product Integration (PI)* / *Technical Solution (TS) SG 3* de CMMI).
- **Caracterización en la Entrega 1:** [[07d-Proceso-Implementacion]]
- **Por qué fue crítico:** **Calidad, Riesgos y Ruta crítica** — Concentra el 50% de la duración de la ruta crítica (`60 de los 120 días hábiles` en `#50` `[ACT-04]`, `#51` `[ACT-05]` y `#52` `[ACT-06]`) y el mayor volumen de esfuerzo estimado (`576,64 horas FPA`), impactando directamente la seguridad, los tiempos de respuesta (`RNF-01` a `RNF-09`), los riesgos (`RSG-01`, `RSG-02`, `RSG-03`, `RSG-05`, `RSG-06`) y las fechas de entrega de cada incremento, tal como quedó registrado en [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar el proceso de implementación del software con el propósito de controlarlo y mejorarlo con respecto al cumplimiento de plazos en la ruta crítica, éxito en la integración de Pull Requests y contención de retrabajo, desde el punto de vista del Líder Técnico, en el contexto de la construcción incremental de Paperless."*

> **Objetivo:** Analizar el proceso de implementación del software con el propósito de controlarlo y mejorarlo con respecto al desempeño del cronograma en actividades de holgura cero, tasa de integración exitosa y reducción de esfuerzo en retrabajo, desde el punto de vista del Líder Técnico, en el contexto del desarrollo de Paperless.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Cumplen las actividades de implementación de la ruta crítica (`#50`, `#51`, `#52`) con su duración planificada de 20 días hábiles por incremento y la secuencia de integración definida (`PI SP 1.1`) sin generar retrasos? | `#50` (`[ACT-04]`), `#51` (`[ACT-05]`), `#52` (`[ACT-06]`), `#5` (`[RSG-04]`) |
| P2 | ¿Qué proporción de los Pull Requests de integración hacia `develop`/`main` superan las pruebas unitarias de desarrollador, revisión de pares y trazabilidad a requisitos (`6.4.5.3 c`) en el primer intento? | `#4` (`[RSG-03]`), `#6` (`[RSG-05]`), `#23`, `#30`, `#35` |
| P3 | ¿Cuál es el porcentaje de esfuerzo invertido por los 3 integrantes en retrabajo (corrección de código rechazado o conflictos de integración) respecto al esfuerzo total codificado en cada incremento? | `#7` (`[RSG-06]`), `#14`, `#15`, `#41` |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1: Índice de desempeño del cronograma en construcción (SPI_C)** | P1 | `X = EV_C / PV_C`<br>**EV_C** = Valor ganado (en puntos de historia o días-persona completados) de las actividades `#50`, `#51` y `#52` a la fecha de corte.<br>**PV_C** = Valor planificado acumulado según la línea base PERT (20 días hábiles por incremento siguiendo la secuencia `H3 → H4 → H5`).<br>**Fuente:** Tablero *Roadmap* en GitHub Projects y seguimiento semanal.<br>**Frecuencia:** Semanal. | Razón (`>= 0,0`) | `>= 1,00` | `< 0,92` | Derivado de **CMMI PI SP 1.1** y **GP 2.4**; al tener **holgura cero (`0 días`)**, un `SPI_C < 0,92` equivale a más de `1,5 días` de atraso en un incremento, activando el riesgo `#5` (`[RSG-04]`). |
| **KPI-2: Tasa de éxito de integración en primer intento** | P2 | `X = (A / B) * 100`<br>**A** = Número de Pull Requests hacia `develop`/`main` enlazados a `[RF-XX]`/`[RNF-XX]` que superan las pruebas unitarias, verificaciones de contrato OCR/SQL y revisión de pares sin ser rechazados.<br>**B** = Número total de Pull Requests abiertos para integrar funcionalidades de `[MOD-01]` a `[MOD-06]`.<br>**Fuente:** Historial de Pull Requests y checks en GitHub.<br>**Frecuencia:** Semanal y al cierre de cada incremento. | Razón (`0%` a `100%`) | `>= 90%` | `< 75%` | Basado en **ISO 12207 (6.4.5.3 b/c)** y **CMMI TS SP 3.1**; evita cuellos de botella al integrar el conector OCR (`#4`) y la restauración de respaldos (`#6`). |
| **KPI-3: Porcentaje de esfuerzo en retrabajo de código** | P3 | `X = (H_retrabajo / H_total) * 100`<br>**H_retrabajo** = Horas invertidas en corregir defectos de codificación, refactorizar PR rechazados o resolver conflictos de ramas.<br>**H_total** = Horas totales de ingeniería invertidas en el incremento (sobre el presupuesto total de `576,64 h`).<br>**Fuente:** Registro de tiempo por issue (`bug` / `rework` vs `feature`) en GitHub.<br>**Frecuencia:** Al cierre de cada incremento (`H3`, `H4`, `H5`). | Razón (`0%` a `100%`) | `<= 10%` | `> 18%` | Protege la capacidad de horas-hombre de los **3 integrantes** del equipo frente a desviaciones presupuestales en la Curva S. |