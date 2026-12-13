# Paso 8.3 — Contrato

> **Nota académica.** Los datos de EL CLIENTE (razón social, NIT y representantes) son ficticios y se usan solo para este ejercicio de licitación. El contrato se alinea con el PMP (`[[08a-PMP]]`): los plazos, valores, riesgos y umbrales de calidad son los mismos que se declaran allí.

## CONTRATO DE PRESTACIÓN DE SERVICIOS DE DESARROLLO DE SOFTWARE N.º 029-2026
**PROYECTO: PLATAFORMA DE ARCHIVO DIGITAL "PAPERLESS"**

Entre los suscritos a saber:

1. **EL CONTRATANTE:** **Organización Cliente Paperless S.A.S.**, sociedad legalmente constituida en la República de Colombia, identificada con NIT 901.456.789-0, representada legalmente en este acto por el Director de la Organización y el Gerente de TI, quien en adelante se denominará **EL CLIENTE**.
2. **EL CONTRATISTA:** **Equipo de Ingeniería Grupo 29**, conformado por los ingenieros desarrolladores responsables del proyecto en el marco de Gestión de Calidad y Procesos de Software, representados para efectos técnicos y administrativos por el Líder de Proyecto, quien en adelante se denominará **EL PROVEEDOR**.

Ambas partes convienen celebrar el presente **Contrato de Desarrollo de Software a Precio Fijo con Entregas Incrementales**, el cual se regirá por las siguientes cláusulas:

---

### CLÁUSULA PRIMERA — OBJETO DEL CONTRATO
**EL PROVEEDOR** se obliga para con **EL CLIENTE** a realizar el análisis, diseño arquitectónico, desarrollo, verificación, validación y entrega de la **Plataforma de Archivo Digital Paperless**, una aplicación web centralizada orientada a la digitalización, reconocimiento óptico de caracteres (OCR), clasificación por metadatos, búsqueda avanzada, auditoría de trazabilidad y respaldo periódico de documentos institucionales, de conformidad estricta con la Línea Base de Requisitos (los issues `[RF-XX]` y `[RNF-XX]` del repositorio, `[[02e-Requisitos-Interfaz]]` y `[[04b-Declaracion-Alcance]]`) y el Plan de Gestión del Proyecto (`[[08a-PMP]]`).

---

### CLÁUSULA SEGUNDA — ALCANCE FUNCIONAL, TÉCNICO Y EXCLUSIONES
1. **Módulos incluidos:** El sistema comprenderá seis (6) módulos funcionales integrados y un componente transversal de seguridad y arquitectura:
   * **`[MOD-01]` Gestión de usuarios y permisos:** Autenticación segura, soporte para autenticación multifactor (MFA) y control de acceso basado en roles (RBAC).
   * **`[MOD-02]` Digitalización y carga de documentos:** Carga individual y por lotes de documentos digitales (PDF, imágenes escaneadas) con validación de integridad y formato.
   * **`[MOD-03]` Clasificación y organización documental:** Integración desacoplada con motor OCR externo para extracción de texto, indexación automática, asignación de categorías y gestión de metadatos.
   * **`[MOD-04]` Búsqueda y consulta de documentos:** Motor de consulta rápida por palabras clave, texto extraído y filtros avanzados por metadatos.
   * **`[MOD-05]` Auditoría y generación de reportes:** Registro inmutable de trazabilidad (creación, lectura, modificación y descarga) y exportación de reportes administrativos.
   * **`[MOD-06]` Copias de seguridad y recuperación:** Ejecución automatizada de respaldos periódicos cifrados con verificación de integridad (hash SHA-256) y módulo de restauración verificada.
2. **Exclusiones explícitas:** No hacen parte del alcance del presente contrato: (a) el desarrollo desde cero de motores OCR o sistemas gestores de bases de datos SQL; (b) la adquisición, instalación o mantenimiento de escáneres u otro hardware físico; (c) la digitalización física masiva de archivos históricos en papel existentes antes de la puesta en marcha; ni (d) el soporte operativo o mantenimiento evolutivo posterior a la firma del Acta de Entrega Final (`H6`).

---

### CLÁUSULA TERCERA — DURACIÓN, CRONOGRAMA E HITOS DE ENTREGA
El plazo total de ejecución del contrato será de **seis (6) meses calendario (24 semanas / 120 días hábiles)**, contados a partir del **4 de diciembre de 2026** y con fecha límite de entrega final el **4 de junio de 2027**, ejecutado bajo un ciclo de vida **iterativo e incremental** estructurado en seis (6) hitos verificables (`Milestones` de GitHub):

| Hito | Entregable Principal Verificable | Plazo / Fecha Límite | Criterio de Aceptación |
|---|---|---|---|
| **`H1`** | Línea base de planificación y especificación de requisitos (`[ACT-01]`, `[ACT-02]`) | Mes 1 (4 ene 2027) | Aprobación formal de los 24 RF, 9 RNF y alcance en GitHub. |
| **`H2`** | Arquitectura del sistema, modelo relacional SQL y contratos de interfaz (`[ACT-03]`) | Mes 2 (4 feb 2027) | Paquete técnico aprobado con diseño RBAC, cifrado e interfaz OCR. |
| **`H3`** | **Incremento 1:** Módulos `[MOD-01]` (Usuarios/MFA) y `[MOD-02]` (Carga) (`[ACT-04]`) | Mes 3 (4 mar 2027) | Pruebas funcionales y de control de acceso superadas sin defectos críticos. |
| **`H4`** | **Incremento 2:** Módulos `[MOD-03]` (OCR/Metadatos) y `[MOD-04]` (Búsqueda) (`[ACT-05]`) | Mes 4 (4 abr 2027) | Extracción OCR operativa y consultas ejecutadas en `< 2 segundos`. |
| **`H5`** | **Incremento 3:** Módulos `[MOD-05]` (Auditoría) y `[MOD-06]` (Backups) (`[ACT-06]`) | Mes 5 (4 may 2027) | Trazabilidad completa y restauración verificada `≥ 99%` de integridad. |
| **`H6`** | Verificación integral no funcional, manuales (`[ACT-07]`) y entrega final (`[ACT-08]`) | Mes 6 (4 jun 2027) | Cumplimiento integral de `RNF-01` a `RNF-09` y firma de Acta Final. |

---

### CLÁUSULA CUARTA — VALOR DEL CONTRATO Y FORMA DE PAGO
1. **Valor total:** El precio fijo del contrato es el Presupuesto Base (BAC) de **QUINCE MILLONES OCHOCIENTOS CINCUENTA Y SIETE MIL SEISCIENTOS PESOS M/CTE ($15.857.600 COP)**. A este precio se suma una reserva de gestión que solo se desembolsa mediante orden de cambio aprobada, por lo que el valor máximo del contrato asciende a **DIECISÉIS MILLONES SEISCIENTOS CINCUENTA MIL CUATROCIENTOS OCHENTA PESOS M/CTE ($16.650.480 COP)**, discriminados así:
   * Costo base de ingeniería y desarrollo (`576,64 horas` FPA a `$25.000 COP/hora`): **$14.416.000 COP**.
   * Reserva de contingencia (10%): **$1.441.600 COP** (conformando un Presupuesto Base BAC de **$15.857.600 COP**).
   * Reserva de gestión para cambios mayores aprobados (5% sobre el BAC): **$792.880 COP** (ejecutable únicamente previa orden de cambio escrita y aprobada por **EL CLIENTE**; no se paga si no se usa).
2. **Forma de pago condicionada a hitos (sobre el precio fijo):** El pago del Presupuesto Base (**$15.857.600 COP**) se efectuará contra la aprobación formal de cada hito en GitHub Projects, siguiendo la distribución de la Curva S:
* **Primer desembolso (5% — $792.880 COP):** A la firma del contrato y aprobación del Hito `H1`.
* **Segundo desembolso (10% — $1.585.760 COP):** A la aprobación del diseño arquitectónico en el Hito `H2`.
* **Tercer desembolso (25% — $3.964.400 COP):** A la entrega y aceptación del Incremento 1 (`H3`).
* **Cuarto desembolso (30% — $4.757.280 COP):** A la entrega y aceptación del Incremento 2 (`H4`).
* **Quinto desembolso (22% — $3.488.672 COP):** A la entrega y aceptación del Incremento 3 (`H5`).
* **Sexto desembolso (8% — $1.268.608 COP):** A la firma del Acta de Entrega Final y verificación no funcional (`H6`).

---

### CLÁUSULA QUINTA — ACUERDOS DE NIVEL DE SERVICIO Y GARANTÍAS DE CALIDAD (RNF)
**EL PROVEEDOR** garantiza que el software entregado cumplirá cuantitativamente los siguientes umbrales de calidad verificados durante el Hito `H6` (bajo procesos ISO/IEC/IEEE 12207 `6.4.9` y `6.4.11`):
1. **Rendimiento (`RNF-07`):** Tiempo de respuesta inferior a **2,0 segundos** en operaciones de búsqueda y consulta bajo carga concurrente normal.
2. **Disponibilidad y Confiabilidad (`RNF-08`):** Disponibilidad operativa mínima del **99,9%** y Tiempo Medio Entre Fallos (**MTBF ≥ 1.000 horas**).
3. **Integridad y Recuperación (`RNF-09`):** Capacidad de restauración íntegra de al menos el **99%** de los documentos, metadatos y registros de auditoría a partir de las copias de seguridad programadas (`[MOD-06]`).
4. **Usabilidad y Accesibilidad (`RNF-03`, `RNF-05`):** Puntuación mínima de **80 puntos** en la escala estándar de usabilidad **SUS** y conformidad con pautas **WCAG 2.1 nivel AA**.
5. **Garantía técnica post-entrega:** **EL PROVEEDOR** otorgará una garantía de **tres (3) meses** contados a partir del Hito `H6` para corregir sin costo adicional cualquier defecto de código imputable al desarrollo original, excluyendo fallos originados por modificaciones de terceros o caídas del servicio OCR externo.

---

### CLÁUSULA SEXTA — GESTIÓN DE RIESGOS COMPARTIDOS Y PENALIZACIONES
En concordancia con el Registro de Riesgos del proyecto (`[RSG-01]` a `[RSG-06]`), las partes pactan las siguientes responsabilidades y penalizaciones específicas:
1. **Penalización por mora en ruta crítica (`RSG-04`):** Si por causas imputables exclusivamente a **EL PROVEEDOR** se produce un retraso en cualquiera de las actividades de la ruta crítica (`[ACT-01]` a `[ACT-06]` y `[ACT-08]`) que supere los **5 días hábiles** respecto a la fecha límite del hito correspondiente, se aplicará una multa moratoria equivalente al **0,5% del valor del hito retrasado por cada día hábil adicional**, sin exceder el **10% del valor total del contrato**.
2. **Penalización por incumplimiento de integridad de respaldos o pérdida de datos (`RSG-01`, `RSG-05`):** Si durante las pruebas de aceptación del Hito `H5` o `H6` el módulo `[MOD-06]` no logra restaurar al menos el **99%** de los documentos de prueba o presenta corrupción de archivos, **EL PROVEEDOR** dispondrá de **10 días hábiles** sin costo para remediar la falla; de persistir el incumplimiento, se descontará el **15% del valor del Hito `H5`** y se retendrá el desembolso final hasta su subsanación.
3. **Eximente por indisponibilidad de servicios externos (`RSG-03`):** Dado que **Paperless** se integra con un motor OCR externo mediante contratos de interfaz desacoplados, **EL PROVEEDOR** no será penalizado por degradaciones de precisión o caídas imputables al proveedor del motor OCR externo, siempre que demuestre que el sistema maneja adecuadamente las excepciones, registra el evento en auditoría y permite reintentar el procesamiento sin pérdida del documento original.
4. **Vulnerabilidades críticas de seguridad (`RSG-02`):** Cualquier falla en el control de acceso basado en roles (RBAC) que permita el acceso no autorizado a documentos confidenciales durante las pruebas de seguridad impedirá la aprobación del hito correspondiente y obligará a su corrección inmediata antes de cualquier desembolso.

---

### CLÁUSULA SÉPTIMA — GESTIÓN DE CAMBIOS Y CONTROL DE CONFIGURACIÓN
Toda solicitud de modificación al alcance, requisitos funcionales (`RF-01` a `RF-24`) o requisitos no funcionales (`RNF-01` a `RNF-09`) deberá tramitarse formalmente mediante una **Solicitud de Cambio** registrada en GitHub Issues. **EL PROVEEDOR** evaluará su impacto en esfuerzo (horas FPA), cronograma (ruta crítica) y costo. Ningún cambio será ejecutado sin la aprobación escrita de ambas partes y, en caso de incrementar el alcance, se financiará con cargo a la **Reserva de Gestión ($792.880 COP)** o mediante otrosí contractual.

---

### CLÁUSULA OCTAVA — PROPIEDAD INTELECTUAL Y CONFIDENCIALIDAD
1. **Propiedad intelectual:** Una vez cancelado el valor total de cada hito, los derechos patrimoniales de autor sobre el código fuente, esquemas de base de datos, scripts y documentación técnica desarrollados específicamente para **Paperless** serán transferidos a **EL CLIENTE**, conservando **EL PROVEEDOR** los derechos morales de autoría y el derecho de uso académico/portafolio conforme a la legislación colombiana (Ley 23 de 1982). Los componentes de terceros y librerías de código abierto mantendrán sus respectivas licencias.
2. **Confidencialidad y protección de datos:** Las partes se obligan a mantener estricta reserva sobre la información técnica y documental intercambiada y a dar cumplimiento a la **Ley 1581 de 2012** (Régimen General de Protección de Datos Personales de Colombia) en el tratamiento de datos de usuarios y documentos almacenados.

---

### CLÁUSULA NOVENA — SOLUCIÓN DE CONTROVERSIAS Y TERMINACIÓN
1. **Solución directa:** Cualquier diferencia técnica o contractual derivada de la interpretación o ejecución de este contrato será resuelta en primera instancia mediante arreglo directo entre el Líder de Proyecto y el Gerente de TI de **EL CLIENTE** dentro de los **diez (10) días hábiles** siguientes a su notificación. De no lograrse acuerdo, se acudirá a conciliación ante un centro autorizado en Medellín, Antioquia.
2. **Causales de terminación:** El contrato podrá darse por terminado por mutuo acuerdo, por incumplimiento grave de las obligaciones de seguridad o confidencialidad, cuando las penalizaciones por mora superen el tope máximo del **10%** establecido en la Cláusula Sexta, o por mora de **EL CLIENTE** superior a sesenta (60) días en el pago de un desembolso. En caso de terminación anticipada se pagarán los hitos aceptados y las horas efectivamente trabajadas en el hito en curso.

---

### CLÁUSULA DÉCIMA — OBLIGACIONES DE EL CLIENTE
Para que **EL PROVEEDOR** pueda cumplir los plazos, **EL CLIENTE** se obliga a: (a) designar un representante con autoridad para aprobar requisitos y entregables; (b) entregar, a más tardar en el Hito `H1`, un conjunto representativo de documentos de prueba (sin datos reales sensibles) y el acceso al entorno donde correrá el servicio de autenticación institucional; (c) responder las consultas de **EL PROVEEDOR** y revisar cada entregable dentro de los **cinco (5) días hábiles** siguientes a su recepción; y (d) pagar cada desembolso dentro de los **diez (10) días hábiles** siguientes a la aprobación del hito. Cuando un incumplimiento de **EL CLIENTE** retrase una actividad de la ruta crítica, el plazo del hito afectado se amplía por los mismos días de retraso y no se aplica la multa de la Cláusula Sexta.

---

### CLÁUSULA DÉCIMA PRIMERA — PROCEDIMIENTO DE ACEPTACIÓN
1. **EL PROVEEDOR** notificará la entrega de cada hito mediante el cierre del milestone correspondiente en GitHub, adjuntando el informe de pruebas.
2. **EL CLIENTE** dispondrá de cinco (5) días hábiles para aceptar el entregable o presentar observaciones por escrito. Pasado ese plazo sin pronunciamiento, el entregable se entiende aceptado.
3. Las observaciones se clasifican por severidad: **crítica** (impide usar una función esencial o expone datos), **mayor** (afecta una función con alternativa) y **menor** (cosmética o de bajo impacto). Un entregable con defectos críticos no se acepta; con defectos mayores o menores se acepta con compromiso de corrección, sin afectar el pago del hito salvo lo previsto en la Cláusula Sexta.

---

### CLÁUSULA DÉCIMA SEGUNDA — NIVELES DE SERVICIO DURANTE LA GARANTÍA
Durante los tres (3) meses de garantía de la Cláusula Quinta, las partes acuerdan los siguientes tiempos, medidos desde el reporte del incidente por parte de **EL CLIENTE**:

| Severidad | Restablecimiento del servicio | Corrección definitiva |
|---|---|---|
| Crítica | Hasta **1 hora** | Hasta **24 horas** |
| Mayor | Hasta 1 día hábil | Hasta 5 días hábiles |
| Menor | No aplica | Hasta 10 días hábiles |

La disponibilidad del 99,9 % se mide mensualmente, excluyendo las ventanas de mantenimiento programado notificadas con 48 horas de antelación. El restablecimiento en una hora es coherente con el MTBF de 1.000 horas: con un tiempo medio de restauración de 1 hora, la disponibilidad esperada es 1.000 / (1.000 + 1) ≈ 99,9 %. Con 24 horas de restauración sería de solo ≈ 97,7 %, por lo que la corrección en 24 horas aplica a la solución definitiva del defecto y no a la restauración del servicio.

---

### CLÁUSULA DÉCIMA TERCERA — ESCENARIOS DE INCUMPLIMIENTO Y CAMBIO DE ALCANCE
Para evitar controversias, las partes acuerdan las siguientes consecuencias:

| Escenario | Consecuencia pactada |
|---|---|
| **EL PROVEEDOR** retrasa una actividad crítica por más de 5 días hábiles | Multa moratoria de la Cláusula Sexta, numeral 1. |
| **EL CLIENTE** demora la aprobación de un hito o la entrega de insumos | Se amplía el plazo por los días de demora; sin multa para **EL PROVEEDOR**. |
| **EL CLIENTE** solicita una funcionalidad nueva | Solicitud de Cambio (Cláusula Séptima): se estima en horas FPA, se cotiza a $25.000 COP/hora y se financia con la reserva de gestión u otrosí; el cronograma se ajusta de común acuerdo. |
| **EL CLIENTE** pide eliminar o reducir alcance | Se reajusta el precio del hito afectado en proporción a las horas FPA retiradas. |
| Falla del proveedor del motor OCR | Aplica el eximente de la Cláusula Sexta, numeral 3, siempre que se cumpla la condición allí descrita. |
| Pérdida de datos de prueba por falla de **EL PROVEEDOR** | Remediación en 10 días hábiles y descuento de la Cláusula Sexta, numeral 2. |
| Mora de **EL CLIENTE** en el pago por más de 30 días | **EL PROVEEDOR** puede suspender el trabajo hasta que se regularice el pago, sin penalización. |

---

### CLÁUSULA DÉCIMA CUARTA — SEGURIDAD DE LA INFORMACIÓN E INCIDENTES
**EL PROVEEDOR** aplicará cifrado, control de acceso por roles y autenticación multifactor, y notificará a **EL CLIENTE** cualquier incidente que comprometa datos personales o documentos dentro de las **setenta y dos (72) horas** siguientes a conocerlo, con la descripción del alcance, las medidas tomadas y las acciones recomendadas. Durante el desarrollo solo se usarán datos de prueba, nunca documentos reales del cliente, salvo autorización escrita.

---

### CLÁUSULA DÉCIMA QUINTA — FUERZA MAYOR Y LIMITACIÓN DE RESPONSABILIDAD
1. Ninguna parte responde por incumplimientos causados por fuerza mayor o caso fortuito debidamente acreditados; los plazos se suspenden mientras dure el evento y se reanudan al cesar.
2. Salvo dolo o culpa grave, la responsabilidad total de **EL PROVEEDOR** frente a **EL CLIENTE** se limita al valor efectivamente pagado bajo este contrato.

---

### FIRMAS DE ACEPTACIÓN

En constancia de lo anterior, se suscribe el presente documento en la ciudad de Medellín, Antioquia, a los cuatro (4) días del mes de diciembre de 2026.

| Por EL CLIENTE | Por EL PROVEEDOR |
|---|---|
| _______________________________ | _______________________________ |
| **Director de la Organización / Gerente de TI** | **Líder de Proyecto — Grupo 29** |
| Organización Cliente Paperless S.A.S. | Equipo de Ingeniería de Software |
