# Paso 6.4 — Presupuesto y Curva S

## Reservas

Tomando como base el esfuerzo estimado mediante Análisis de Puntos de Función (**72,08 PF ajustados = 576,64 horas** a una productividad de 8 horas/PF) y una tarifa de referencia de **$25.000 COP/hora** (calculada a partir del promedio salarial del sector TI en Colombia para desarrolladores junior/intermedios, incluyendo factor prestacional y costos operativos), el costo directo de ejecución de **Paperless** es de **$14.416.000 COP**. Sobre esta base se establecen las siguientes reservas:

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | **$1.441.600 COP** (10% del costo base) | Destinada a cubrir los riesgos identificados en el Registro de Riesgos (Paso 5), como fallos en la integración del servicio OCR (`RSG-03`), ajustes técnicos en el módulo de copias de seguridad y restauración (`RSG-05`) o retrabajo derivado de defectos detectados durante las pruebas no funcionales (`RSG-06`). Con esta reserva se conforma el Presupuesto Base (**BAC = $15.857.600 COP**). |
| Reserva de gestión | **$792.880 COP** (5% sobre el BAC) | Monto adicional contemplado para afrontar situaciones imprevistas no identificadas en la planificación inicial o cambios mayores aprobados mediante control de cambios. No forma parte de la línea base de costos y su uso requiere autorización formal, elevando el **Presupuesto Total del Proyecto a $16.650.480 COP**. |

---

## Curva S

La Curva S representa la distribución acumulada del **Presupuesto Base (BAC = $15.857.600 COP)** a lo largo de los seis meses de ejecución de Paperless. Refleja un inicio progresivo durante la planificación y el diseño (Meses 1 y 2), la mayor concentración de esfuerzo y costo durante los tres incrementos de construcción (Meses 3, 4 y 5) y una estabilización en el cierre y verificación integral (Mes 6):

| Mes / Hito | Fase Principal | Esfuerzo Mensual (Horas) | % Mensual | Costo Mensual (COP) | Costo Acumulado (COP) | % Acumulado |
|---|---|---:|---:|---:|---:|---:|
| **Mes 1 (`H1`)** | Planificación y Requisitos | 28,83 h | 5% | $792.880 | $792.880 | 5% |
| **Mes 2 (`H2`)** | Arquitectura y Diseño | 57,66 h | 10% | $1.585.760 | $2.378.640 | 15% |
| **Mes 3 (`H3`)** | Desarrollo Incremento 1 | 144,16 h | 25% | $3.964.400 | $6.343.040 | 40% |
| **Mes 4 (`H4`)** | Desarrollo Incremento 2 | 172,99 h | 30% | $4.757.280 | $11.100.320 | 70% |
| **Mes 5 (`H5`)** | Desarrollo Incremento 3 | 126,86 h | 22% | $3.488.672 | $14.588.992 | 92% |
| **Mes 6 (`H6`)** | Testing Integral y Cierre | 46,14 h | 8% | $1.268.608 | $15.857.600 | 100% |
| **Total BAC** | **Proyecto Completo** | **576,64 h** | **100%** | **$15.857.600** | **$15.857.600** | **100%** |

<img width="1376" height="768" alt="curva s" src="https://github.com/user-attachments/assets/598da9e7-9ca2-4950-8c8d-3a390a665f40" />


## Resumen y conclusión del trabajo práctico en GitHub Projects

En el GitHub Project del equipo (**PMP — grupo-29**) se estructuró y centralizó la planificación operativa de la **Plataforma de Archivo Digital Paperless** mediante la vista **Roadmap**, articulando seis hitos mensuales (**Milestones** `H1` a `H6`) y los módulos funcionales del sistema (`[MOD-00]` a `[MOD-06]`) dentro del horizonte de ejecución de seis meses (diciembre de 2026 a junio de 2027).

* **Cronograma e hitos (enfoque iterativo e incremental):** El calendario organiza el proyecto en seis fases secuenciales con entregas verificables:
  * **H1 (Mes 1):** Planificación y aprobación de la línea base de requisitos.
  * **H2 (Mes 2):** Diseño arquitectónico, esquema de base de datos SQL y controles de seguridad.
  * **H3 (Mes 3 — Incremento 1):** Gestión de usuarios/permisos (`MOD-01`) y carga/digitalización de documentos (`MOD-02`).
  * **H4 (Mes 4 — Incremento 2):** Integración con motor OCR, clasificación y metadatos (`MOD-03`), y búsqueda avanzada (`MOD-04`).
  * **H5 (Mes 5 — Incremento 3):** Auditoría y reportes administrativos (`MOD-05`), más copias de seguridad y restauración verificada (`MOD-06`).
  * **H6 (Mes 6):** Pruebas integrales y no funcionales (tiempos de respuesta < 2 s, disponibilidad del 99,9%, MTBF ≥ 1.000 h, usabilidad SUS ≥ 80 y restauración ≥ 99%), documentación final y entrega.
* **Análisis PERT y Ruta Crítica:** Mediante la evaluación probabilística de tiempos ($t_e = (O + 4M + P)/6$), se determinó una duración total esperada de **24 semanas (6 meses)**. La **ruta crítica** está conformada por la secuencia `Planificación (2 sem.) → Requisitos (2 sem.) → Diseño (4 sem.) → Incremento 1 (4 sem.) → Incremento 2 (4 sem.) → Incremento 3 (4 sem.) → Verificación y Entrega (4 sem.)`, sin holgura disponible, mientras que la elaboración paralela de manuales técnicos y de usuario cuenta con una holgura de 5 días hábiles (1 semana).
* **Conclusión:** La integración entre las estimaciones de esfuerzo (FPA: `72,08 PF` / `576,64 horas` y Planning Poker: `61 puntos`), el presupuesto con reservas (`$16.650.480 COP` totales distribuidos en la Curva S) y la trazabilidad visual en GitHub Projects permite al equipo monitorear desviaciones de tiempo y costo en cada iteración, garantizando el cumplimiento del alcance aprobado.
