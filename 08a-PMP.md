# Paso 8.2 — Plan de Gestión del Proyecto (PMP)

## 1. Visión general del proyecto (ISO/IEC/IEEE 16326:2009 — Cláusula 6.1)

### 1.1 Propósito, alcance y objetivos del proyecto
El proyecto **Plataforma de Archivo Digital Paperless** tiene como propósito diseñar, construir y validar una solución web centralizada que permita a una organización digitalizar, clasificar, consultar y resguardar su acervo documental, reduciendo la dependencia del almacenamiento físico y optimizando los tiempos de acceso a la información. Como decisión estratégica del equipo para fortalecer la continuidad operativa, el alcance original fue extendido mediante la incorporación de un módulo de **copias de seguridad periódicas y restauración verificada**, asegurando la recuperación íntegra de al menos el 99% de los documentos y metadatos ante fallos técnicos o eliminaciones accidentales.

Los objetivos operativos del proyecto se orientan a reducir en un 70% los tiempos de búsqueda documental, incrementar en un 50% la satisfacción de los usuarios finales, garantizar tiempos de respuesta inferiores a 2 segundos en cargas y búsquedas bajo condiciones normales, asegurar una disponibilidad del 99,9% (con un MTBF mínimo de 1.000 horas) y alcanzar una puntuación mínima de 75 puntos (meta objetivo de 80 puntos) en la escala de usabilidad SUS. El alcance técnico abarca seis módulos funcionales ([MOD-01] a [MOD-06]): gestión de usuarios y permisos, digitalización y carga con integración OCR, clasificación y metadatos, búsqueda avanzada, auditoría y reportes administrativos, y copias de seguridad/recuperación, excluyendo el desarrollo de motores OCR o gestores SQL propios, la adquisición de hardware de escaneo y el soporte operativo posterior a la entrega académica.

* **Referencias de profundización:** `[[01-Extension-Modelo-Verbal]]`, `[[02b-Actores]]`, `[[02c-Necesidades-Negocio]]`, `[[02d-Necesidades-Interesados]]` y `[[04b-Declaracion-Alcance]]`.

### 1.2 Supuestos y restricciones
La planificación de **Paperless** parte de la restricción temporal fija de **seis meses (24 semanas / 120 días hábiles)**, iniciando en diciembre de 2026 y finalizando en junio de 2027, bajo la ejecución de un equipo académico de tres integrantes. Se asume el uso de frameworks web modernos, un sistema gestor de bases de datos SQL y un servicio externo de reconocimiento óptico de caracteres (OCR) mediante contratos de interfaz desacoplados, condicionando la integración a la disponibilidad y estabilidad de dichos servicios externos. Asimismo, toda incorporación o ajuste funcional queda restringida a la línea base de requisitos aprobada y sujeta a control de cambios.

* **Referencias de profundización:** `[[02e-Requisitos-Interfaz]]` y `[[04b-Declaracion-Alcance]]` (sección 2).

### 1.3 Entregables del proyecto
El producto final es la **Plataforma de Archivo Digital Paperless** desplegada y validada, acompañada de sus artefactos de ingeniería y gestión estructurados en la Estructura de Desglose del Trabajo (EDT/WBS): la línea base de especificación de requisitos (24 requisitos funcionales y 9 no funcionales), la vista arquitectónica y modelo relacional SQL, tres incrementos funcionales verificables de software, los informes de pruebas funcionales y no funcionales, los manuales técnicos y de usuario, y la documentación de gestión del proyecto consolidada en GitHub.

* **Referencias de profundización:** `[[04b-Declaracion-Alcance]]` (EDT/WBS), vista *"Registro de Requisitos"* y *Milestones* `H1` a `H6` en GitHub.

### 1.4 Evolución del Plan de Gestión del Proyecto (PMP)
Este PMP constituye la línea base inicial de planificación correspondiente a la Entrega 1. Dado el enfoque iterativo e incremental del proyecto, el plan será revisado y actualizado formalmente al cierre de cada hito mensual (`H1` a `H6`) o ante la materialización de riesgos críticos o solicitudes de cambio aprobadas, manteniendo el control de versiones en el repositorio de GitHub.

* **Referencias de profundización:** `[[03a-Mapa-Procesos-Caracterizacion]]` (Proceso de Gestión de Configuración) y historial de revisiones de la Wiki.

---

## 2. Referencias normativas y glosario (ISO/IEC/IEEE 16326:2009 — Cláusula 6.2)

El marco normativo y metodológico que rige la gestión e ingeniería de **Paperless** se fundamenta en:
* **ISO/IEC/IEEE 12207:2017:** Procesos del ciclo de vida del software empleados para la definición de requisitos (`6.4.2`), planificación del proyecto (`6.3.1`), definición de arquitectura y diseño (`6.4.3`, `6.4.4`), implementación (`6.4.5`), verificación (`6.4.9`), validación (`6.4.11`) y gestión de riesgos.
* **CMMI for Development (v1.3):** Prácticas específicas y genéricas (nivel de capacidad institucionalizado administrado `GG 2`) aplicadas en planificación (`PP`), solución técnica (`TS`), integración del producto (`PI`), verificación (`VER`) y validación (`VAL`).
* **ISO/IEC/IEEE 16326:2009:** Estándar de referencia para la estructuración integral de este Plan de Gestión del Proyecto.
* **BABOK v3:** Guía utilizada para estructurar las necesidades del negocio y de los interesados en la elicitación inicial.

* **Referencias de profundización:** `[[02a-Tailoring-Normativo-Requisitos]]`, `[[04a-Tailoring-Normativo-Planificacion-Proyecto]]`, `[[07a-Aplicacion-Normativa]]` y páginas `07c` a `07e`.

---

## 3. Organización del proyecto (ISO/IEC/IEEE 16326:2009 — Cláusula 6.3)

### 3.1 Estructura organizacional, roles y responsabilidades
El equipo de desarrollo está conformado por **tres integrantes**, quienes asumen de manera distribuida y rotativa los roles de liderazgo técnico, arquitectura, desarrollo de incrementos, aseguramiento de calidad (QA), gestión de riesgos y administración de configuración en GitHub. Para garantizar rigor metodológico, cada integrante lideró de forma independiente un ejercicio completo de *tailoring* normativo (Paso 5 en riesgos, Paso 6 en estimación/cronograma y los tres procesos críticos del Paso 7 en diseño, implementación y testing). En el dominio operativo del sistema, se identifican siete actores clave: el empleado/usuario del sistema, el administrador del sistema, el gerente de Recursos Humanos, el gerente de TI, el director de la organización, el responsable de copias de seguridad y el personal autorizado para auditoría.

* **Referencias de profundización:** `[[02b-Actores]]`, `[[05a-Introduccion-Gestion-Riesgos]]`, `[[06a-Estimacion-Esfuerzos]]` y campo `Assignees` en GitHub Issues.

### 3.2 Interfaces organizacionales y técnicas
A nivel organizacional, el equipo interactúa con el docente y el monitor del curso (quienes actúan como patrocinadores y representantes de los interesados para validación de entregables y resolución de dudas de alcance), utilizando GitHub (Wiki, Issues, Projects y Actions) como entorno único de coordinación. A nivel técnico, el sistema establece interfaces formales con cinco componentes o servicios externos: el motor OCR para extracción de texto, el gestor de bases de datos SQL, el servicio de autenticación institucional (con soporte MFA), el servicio de copias de seguridad y el repositorio de almacenamiento digital.

* **Referencias de profundización:** `[[02e-Requisitos-Interfaz]]` y `[[07c-Proceso-Diseno-Arquitectura]]`.

---

## 4. Procesos técnicos y de gestión (ISO/IEC/IEEE 16326:2009 — Cláusula 6.4)

### 4.1 Modelo de ciclo de vida del proyecto
Para **Paperless** se adoptó un **modelo de ciclo de vida iterativo e incremental con enfoque ágil**, ejecutado a lo largo de seis meses mediante tres incrementos funcionales principales precedidos por fases de planificación/requisitos y arquitectura/diseño, y cerrados por una fase de verificación integral. Dentro de cada iteración, los procesos técnicos clave siguen una secuencia lógica única: **Requisitos → Diseño → Implementación → Testing**, donde los resultados de las pruebas retroalimentan el inicio del siguiente ciclo. Esta estructura fue automatizada mediante el workflow `mapa-procesos-flujo-unico.yml` en GitHub Actions.

* **Referencias de profundización:** `[[03a-Mapa-Procesos-Caracterizacion]]`, `[[04c-Modelo-Ciclo-Vida]]` y archivo `docs/mapa-procesos.md`.

### 4.2 Herramientas, técnicas, métodos y estándares
La gestión operativa se centraliza en **GitHub Projects (`PMP — grupo-29`)** mediante vistas especializadas (`Registro de Requisitos`, `Registro de Riesgos`, `Roadmap` y `Plan de Medición`). Para el dimensionamiento y programación se combinan **Análisis de Puntos de Función (FPA)**, **Planning Poker**, análisis probabilístico **PERT**, método de **Ruta Crítica (CPM)** y presupuesto con **Curva S**. Para el aseguramiento normativo y de calidad se aplican citas y prácticas de **ISO/IEC/IEEE 12207:2017** y **CMMI**, además de pruebas funcionales, de carga, seguridad y evaluación de usabilidad mediante escala **SUS**.

* **Referencias de profundización:** `[[06a-Estimacion-Esfuerzos]]`, `[[06b-Presupuesto-Curva-S]]` y `[[07a-Aplicacion-Normativa]]`.

### 4.3 Gestión de la infraestructura y entorno de trabajo
El entorno de ingeniería se soporta en un repositorio Git controlado en GitHub con plantillas estandarizadas de Issues (`modulo.yml`, `requisito-funcional.yml`, `requisito-no-funcional.yml`, `riesgo.yml` y `actividad.yml`), automatización de flujo de procesos mediante GitHub Actions, entornos locales de desarrollo web y bases de datos SQL para pruebas de integración y validación.

* **Referencias de profundización:** `[[03a-Mapa-Procesos-Caracterizacion]]` (Proceso de Gestión de Infraestructura y Herramientas).

---

## 5. Planificación del trabajo, cronograma y presupuesto (ISO/IEC/IEEE 16326:2009 — Cláusula 6.5)

### 5.1 Estructura de Desglose del Trabajo (EDT/WBS)
El alcance del proyecto se descompone jerárquicamente en **seis paquetes principales de nivel 2** (`1.1` Gestión y planificación, `1.2` Ingeniería de requisitos, `1.3` Diseño del sistema, `1.4` Desarrollo de la plataforma, `1.5` Verificación y validación, y `1.6` Entrega y documentación), subdivididos en **29 paquetes de trabajo de nivel 3** que cubren desde la declaración de alcance hasta la entrega final de **Paperless**.

* **Referencias de profundización:** `[[04b-Declaracion-Alcance]]` (sección 5 — Diagrama EDT/WBS).

### 5.2 Estimación de esfuerzos y recursos
Mediante **Análisis de Puntos de Función (FPA)** aplicado sobre los seis módulos del sistema se obtuvo un tamaño funcional ajustado de **72,08 PF**, lo que equivale a un esfuerzo total estimado de **576,64 horas de ingeniería** considerando una productividad de 8 horas/PF. De manera complementaria, la sesión colaborativa de **Planning Poker** entre los tres integrantes arrojó una estimación relativa consensuada de **61 puntos de historia**, permitiendo balancear la carga técnica entre incrementos.

* **Referencias de profundización:** `[[06a-Estimacion-Esfuerzos]]` y archivo adjunto `Estimacion_Paperless_FPA_PlanningPoker.xlsx`.

### 5.3 Cronograma, hitos y ruta crítica
El cronograma abarca 24 semanas (120 días hábiles) organizadas en seis hitos mensuales (H1 a H6) y ocho macro-actividades ([ACT-01] a [ACT-08]). El análisis PERT/CPM determinó que siete de las ocho actividades conforman la ruta crítica (ACT-01 → ACT-02 → ACT-03 → ACT-04 → ACT-05 → ACT-06 → ACT-08, con holgura igual a 0 días), concentrando la construcción de los tres incrementos (H3, H4 y H5) el 50% del tiempo crítico (60 días hábiles) y alcanzando el 66,7% (80 días hábiles) al incluir la verificación integral e integración final (H6). Únicamente la elaboración de manuales técnicos y de usuario ([ACT-07]) dispone de una holgura de 5 días hábiles.

* **Referencias de profundización:** `[[06b-Presupuesto-Curva-S]]`, Issues `[ACT-01]` a `[ACT-08]`, *Milestones* `H1`–`H6` y vista *"Roadmap"* del Project.

### 5.4 Presupuesto, reservas y Curva S
Valorando las `576,64 horas` estimadas a una tarifa de referencia del mercado TI colombiano de **$25.000 COP/hora**, el costo directo de ejecución asciende a **$14.416.000 COP**. Sumando una **reserva de contingencia del 10%** (**$1.441.600 COP**) para mitigar riesgos identificados, se establece un **Presupuesto Base (BAC) de $15.857.600 COP**. Adicionalmente, se contempla una **reserva de gestión del 5%** (**$792.880 COP**) para imprevistos no planificados, alcanzando un **Presupuesto Total del Proyecto de $16.650.480 COP**. La Curva S proyecta un gasto acumulado sigmoideo del 5% en el Mes 1, 15% en el Mes 2, 40% en el Mes 3, 70% en el Mes 4, 92% en el Mes 5 y 100% al cierre del Mes 6, reflejando un arranque controlado en planificación, aceleración durante los tres incrementos de construcción y estabilización en la fase final de pruebas.

* **Referencias de profundización:** `[[06b-Presupuesto-Curva-S]]` (secciones 2 y 3).

---

## 6. Planes de apoyo y control del proyecto (ISO/IEC/IEEE 16326:2009 — Cláusula 6.6)

### 6.1 Gestión de riesgos
La gestión de riesgos se ejecuta de forma continua mediante el proceso adaptado de ISO/IEC/IEEE 12207 y CMMI, registrando y monitoreando **seis riesgos prioritarios (`[RSG-01]` a `[RSG-06]`)** en GitHub Issues: pérdida o corrupción de documentos, acceso no autorizado, fallos en la integración del servicio OCR, retrasos en el cronograma de seis meses, fallos en copias de seguridad/restauración y defectos detectados en pruebas. Para todos ellos se definieron estrategias de mitigación preventiva y planes de contingencia con responsables asignados.

* **Referencias de profundización:** `[[05a-Introduccion-Gestion-Riesgos]]`, Issues `[RSG-01]` a `[RSG-06]` y vista *"Registro de Riesgos"* del Project.

### 6.2 Gestión de la calidad, verificación y validación
El aseguramiento de la calidad se articula como proceso estratégico transversal y se materializa en los procesos críticos de Diseño (07c), Implementación (07d) y Testing (07e). Se verifica el cumplimiento de criterios de aceptación en cada historia de usuario y se validan cuantitativamente los nueve requisitos no funcionales (RNF-01 a RNF-09), incluyendo tiempos de respuesta < 2 s, disponibilidad del 99,9%, MTBF ≥ 1.000 h, usabilidad SUS ≥ 75 (meta ≥ 80) y recuperación íntegra de respaldos ≥ 99%.

* **Referencias de profundización:** `[[03a-Mapa-Procesos-Caracterizacion]]`, `[[07a-Aplicacion-Normativa]]` y páginas `[[07c-Proceso-Diseno-Arquitectura]]`, `[[07d-Proceso-Implementacion]]` y `[[07e-Proceso-Testing]]`.

### 6.3 Gestión de la configuración y control de cambios
El control de versiones de código, documentación y líneas base se realiza centralizadamente en **GitHub**, vinculando cada artefacto mediante identificadores únicos (`[MOD-XX]`, `[RF-XX]`, `[RNF-XX]`, `[RSG-XX]`, `[ACT-XX]`) y flujos de revisión mediante *Pull Requests*. Cualquier modificación sobre la línea base de requisitos, alcance o cronograma requiere evaluación de impacto y aprobación formal del equipo antes de su ejecución.

* **Referencias de profundización:** `[[03a-Mapa-Procesos-Caracterizacion]]` (Proceso de Gestión de Configuración) y `[[04b-Declaracion-Alcance]]`.

### 6.4 Medición, seguimiento y control
El seguimiento del avance físico y técnico se realiza mediante los tableros de **GitHub Projects** (vistas *Roadmap*, *Registro de Requisitos*, *Registro de Riesgos* y *Plan de Medición*), comparando el avance real de hitos e Issues cerrados frente a las duraciones PERT y la distribución planeada en la Curva S.

* **Referencias de profundización:** `[[03a-Mapa-Procesos-Caracterizacion]]` (Proceso de Medición y Seguimiento) y `[[06b-Presupuesto-Curva-S]]`.

---

## 7. Declaración explícita de brechas respecto a ISO/IEC/IEEE 16326:2009

En cumplimiento del rigor normativo exigido, el equipo declara explícitamente que las siguientes secciones y planes subsidiarios contemplados en la estructura completa de **ISO/IEC/IEEE 16326:2009** **no se encuentran cubiertos** en la presente Entrega 1 (constituyendo brechas identificadas respecto al estándar completo):

| Sección / Apartado ISO/IEC/IEEE 16326:2009 | Estado en el proyecto | Declaración y justificación de la brecha |
|---|---|---|
| **Plan de Gestión de Adquisiciones (*Acquisition Management Plan* — Cláusula 6.6.4)** | **Brecha declarada (No cubierto)** | El proyecto no contempla compras reales de hardware, licenciamiento comercial ni subcontratación de proveedores externos en esta etapa, por lo que no se elaboró un plan de adquisiciones ni criterios de selección de proveedores. |
| **Plan de Capacitación y Entrenamiento (*Training Plan* — Cláusula 6.6.6)** | **Brecha declarada (No cubierto)** | Si bien se contempla la entrega de manuales técnicos y de usuario (`[ACT-07]`), no se ha diseñado un programa formal de capacitación, cronograma de sesiones ni evaluación de competencias para los usuarios finales de la organización cliente. |
| **Plan de Transición, Despliegue Operativo y Retiro (*Transition and Disposal Plan* — Cláusula 6.6.7 / 6.7)** | **Brecha declarada (No cubierto)** | Debido a que el alcance excluye la migración masiva de archivos históricos reales y el soporte/operación post-entrega, no se documentaron procedimientos de puesta en producción en infraestructura real, migración de datos heredados ni retiro del sistema. |
| **Gestión del Valor Ganado detallada (*Earned Value Management — EVM*, métricas CPI/SPI en ejecución — Cláusula 6.6.2)** | **Brecha parcial (Solo línea base)** | Se definió la línea base de costos (BAC y Curva S), pero al encontrarse el proyecto en fase de planificación (Entrega 1), aún no se registran mediciones reales de costo actual (AC), valor ganado (EV) ni índices de desempeño (CPI/SPI). |
| **Plan de Seguridad Física y Continuidad del Negocio (*Disaster Recovery Plan* operativo — Cláusula 6.6)** | **Brecha parcial** | Aunque se especificó el módulo de copias de seguridad y recuperación (`[MOD-06]`) y controles de acceso lógico, no existe un plan organizacional de recuperación ante desastres físicos ni acuerdos de nivel de servicio (SLA) con proveedores de nube. |
