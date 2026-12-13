# Paso 8.2 — Plan de Gestión del Proyecto (PMP) — Paperless

> **Estructura.** Este PMP sigue las nueve cláusulas del plan de gestión definidas en la sección 5 de la **ISO/IEC/IEEE 16326:2009** (1 Visión general, 2 Referencias, 3 Definiciones, 4 Contexto del proyecto, 5 Planificación, 6 Evaluación y control, 7 Entrega del producto, 8 Planes de procesos de apoyo, 9 Planes adicionales). Cada cláusula sintetiza lo desarrollado en los Pasos 1 a 7 y enlaza al detalle solo como referencia. Las brechas respecto a la norma se declaran en la sección final.

## Historial de revisiones del PMP

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | _(fecha del último commit de la Entrega 1 en la wiki)_ | Versión inicial: las nueve cláusulas de la norma. | Entrega 1: plan de gestión del proyecto. |
| 2.0 | _(fecha del commit de esta actualización)_ | Cláusulas 4.2 (mejora de procesos), 4.5 (aceptación), 6.5 y 8.6 (calidad), 8.4 (configuración), 8.7 (medición), 8.8 (revisiones), 8.9 (verificación y validación) y la tabla de brechas. | Entrega 2: se incorpora el plan de calidad (medidas de producto y de calidad en uso, indicadores de los tres procesos críticos, ciclo de mejora simulado y prácticas de mejora continua). |

---

## 1. Visión general del proyecto (16326 — Cláusula 1)

### 1.1 Resumen del proyecto

**Propósito.** El proyecto **Plataforma de Archivo Digital Paperless** diseña, construye y valida una solución web centralizada que permite a una organización digitalizar, clasificar, consultar y resguardar su acervo documental, reduciendo la dependencia del almacenamiento físico y los tiempos de acceso a la información. Es un dominio con exigencias de conservación documental prolongada y de trazabilidad, como el financiero y la administración pública.

**Objetivos.** Reducir en un 70 % el tiempo de búsqueda de documentos, aumentar en un 50 % la satisfacción de los usuarios, responder en menos de 2 s en búsquedas y cargas bajo carga normal, alcanzar una disponibilidad del 99,9 % con un MTBF de al menos 1.000 h, y obtener al menos 80 puntos en la escala de usabilidad SUS.

**Extensión decidida por el equipo.** El alcance original se extendió con un módulo de **copias de seguridad periódicas y restauración verificada**, con el requisito de recuperar íntegramente al menos el 99 % de los documentos y metadatos de una prueba de restauración (ver `[[01-Extension-Modelo-Verbal]]`).

**Alcance.** Seis módulos funcionales (`[MOD-01]` a `[MOD-06]`): gestión de usuarios y permisos, digitalización y carga, clasificación y metadatos con integración OCR, búsqueda avanzada, auditoría y reportes, y copias de seguridad y recuperación. Quedan fuera: el desarrollo de un motor OCR o de un gestor SQL propios, el hardware de escaneo, la migración masiva de archivos históricos y el soporte posterior a la entrega académica.

**Supuestos y restricciones.** Duración fija de seis meses (24 semanas, 120 días hábiles), del 4 de diciembre de 2026 al 4 de junio de 2027. Se asume el uso de un framework web moderno, un gestor SQL y un servicio OCR externo mediante interfaces desacopladas, por lo que la integración depende de la disponibilidad de esos servicios. Todo cambio de alcance se limita a la línea base de requisitos y pasa por control de cambios.

**Entregables.** La plataforma desplegada y validada, la línea base de requisitos (24 requisitos funcionales y 9 no funcionales a la fecha de la versión 1.0), la arquitectura y el modelo relacional SQL, tres incrementos funcionales verificables, los informes de pruebas funcionales y no funcionales, los manuales técnico y de usuario, y la documentación de gestión en GitHub.

**Resumen de cronograma y presupuesto.** Seis hitos mensuales (`H1` a `H6`) y un presupuesto base de **$15.857.600 COP**, más una reserva de gestión de $792.880 COP (ver cláusulas 5.2 y 6.4).

* **Detalle:** `[[01-Extension-Modelo-Verbal]]`, `[[02b-Actores]]`, `[[02c-Necesidades-Negocio]]`, `[[02d-Necesidades-Interesados]]` y `[[04b-Declaracion-Alcance]]`.

### 1.2 Evolución del plan

Este PMP es la línea base de la Entrega 1. Dado el enfoque iterativo e incremental, se revisa al cierre de cada hito mensual (`H1` a `H6`) y cuando se materialice un riesgo crítico o se apruebe un cambio. Cada revisión se registra en la tabla de historial del inicio de esta página y queda en el historial de commits de la wiki.

---

## 2. Referencias (16326 — Cláusula 2)

- **ISO/IEC/IEEE 12207:2017**, procesos del ciclo de vida del software. Procesos usados: planificación del proyecto (6.3.1), gestión de riesgos (6.3.4), definición de necesidades y requisitos de las partes interesadas (6.4.2), definición de arquitectura (6.4.4), definición del diseño (6.4.5), implementación (6.4.7), verificación (6.4.9) y validación (6.4.11).
- **CMMI for Development v1.3**, áreas de proceso aplicadas: planificación del proyecto (PP), gestión de riesgos (RSKM), solución técnica (TS), integración del producto (PI), verificación (VER) y validación (VAL), junto con los objetivos genéricos de GG 2.
- **ISO/IEC/IEEE 16326:2009**, estructura de este plan.
- **BABOK v3**, estructura de necesidades y requisitos.
- Enunciado del proyecto (modelo verbal) y rúbrica de la Entrega 1 del curso Calidad de Software.

---

## 3. Definiciones (16326 — Cláusula 3)

| Término | Definición |
|---|---|
| RF / RNF | Requisito funcional / requisito no funcional. |
| EDT (WBS) | Estructura de desglose del trabajo. |
| FPA | Análisis de puntos de función, técnica de estimación del tamaño funcional. |
| Planning Poker | Técnica de estimación relativa por consenso del equipo. |
| PERT / CPM | Estimación de duraciones con tres escenarios (optimista, más probable, pesimista) y método de la ruta crítica. |
| BAC | Presupuesto hasta la finalización: la línea base de costos, que incluye la reserva de contingencia. |
| Reserva de contingencia / de gestión | La primera cubre riesgos identificados y forma parte de la línea base; la segunda cubre imprevistos no identificados y requiere autorización formal. |
| MTBF / MTTR | Tiempo medio entre fallos / tiempo medio de restauración del servicio. |
| SUS | Escala de usabilidad del sistema (*System Usability Scale*). |
| WCAG | Pautas de accesibilidad para el contenido web. |
| OCR | Reconocimiento óptico de caracteres. |
| RBAC / MFA | Control de acceso basado en roles / autenticación multifactor. |
| *Tailoring* | Adaptación justificada de una norma al contexto del proyecto. |

---

## 4. Contexto del proyecto (16326 — Cláusula 4)

### 4.1 Modelo de proceso

Se adopta un **modelo de ciclo de vida iterativo e incremental con enfoque ágil**, ejecutado en seis meses: planificación y requisitos (`H1`), arquitectura y diseño (`H2`), tres incrementos de construcción (`H3`, `H4` y `H5`) y una fase final de verificación integral y entrega (`H6`). Dentro de cada incremento los procesos clave siguen la secuencia **Requisitos → Diseño → Implementación → Testing**, y los resultados de las pruebas alimentan el incremento siguiente. El mapa de procesos clave se genera con el workflow `mapa-procesos-flujo-unico.yml` en `docs/mapa-procesos.md`.

* **Detalle:** `[[03a-Mapa-Procesos-Caracterizacion]]` y `[[04c-Modelo-Ciclo-Vida]]`.

### 4.2 Plan de mejora de procesos

La mejora continua se apoya en tres mecanismos. **Indicadores:** cada proceso crítico (Diseño y arquitectura, Implementación y Testing) se controla con tres KPI, cada uno con meta y umbral de alerta; cuando un KPI cruza su umbral se abre un análisis. **Ciclo formal (PDCA):** el análisis sigue disparo, Ishikawa, cinco porqués, plan de acción, ejecución piloto, verificación y estandarización; en la Entrega 2 se simuló un ciclo sobre la tasa de éxito de integración del proceso de Implementación, y su resultado cambió la definición del proceso, las plantillas del repositorio y la regla de congelamiento de contratos (ver 8.4). **Prácticas permanentes:** integración continua con pruebas de contrato, revisión por pares con lista de chequeo, retrospectiva al cierre de cada incremento y gobierno de contratos de interfaz.

* **Detalle:** [[E2-03b-KPI-Diseño-Arquitectura]], [[E2-03c-KPI-Implementacion]], [[E2-03d-KPI-Testing]], [[E2-04a-Ciclo-PDCA]] y [[E2-05a-Practicas-Mejora-Continua]].

### 4.3 Plan de infraestructura

El entorno de ingeniería se apoya en un repositorio Git en GitHub con formularios de issues estandarizados (módulo, requisito funcional, requisito no funcional, riesgo y actividad de cronograma), GitHub Projects con las vistas *Registro de Requisitos*, *Registro de Riesgos*, *Roadmap* y *Plan de Medición*, GitHub Actions para generar el mapa de procesos, y entornos locales de desarrollo web con una base de datos SQL para pruebas de integración.

* **Detalle:** `[[03a-Mapa-Procesos-Caracterizacion]]` (proceso de gestión de infraestructura y herramientas).

### 4.4 Métodos, herramientas y técnicas

Requisitos con historias de usuario y criterios de aceptación (BABOK v3); estimación con FPA y Planning Poker; cronograma con PERT y ruta crítica (CPM) visualizado como Roadmap; presupuesto con reservas y curva S; gestión de riesgos con análisis cualitativo (probabilidad × impacto); pruebas funcionales, de carga, de seguridad y de usabilidad con SUS; y *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

* **Detalle:** `[[06a-Intro-Estimacion]]`, `[[06b-Presupuesto-Curva-S]]` y `[[07a-Aplicacion-Normativa]]`.

### 4.5 Plan de aceptación del producto

La aceptación se hace por hito, con un criterio verificable para cada uno (ver la tabla de hitos de la cláusula 5.2): aprobación de la línea base en `H1`; paquete técnico en `H2`; pruebas funcionales y de control de acceso sin defectos críticos en `H3`; extracción OCR operativa y consultas en menos de 2 s en `H4`; trazabilidad completa y restauración verificada de al menos el 99 % en `H5`; y cumplimiento de `RNF-01` a `RNF-09` con acta de entrega final en `H6`. Los criterios se formalizan en el contrato. Desde la versión 2.0, la aceptación final de `H6` también se apoya en las medidas de calidad en uso (completitud de tareas, tiempo de tarea, SUS mínimo de 80 y cero incidentes críticos de seguridad en los escenarios de riesgo), medidas con usuarios piloto en los escenarios `ESC-01` a `ESC-03`.

* **Detalle:** `[[08b-Contrato]]` (cláusulas tercera y quinta).

### 4.6 Organización del proyecto

El equipo de desarrollo del grupo 29 asume de forma distribuida los roles de liderazgo técnico, arquitectura, desarrollo de incrementos, aseguramiento de calidad, gestión de riesgos y administración de configuración en GitHub. Para garantizar rigor metodológico, cada integrante lidera y puede defender un ejercicio completo de *tailoring* (Paso 5 de riesgos, Paso 6 de estimación, cronograma y presupuesto, y los tres procesos críticos del Paso 7: diseño, implementación y testing); el reparto queda registrado en la página `Home`. Ningún artefacto es propiedad de una sola persona: cada uno pasa por revisión cruzada antes de consolidarse.

**Interesados del dominio.** Siete actores: el empleado o usuario del sistema, el administrador, el gerente de Recursos Humanos, el gerente de TI, el director de la organización, el responsable de copias de seguridad y el personal autorizado para consultar o modificar documentos.

**Interfaces externas.** El motor OCR, el gestor SQL, el servicio de autenticación institucional con MFA, el servicio de copias de seguridad y el sistema de almacenamiento de archivos. El docente y el monitor actúan como representantes del cliente para validar entregables y resolver dudas de alcance.

* **Detalle:** `[[02b-Actores]]`, `[[02e-Requisitos-Interfaz]]` y la página `Home` de la wiki.

---

## 5. Planificación del proyecto (16326 — Cláusula 5)

### 5.1 Inicio del proyecto

**Plan de estimación.** El tamaño funcional se estimó con **FPA** sobre los seis módulos (**72,08 PF ajustados**) y, con una productividad de 8 h/PF, resulta un esfuerzo de **576,64 horas**. En paralelo, una sesión de **Planning Poker** entre los integrantes arrojó **61 puntos de historia**. Los resultados se consolidan en una hoja de cálculo adjunta a la wiki.

**Plan de personal y recursos.** Los roles se distribuyen entre los integrantes del equipo (cláusula 4.6). No hay adquisiciones de hardware ni licencias comerciales: se usan herramientas gratuitas o ya disponibles para el equipo. No se elaboró un plan de capacitación (ver brechas).

* **Detalle:** `[[06a-Intro-Estimacion]]`.

### 5.2 Planes de trabajo del proyecto

**EDT.** El trabajo se descompone en seis paquetes de nivel 2 (`1.1` gestión y planificación, `1.2` ingeniería de requisitos, `1.3` diseño del sistema, `1.4` desarrollo de la plataforma, `1.5` verificación y validación, `1.6` entrega y documentación), subdivididos en 29 paquetes de trabajo de nivel 3.

**Cronograma.** 24 semanas organizadas en seis hitos y ocho actividades (`[ACT-01]` a `[ACT-08]`). El análisis PERT y de ruta crítica determinó que siete de las ocho actividades son críticas, con holgura cero: `ACT-01 → ACT-02 → ACT-03 → ACT-04 → ACT-05 → ACT-06 → ACT-08`. Los tres incrementos de construcción concentran el 50 % del tiempo crítico (60 de 120 días hábiles); con la verificación integral final llegan al 66,7 % (80 días hábiles). La elaboración de los manuales (`[ACT-07]`) es la única actividad fuera de la ruta crítica.

| Hito | Contenido | Fecha límite | Actividades |
|---|---|---|---|
| `H1` | Planificación y línea base de requisitos | 4 ene 2027 | `ACT-01`, `ACT-02` |
| `H2` | Arquitectura, modelo SQL y contratos de interfaz | 4 feb 2027 | `ACT-03` |
| `H3` | Incremento 1: `MOD-01` y `MOD-02` | 4 mar 2027 | `ACT-04` |
| `H4` | Incremento 2: `MOD-03` y `MOD-04` | 4 abr 2027 | `ACT-05` |
| `H5` | Incremento 3: `MOD-05` y `MOD-06` | 4 may 2027 | `ACT-06` |
| `H6` | Verificación integral, manuales y entrega | 4 jun 2027 | `ACT-07`, `ACT-08` |

**Presupuesto.** Costo directo de **$14.416.000 COP** (576,64 h a $25.000 COP/h), más una **reserva de contingencia del 10 %** ($1.441.600 COP) que conforma el presupuesto base **BAC = $15.857.600 COP**, y una **reserva de gestión del 5 %** sobre el BAC ($792.880 COP), de uso autorizado, para un total de **$16.650.480 COP**. La curva S acumulada es 5 % en el mes 1, 15 % en el 2, 40 % en el 3, 70 % en el 4, 92 % en el 5 y 100 % en el 6.

* **Detalle:** `[[04b-Declaracion-Alcance]]` (EDT), `[[06b-Presupuesto-Curva-S]]`, issues `[ACT-01]` a `[ACT-08]`, milestones `H1` a `H6` y vista *Roadmap*.

---

## 6. Evaluación y control del proyecto (16326 — Cláusula 6)

### 6.1 Plan de gestión de requisitos

Los requisitos viven en GitHub Issues, organizados por módulo (`[MOD-XX]`) con sus requisitos como sub-issues (`[RF-XX]` y `[RNF-XX]`). Cada RF lleva historia de usuario y criterios de aceptación; cada RNF lleva característica, enunciado, métrica y umbral. La vista *Registro de Requisitos* da la trazabilidad módulo → requisito, y cada commit y pull request referencia el identificador del requisito que implementa.

### 6.2 Plan de control de cambios de alcance

Todo cambio al alcance, a los requisitos o al cronograma se registra como solicitud de cambio en GitHub Issues, con evaluación de impacto en esfuerzo (horas FPA), cronograma (ruta crítica) y costo, y requiere aprobación escrita antes de ejecutarse. Los cambios mayores aprobados se financian con la reserva de gestión.

### 6.3 Plan de control del cronograma

El avance se compara contra las duraciones PERT y los hitos mediante la vista *Roadmap* y el cierre de issues por milestone. Un retraso en una actividad crítica se trata como riesgo `[RSG-04]` y activa su plan de contingencia.

### 6.4 Plan de control del presupuesto

La línea base de costos es el BAC y su distribución en la curva S. El seguimiento por valor ganado (CPI y SPI con costos reales) no se aplica en la versión 1.0 porque aún no hay ejecución (ver brechas).

### 6.5 Plan de aseguramiento de la calidad

La calidad se verifica contra los nueve requisitos no funcionales (`RNF-01` a `RNF-09`), con umbrales medibles: tiempo de respuesta menor a 2 s, disponibilidad del 99,9 %, MTBF mayor o igual a 1.000 h, usabilidad SUS mayor o igual a 80, accesibilidad WCAG, seguridad (cifrado y MFA) y recuperación íntegra de al menos el 99 % de las copias de seguridad. Los procesos críticos de Diseño, Implementación y Testing se caracterizan con *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

**Plan de calidad (versión 2.0).** Se controlan tres perspectivas con el modelo de la ISO/IEC 25010:2011: *calidad de producto* (cinco características seleccionadas: eficiencia de desempeño, usabilidad, fiabilidad, seguridad y mantenibilidad, con medidas de la ISO/IEC 25023 registradas como issues `[CAR-XX]` y `[MED-XX]` en la vista *Plan de Medición* del Project); *calidad en uso* (tres escenarios de uso y medidas de la ISO/IEC 25022 sobre efectividad, eficiencia, satisfacción y ausencia de riesgo); y *calidad del proceso* (nueve KPI en los tres procesos críticos). Como el sistema aún no está construido, las medidas se aplican a partir de los hitos `H3` a `H6`.

* **Detalle:** [[07a-Aplicacion-Normativa]], [[07c-Proceso-Diseño-Arquitectura]], [[07d-Proceso-Implementacion]], [[07e-Proceso-Testing]], [[E2-01a-Seleccion-Caracteristicas]] y [[E2-02a-Calidad-En-Uso]].

### 6.6 Planes de gestión de subcontratistas

No hay subcontratación. El motor OCR y el servicio de autenticación son servicios externos tratados como dependencias técnicas: se integran mediante interfaces desacopladas y su indisponibilidad se gestiona como riesgo `[RSG-03]` (ver brechas).

### 6.7 Plan de cierre del proyecto

El cierre se formaliza en `H6` con el acta de entrega final, la verificación de los requisitos no funcionales y una garantía de tres meses por defectos del desarrollo original, según el contrato. No se definió un plan de lecciones aprendidas (ver brechas).

---

## 7. Entrega del producto (16326 — Cláusula 7)

El producto se entrega de forma incremental: cada incremento (`H3`, `H4`, `H5`) se verifica antes de aceptarse y el producto completo se entrega en `H6` junto con los manuales técnico y de usuario. La entrega se acepta con el acta de entrega final y se paga contra la aprobación de cada hito (ver `[[08b-Contrato]]`). El despliegue en infraestructura real del cliente y la migración de datos quedan fuera del alcance académico (ver brechas).

---

## 8. Planes de los procesos de apoyo (16326 — Cláusula 8)

### 8.1 Supervisión del proyecto y ambiente de trabajo

La coordinación se hace íntegramente en GitHub (wiki, issues, Project y Actions). El seguimiento usa las vistas del Project y los commits de la wiki, que permiten reconstruir quién hizo qué y en qué orden.

### 8.2 Gestión de decisiones

Las decisiones de alcance, diseño y priorización se registran en los issues correspondientes y en las páginas de la wiki (por ejemplo, la elección del modelo de ciclo de vida en `[[04c-Modelo-Ciclo-Vida]]` y la selección de procesos críticos en `[[07a-Aplicacion-Normativa]]`).

### 8.3 Gestión de riesgos

La gestión de riesgos es continua: identificación, análisis (probabilidad × impacto), respuesta (evitar, transferir, mitigar o aceptar) y seguimiento. La línea base contiene seis riesgos prioritarios (`[RSG-01]` a `[RSG-06]`): pérdida o corrupción de documentos, acceso no autorizado, fallos en la integración con el OCR, retrasos en el cronograma, fallos en copias de seguridad y restauración, y defectos detectados en pruebas. Cada uno tiene responsable, estrategia y plan de contingencia.

* **Detalle:** `[[05a-Intro-Gestion-Riesgos]]`, issues `[RSG-01]` a `[RSG-06]` y vista *Registro de Riesgos*.

### 8.4 Gestión de la configuración

El control de versiones de código, documentación y líneas base se hace en Git y GitHub, con identificadores únicos (`[MOD-XX]`, `[RF-XX]`, `[RNF-XX]`, `[RSG-XX]`, `[ACT-XX]`) y revisión por pull request. Cualquier modificación a las líneas base de requisitos, alcance o cronograma requiere evaluación de impacto y aprobación del equipo. Desde la versión 2.0, los contratos de interfaz (esquema OpenAPI/JSON, modelo SQL y matriz de roles) se versionan en `/docs/contracts/`, se congelan al menos 48 horas antes de ensamblar módulos y cualquier cambio posterior exige revisión entre su autor y el equipo que lo consume; cada Pull Request usa una plantilla con lista de verificación de contratos y migraciones.

### 8.5 Gestión de la información

La documentación narrativa vive en la wiki, los registros estructurados en issues y el mapa de procesos generado en `docs/`. La confidencialidad de los datos de los usuarios y de los documentos sigue la Ley 1581 de 2012, como se pacta en el contrato.

### 8.6 Aseguramiento de la calidad

Ver la cláusula 6.5. La revisión cruzada entre integrantes antes de consolidar cada artefacto es la práctica de aseguramiento de calidad sobre los entregables de gestión; sobre el producto se aplican la revisión por pares con lista de chequeo y la integración continua con pruebas de contrato ([[E2-05a-Practicas-Mejora-Continua]]).

### 8.7 Medición

El avance físico y técnico se mide con las vistas del Project (*Roadmap*, *Registro de Requisitos*, *Registro de Riesgos* y *Plan de Medición*), comparando el avance real contra las duraciones PERT y la curva S. Los indicadores de proceso (tres KPI por proceso crítico, con meta y umbral de alerta) se recolectan semanalmente o al cierre de cada incremento, según su definición, desde los issues, Pull Requests y el Roadmap del Project; las medidas de producto y de calidad en uso se recolectan en los hitos `H3` a `H6`. Si un KPI cruza su umbral se activa el ciclo de mejora descrito en 4.2.

### 8.8 Revisiones y auditorías

Cada artefacto lo revisa un integrante distinto de quien lo elaboró, y la evidencia queda como comentarios en issues o commits de verificación en la wiki. Al cierre de cada incremento (`H3`, `H4` y `H5`) se hace una retrospectiva de 45 minutos sobre los KPI del incremento, y sus acuerdos quedan registrados en el hito. No se planificaron auditorías formales externas (ver brechas).

### 8.9 Verificación y validación

La verificación comprueba cada requisito contra sus criterios de aceptación y umbrales (pruebas unitarias, de integración, de carga, de seguridad y de restauración de copias). La validación confirma, en un entorno representativo, que el sistema resuelve las necesidades de negocio (`N-1` a `N-7`) y alcanza SUS ≥ 80. La cobertura de ejecución de pruebas con evidencia objetiva y la eficacia de remoción temprana de defectos se controlan como KPI del proceso de Testing ([[E2-03d-KPI-Testing]]).

* **Detalle:** `[[07e-Proceso-Testing]]`.

---

## 9. Planes adicionales (16326 — Cláusula 9)

- **Protección de datos y seguridad de la información.** Cifrado en tránsito y en reposo, control de acceso por roles, MFA y registro de auditoría inmutable, con tratamiento de datos personales conforme a la Ley 1581 de 2012 (ver `[[08b-Contrato]]`).
- **Respaldo y recuperación.** El módulo `[MOD-06]` realiza copias periódicas cifradas con verificación de integridad por hash y restauración verificada.

---

## Declaración explícita de brechas respecto a ISO/IEC/IEEE 16326:2009

| Cláusula de la norma | Estado | Brecha y justificación |
|---|---|---|
| **4.2 Plan de mejora de procesos** | Parcial | Desde la versión 2.0 hay KPI, un ciclo PDCA y prácticas definidos, pero el ciclo es simulado y los umbrales no se han validado con datos reales porque el sistema aún no está construido. Se ajustarán con las primeras mediciones del incremento 1. |
| **4.5 Plan de aceptación del producto** | Parcial | Hay criterios de aceptación por hito en el contrato y medidas de calidad en uso para `H6`, pero no un plan de pruebas de aceptación detallado con casos y responsables. |
| **5.1 Inicio del proyecto (plan de personal y capacitación)** | Parcial | Se definen roles pero no un calendario de disponibilidad por integrante ni un plan formal de capacitación del equipo o de los usuarios finales. |
| **6.4 Control del presupuesto** | Parcial | Existe la línea base (BAC y curva S), pero sin ejecución no hay costo real, valor ganado ni índices CPI y SPI. |
| **6.6 Gestión de subcontratistas** | No cubierto | No hay subcontratación. Los servicios externos (OCR y autenticación) se gestionan como dependencias y riesgo, sin acuerdos de nivel de servicio con terceros. |
| **6.7 Cierre del proyecto** | Parcial | Se define el acta final y la garantía, pero no un plan de lecciones aprendidas ni de archivo del proyecto. |
| **7 Entrega del producto** | Parcial | No hay plan de despliegue en infraestructura real, de migración de datos ni de transición operativa, porque el alcance excluye la operación posterior. |
| **8.2 Gestión de decisiones** | Parcial | Las decisiones se registran en issues y wiki, pero sin un proceso formal de análisis de alternativas para todas ellas. |
| **8.8 Revisiones y auditorías** | Parcial | Se hace revisión cruzada entre integrantes y retrospectiva por incremento; no se planifican auditorías formales ni revisiones con el cliente. |
| **9 Planes adicionales (continuidad ante desastres)** | Parcial | Hay respaldo y restauración lógica (`MOD-06`), pero no un plan organizacional de recuperación ante desastres físicos ni acuerdos de nivel de servicio con proveedores de nube. |
