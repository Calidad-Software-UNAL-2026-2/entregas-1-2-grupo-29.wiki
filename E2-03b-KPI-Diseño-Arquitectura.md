# E2-03b — KPI de Proceso Crítico: Diseño y Arquitectura del Sistema

## 1. Identificación del proceso

- **Proceso:** Diseño y arquitectura del sistema (correspondiente a *6.4.4 Architecture Definition* y *6.4.5 Design Definition* de ISO/IEC/IEEE 12207:2017, y *Technical Solution (TS)* de CMMI).
- **Caracterización en la Entrega 1:** [[07c-Proceso-Diseño-Arquitectura]]
- **Por qué fue crítico:** **Calidad, Riesgos y Ruta crítica** — Define las decisiones estructurales que habilitan la seguridad RBAC/MFA (`#14`, `#15`), el rendimiento de carga y búsqueda (`#23`, `#30`, `#35`) y la integridad de respaldos (`#46`), mitiga los riesgos de acceso no autorizado (`#3` `[RSG-02]`), fallo de integración OCR (`#4` `[RSG-03]`) y pérdida de respaldos (`#6` `[RSG-05]`), y soporta directamente la actividad crítica `#49` (`[ACT-03]`, holgura cero), tal como quedó registrado en [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar el proceso de diseño y arquitectura del sistema con el propósito de controlarlo y mejorarlo con respecto a la completitud de contratos de interfaz, eficacia de revisión técnica y estabilidad del diseño, desde el punto de vista del Arquitecto de Software, en el contexto de la construcción incremental de Paperless."*

> **Objetivo:** Analizar el proceso de diseño y arquitectura del sistema con el propósito de controlarlo y mejorarlo con respecto a la completitud de especificaciones técnicas, eficacia de revisión por pares y estabilidad del modelo arquitectónico, desde el punto de vista del Arquitecto de Software, en el contexto del desarrollo de Paperless.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Qué porcentaje de las interfaces críticas del sistema (motor OCR externo, gestor SQL, autenticación MFA y copias de seguridad) cuentan con contratos técnicos y mecanismos habilitadores especificados y revisados antes de iniciar la construcción de cada incremento? | `#4` (`[RSG-03]`), `#14`, `#15`, `#46`, `#49` (`[ACT-03]`) |
| P2 | ¿Qué tan eficaz es la revisión técnica del paquete de datos de arquitectura (diagramas de componentes, modelo relacional SQL y matriz RBAC) para detectar defectos estructurales de seguridad o rendimiento antes del cierre del hito `H2`? | `#3` (`[RSG-02]`), `#23`, `#35`, `#49` (`[ACT-03]`) |
| P3 | ¿Qué tan estable se mantiene la línea base arquitectónica y del esquema relacional SQL definida en `#49` durante la ejecución de los tres incrementos de construcción (`#50`, `#51`, `#52`)? | `#30`, `#6` (`[RSG-05]`), `#50` (`[ACT-04]`), `#51` (`[ACT-05]`), `#52` (`[ACT-06]`) |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1: Cobertura de contratos de interfaz y mecanismos habilitadores** | P1 | `X = (A / B) * 100`<br>**A** = Número de interfaces y mecanismos técnicos (contratos JSON/REST para OCR, esquema SQL con índices invertidos, middleware RBAC y protocolo SHA-256 de respaldos) documentados y aprobados en el paquete técnico antes del incremento.<br>**B** = Número total de interfaces y mecanismos críticos requeridos por los módulos del incremento (`[MOD-01]` a `[MOD-06]`).<br>**Fuente:** Paquete de datos técnicos en `/docs` y revisión de cierre de `#49` (`[ACT-03]`).<br>**Frecuencia:** Al cierre de diseño (`H2`) y previo al inicio de cada incremento (`H3`, `H4`, `H5`). | Razón (`0%` a `100%`) | `100%` | `< 85%` | Derivado de **ISO 12207 (6.4.5.3 b)** y **CMMI TS SP 2.3**; garantiza que todos los integrantes del equipo cuenten con contratos inequívocos antes de codificar el acoplamiento OCR (`#4`) y permisos (`#15`). |
| **KPI-2: Eficacia de revisión técnica de artefactos de arquitectura** | P2 | `X = (D_rev / (D_rev + D_imp)) * 100`<br>**D_rev** = Número de inconsistencias o defectos estructurales de diseño (tablas SQL, índices, reglas RBAC o flujos de respaldo) detectados en las revisiones técnicas de `#49` (`[ACT-03]`).<br>**D_imp** = Número de defectos de diseño escapados que se descubren recién durante la codificación o pruebas (`#50`, `#51`, `#52`, `#54`).<br>**Fuente:** Comentarios de revisión en Pull Requests de documentación/diseño e issues de defecto en GitHub.<br>**Frecuencia:** Al cierre de `H2` y consolidado por incremento. | Razón (`0%` a `100%`) | `>= 85%` | `< 75%` | Alineado con **CMMI TS SP 2.2** y **GP 2.6**; asegura que los cuellos de botella de búsqueda (`#35`) y seguridad (`#3`) se filtren en papel antes de consumir horas de desarrollo. |
| **KPI-3: Índice de estabilidad de la línea base arquitectónica** | P3 | `X = (1 - (C_arq / E_arq)) * 100`<br>**C_arq** = Número de modificaciones mayores sobre el modelo relacional SQL o contratos de interfaz aprobados solicitadas después de cerrar `#49` (`H2`).<br>**E_arq** = Número total de elementos estructurales (tablas SQL, contratos de servicio y componentes de módulo) establecidos en la línea base de diseño.<br>**Fuente:** Historial de commits de migraciones SQL y contratos versionados en GitHub.<br>**Frecuencia:** Al cierre de cada incremento (`H3`, `H4`, `H5`). | Razón (`0%` a `100%`) | `>= 90%` | `< 80%` | Protege la ruta crítica de construcción (`60 días hábiles` en `#50`–`#52` con holgura cero) frente a retrabajos de refactorización estructural en la base de datos o interfaces. |