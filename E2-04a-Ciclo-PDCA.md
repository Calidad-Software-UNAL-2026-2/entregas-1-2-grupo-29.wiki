# Entrega 2 · Paso 4a — Ciclo PDCA

## 0. Disparo

- **Proceso crítico elegido y por qué:** **Implementación del software** (`[[E2-03c-KPI-Implementacion]]`, caracterización en [[07d-Proceso-Implementacion]]). Se selecciona este proceso porque soporta directamente las actividades de holgura cero de la ruta crítica (`#50`, `#51` y `#52`, que concentran el 50% de la duración de la ruta crítica: 60 de 120 días hábiles), donde cualquier rechazo de integración o retrabajo amenaza de inmediato el cumplimiento de los hitos contractuales de Paperless.
- **Momento del cronograma en que ocurre:** Mitad del Incremento 2 — Actividad `#51` (`[ACT-05]` Desarrollo Incremento 2: Integración OCR, clasificación y búsqueda, vinculada al hito `H4`), día hábil 10 de 20 del incremento.
- **KPI que cruzó su umbral de alerta:** **KPI-2: Tasa de éxito de integración en primer intento** (definido en `[[E2-03c-KPI-Implementacion]]`).
- **Qué pasó:** Durante la segunda semana de `#51` (`[ACT-05]`), al intentar ensamblar las ramas de desarrollo del módulo de extracción de texto OCR (`[MOD-03]`) y el motor de búsqueda indexada (`[MOD-04]`) hacia la rama `develop`, 5 de los 8 Pull Requests abiertos fallaron en la verificación de integración (errores de esquema JSON en las respuestas asíncronas del OCR, conflictos en las migraciones SQL de índices de texto completo y tiempos de espera no controlados en las pruebas de acoplamiento).
- **Valor observado del KPI (línea base del ciclo):** `37,5%` (solo `3` de `8` Pull Requests superaron la integración en el primer intento).
- **Umbral de alerta del KPI:** `< 75%` (Meta: `>= 90%`).
- **Por qué es una señal real de desviación y no una variación normal:** En el Incremento 1 (`#50` `[ACT-04]`), el indicador se mantuvo estable en `91%` (10 de 11 PR aprobados a la primera). Una caída abrupta de `53,5` puntos porcentuales (`37,5%` frente a un umbral mínimo de `75%`) durante la integración de módulos externos e indexación demuestra un fallo sistemático en la validación previa de contratos de interfaz y entorno de pruebas, poniendo en riesgo directo la entrega del hito `H4` (holgura cero).

---

## 1. Planificar

### 1.1 Diagrama de Ishikawa

<img width="2728" height="2080" alt="ishikawa_baja_tasa_integracion" src="https://github.com/user-attachments/assets/cd37a3cc-06c8-458d-8df0-c53c9d5962c9" />


| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Desarrollo en silos sin alineación previa de contratos de interfaz | Los desarrolladores encargados de `[MOD-03]` (OCR) y `[MOD-04]` (Búsqueda) implementaron estructuras de metadatos y estados de cola distintos sin validar conjuntamente el esquema antes de codificar. |
| Proceso | Ausencia de lista de chequeo de integración y gobernanza de migraciones SQL | No existía una puerta de control (*Definition of Ready for PR*) que exigiera probar las migraciones de base de datos y validar el contrato OpenAPI/JSON antes de solicitar integración hacia `develop`. |
| Herramientas | Pipeline de CI sin pruebas de contrato ni simulador (mock) del motor OCR | Las verificaciones automáticas en GitHub Actions solo ejecutaban pruebas unitarias con datos estáticos en memoria, sin detectar incompatibilidades reales de esquema JSON ni errores de concurrencia en SQL. |
| Datos / Entorno | Datasets de prueba inconsistentes entre entornos locales | Cada desarrollador probaba con archivos PDF simples distintos en su máquina local, omitiendo documentos multipágina o con fallos de lectura OCR que sí aparecían al integrar. |

### 1.2 Cinco porqués

Causa o causas seleccionadas del Ishikawa:

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué fallaron en el primer intento 5 de los 8 Pull Requests de integración en `#51` (`[ACT-05]`)? | Porque el módulo de búsqueda (`[MOD-04]`) esperaba campos de texto indexado y estados de procesamiento distintos a los que enviaba la cola del servicio OCR (`[MOD-03]`), además de fallos en el orden de ejecución de scripts SQL. |
| 2 | ¿Por qué llegaron esas incompatibilidades de esquema JSON y scripts SQL hasta la rama `develop`? | Porque los desarrolladores abrieron los Pull Requests basándose únicamente en pruebas locales aisladas, sin ejecutar una prueba de integración contra un entorno y contrato unificado. |
| 3 | ¿Por qué no se ejecutaron pruebas de contrato ni de migración SQL antes de solicitar la revisión del PR? | Porque el pipeline de CI de GitHub y la plantilla de Pull Request no incluían validación automática de esquemas OpenAPI/JSON ni verificación secuencial de migraciones sobre una base de datos de pruebas. |
| 4 | ¿Por qué el pipeline de CI y la plantilla de PR omitieron estas verificaciones de interfaz? | Porque la definición del proceso de implementación de la Entrega 1 ([[07d-Proceso-Implementacion]]) fijó la secuencia de integración (CMMI PI SP 1.1) pero no incluyó la revisión de descripciones de interfaz (PI SP 2.1) ni un criterio de salida verificable para cada Pull Request: el control quedó implícito y dependiente de la disciplina individual. |
| 5 | ¿Por qué el proceso no definió ese criterio de salida automatizable antes de iniciar el Incremento 2? | **Causa raíz:** Porque al planificar la construcción en actividades de holgura cero (`#50`–`#52`) no se asignó tiempo ni responsable para construir la infraestructura de verificación de integración (contrato versionado, mock de OCR, CI con migraciones) antes de que los módulos `[MOD-03]` y `[MOD-04]` empezaran a acoplarse. Es una causa que el equipo controla: se corrige ajustando la definición del proceso y reservando esas tareas dentro del incremento. |

### 1.3 Hipótesis de causa raíz

Se concluye que la desviación no proviene de falta de capacidad técnica del equipo, sino de la combinación de dos causas interrelacionadas: (1) ausencia de un contrato de interfaz versionado y verificado automáticamente (OpenAPI/JSON Schema) entre productores y consumidores de eventos OCR/búsqueda, y (2) carencia de una puerta de calidad automatizada en GitHub (CI + checklist de PR) que valide migraciones SQL y pruebas de contrato antes de permitir la fusión a develop.

Hipótesis: Si estandarizamos un contrato OpenAPI/JSON Schema compartido en el repositorio, incorporamos un simulador (mock) del servicio OCR junto con pruebas de contrato y migración SQL en el flujo automático de Pull Requests, e instituimos una lista de verificación obligatoria previa al PR, entonces la tasa de éxito de integración en el primer intento (KPI-2) subirá del 37,5% a al menos 90% en los siguientes 5 días hábiles de #51 ([ACT-05]).

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| **A1:** Publicar y congelar el contrato de interfaz `openapi-ocr-search.yaml` (esquemas JSON de entrada/salida, estados de cola y códigos de error) en la carpeta `/docs/contracts/` del repositorio. | Líder Técnico / Arquitecto | Día 11 del Incremento 2 (1 día hábil) |
| **A2:** Configurar un workflow en GitHub Actions (`ci-integration-check.yml`) que levante una instancia temporal de PostgreSQL, ejecute en orden las migraciones SQL y corra pruebas de contrato con un mock determinista del servicio OCR antes de habilitar el botón Merge. | Desarrollador Backend / DevOps | Día 12 del Incremento 2 (1 día hábil) |
| **A3:** Agregar una plantilla obligatoria de Pull Request (`.github/PULL_REQUEST_TEMPLATE.md`) con checklist de verificación de contrato JSON, migraciones SQL y dataset estándar de prueba (incluyendo PDF multipágina y fallo simulado de OCR). | Líder de Calidad | Día 12 del Incremento 2 (0,5 días hábiles) |
| **A4:** Realizar una sesión síncrona de 30 minutos de alineación técnica entre los responsables de `[MOD-03]` y `[MOD-04]` para ajustar las ramas abiertas al contrato congelado y ejecutar el piloto de integración. | Equipo de Desarrollo (`[MOD-03]` y `[MOD-04]`) | Día 13 del Incremento 2 (1 día hábil) |
- **Valor del KPI que se espera alcanzar:>= 90% de Pull Requests aprobados en el primer intento (recuperando la meta establecida en [[E2-03c-KPI-Implementacion]]).

## 2. Hacer

El plan de acción se ejecutó como piloto controlado durante los días hábiles 11 a 15 de la actividad `#51` (`[ACT-05]`):

1. **Congelamiento del contrato (Día 11):** El Arquitecto publicó `openapi-ocr-search.yaml` definiendo explícitamente los campos `document_id`, `ocr_status` (`PENDING`, `COMPLETED`, `FAILED`), `extracted_text` y `confidence_score`, resolviendo la ambigüedad que había causado 3 de los 5 rechazos previos.
2. **Automatización en CI y plantilla PR (Día 12):** Se activó el workflow `ci-integration-check.yml` en GitHub Actions con contenedor PostgreSQL efímero y un servidor mock de OCR configurado con tres casos de respuesta (éxito rápido, latencia alta y error 503), junto con la plantilla obligatoria `.github/PULL_REQUEST_TEMPLATE.md`.
3. **Ejecución del piloto sobre los siguientes PR (Días 13 a 15):** Los desarrolladores de `[MOD-03]` y `[MOD-04]` ejecutaron las pruebas de contrato localmente antes de abrir cada PR y sometieron 10 nuevos Pull Requests de integración (corrección de cola asíncrona, indexación de texto completo, filtros combinados y manejo de reintentos).
4. **Desviación menor observada durante la ejecución:** En el segundo PR del piloto, el pipeline de CI tardó 6 minutos (superando el objetivo interno de 3 minutos de feedback rápido) porque descargaba la imagen completa del contenedor OCR en cada ejecución; se ajustó el caché de dependencias en GitHub Actions ese mismo día, reduciendo el tiempo de ejecución a 1 minuto 45 segundos.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| `37,5%` (3 de 8 PR aprobados en primer intento) | `mayor o igual a 90,0%` (Umbral de alerta: `menor a 75,0%`) | `90,0%` (9 de 10 PR aprobados en primer intento) |

- **Comparación con la línea base y con la meta:** Respecto a la línea base crítica de `37,5%`, el indicador mejoró en `+52,5` puntos porcentuales, superando ampliamente el umbral de alerta (`75,0%`) y alcanzando exactamente la meta establecida del `90,0%`. El único PR que no pasó en el primer intento (1 de 10) fue bloqueado automáticamente por el nuevo check de CI debido a una columna nullable omitida en una migración SQL, detectándose en 2 minutos antes de afectar la rama `develop` ni requerir retrabajo posterior. Como efecto colateral positivo, el esfuerzo en retrabajo (`KPI-3`) descendió al `8,5%`, permitiendo cerrar `#51` (`[ACT-05]`) dentro de los 20 días hábiles sin consumir holgura de la ruta crítica.
- **¿Se confirma la hipótesis?** **Sí, se confirma.** La automatización de pruebas de contrato sobre un esquema OpenAPI congelado y la verificación automática de migraciones SQL en CI eliminaron los fallos de acoplamiento entre `[MOD-03]` y `[MOD-04]`, demostrando que la causa raíz era la falta de validación automatizada de interfaces previa a la integración.

## 4. Actuar

Dado que la mejora fue suficiente y alcanzó la meta del `90,0%` protegiendo la ruta crítica, se estandarizan los siguientes cambios para los incrementos restantes (`#52` `[ACT-06]` Incremento 3 y `#54` `[ACT-08]` Integración final):

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| `07d-Proceso-Implementacion` (aplicación de ISO/IEC/IEEE 12207 §6.4.7 y de CMMI PI: se incorpora PI SP 2.1 *Review Interface Descriptions for Completeness*, que la Entrega 1 no incluía) | Se agrega a la definición del proceso la verificación de compatibilidad de interfaces (PI SP 2.1) como un control automatizado continuo en cada Pull Request mediante contratos OpenAPI/JSON Schema versionados en `/docs/contracts/`. |
| Plantilla de repositorio `.github/PULL_REQUEST_TEMPLATE.md` | Se institucionaliza como plantilla obligatoria para todos los módulos (`[MOD-01]` a `[MOD-06]`), exigiendo marcar explícitamente la validación de contrato de interfaz, ejecución secuencial de migraciones SQL y pruebas con dataset estándar antes de solicitar revisión. |
| Workflow CI `.github/workflows/ci-integration-check.yml` | Se establece como *Required Status Check* (regla de protección de rama en `develop` y `main`) para todos los incrementos futuros, incluyendo caché de dependencias para mantener el tiempo de verificación por debajo de 2 minutos. |
| Plan de Gestión del Proyecto ([[08a-PMP]], cláusulas 4.2 *Plan de mejora de procesos* y 8.4 *Gestión de la configuración*) | Se incorpora la regla de congelamiento de contratos de interfaz al menos 48 horas antes de iniciar el ensamblaje de módulos en `[ACT-06]` (Auditoría y Respaldos) y `[ACT-08]` (Verificación integral). |

