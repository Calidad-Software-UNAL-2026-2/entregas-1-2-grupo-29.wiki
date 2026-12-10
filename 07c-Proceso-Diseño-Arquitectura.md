# Paso 7c — Caracterización del Proceso: Diseño y Arquitectura del Sistema

## 1. Identificación del proceso

- **Nombre del proceso:** Diseño y arquitectura del sistema (correspondiente a los procesos *6.4.3 Architecture Definition* y *6.4.4 Design Definition* de ISO/IEC/IEEE 12207:2017, y *Technical Solution (TS)* de CMMI).
- **Relacionado con (de la tabla de selección de 07a):** Calidad (`RNF-01`, `RNF-02`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`) / Riesgos (`RSG-01`, `RSG-02`, `RSG-03`, `RSG-05`) / Ruta crítica (`[ACT-03]`).
- **Justificación de la selección:** Es el habilitador técnico central de Paperless. Una decisión arquitectónica deficiente en el esquema SQL, el control de permisos, la integración con el motor OCR o la estrategia de copias de seguridad genera defectos estructurales que comprometen la disponibilidad (99,9%), el rendimiento (< 2 s) y la integridad documental, además de provocar retrabajo severo en los tres incrementos posteriores de la ruta crítica.

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.4.3.1 Purpose (Architecture Definition):** *"The purpose of the Architecture Definition process is to generate system architecture alternatives, to select one or more alternative(s) that frame stakeholder concerns and meet system requirements, and to express this in a set of consistent views."* | **Se aplica completa** | Permite definir y documentar una arquitectura web modular (vista lógica, de datos y despliegue) que responda a las preocupaciones de seguridad, rendimiento (< 2 s) y disponibilidad (99,9%) de Paperless. |
| **6.4.3.3 b) Develop architecture viewpoints:** *"Select, adapt, or develop viewpoints and model kinds based on stakeholder concerns."* | **Se aplica completa** | Se seleccionan vistas arquitectónicas esenciales (diagrama de componentes, diagrama entidad-relación SQL y diagrama de despliegue) para representar los 6 módulos del sistema y sus integraciones. |
| **6.4.4.3 b) Establish design characteristics and design enablers related to each system element:** *"Define and document the design characteristics for each system element. Identify and document design enablers, such as patterns, interfaces, and architectural mechanisms."* | **Se aplica completa** | Se especifican los mecanismos técnicos habilitadores: indexación de texto completo en SQL para búsquedas rápidas, control de acceso basado en roles (RBAC), cifrado en tránsito/reposo, adaptador desacoplado para el motor OCR y respaldo programado con verificación hash. |
| **6.4.3.3 d) Assess architecture candidates:** *"Assess each candidate architecture against stakeholder concerns, architecture requirements, and trade-off criteria."* | **Se aplica parcialmente** | Dado el alcance académico y las restricciones tecnológicas predefinidas (frameworks web modernos, base de datos SQL y motor OCR externo), se evalúan alternativas únicamente para la estrategia de almacenamiento de archivos y copias de seguridad. |

---

## 3. Caracterización según CMMI

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **TS SG 1 Select Product Component Solutions:** *"Product or product component solutions are selected from alternative solutions."* | **Se aplica parcialmente** | Se evalúan y seleccionan componentes técnicos compatibles con el stack definido (motor OCR externo, gestor SQL y mecanismo de respaldo), documentando los criterios de selección técnica. |
| **TS SP 2.1 Design the Product or Product Component:** *"Develop a design for the product or product component."* | **Se aplica completa** | Se elabora el diseño detallado de la base de datos relacional (tablas de documentos, metadatos, categorías, usuarios, roles, auditoría y copias de seguridad) y de la arquitectura modular de Paperless. |
| **TS SP 2.2 Establish a Technical Data Package:** *"Establish and maintain a technical data package."* | **Se aplica completa** | Todos los artefactos de diseño (diagramas arquitectónicos, modelo entidad-relación y contratos de interfaz) se consolidan y versionan en el repositorio y la Wiki del proyecto como paquete técnico de referencia. |
| **TS SP 2.3 Design Interfaces Using Criteria:** *"Design product component interfaces using established criteria."* | **Se aplica completa** | Se definen explícitamente los formatos de intercambio (JSON/REST y parámetros de archivo) entre el núcleo de Paperless, el motor OCR externo, el servicio de autenticación y el módulo de copias de seguridad, mitigando el riesgo `RSG-03`. |
| **GG 2 / GP 2.6 Manage Configurations:** *"Place designated work products of the process under appropriate levels of control."* | **Se aplica completa** | Los diagramas y especificaciones de diseño se gestionan bajo control de versiones en GitHub para garantizar trazabilidad antes de iniciar cada incremento de implementación. |

---

## 4. Narrativa de implementación consolidada

Durante la ejecución de la actividad crítica `[ACT-03]` (*Diseño arquitectónico, base de datos SQL y seguridad*, con duración esperada de 20 días hábiles), el equipo líder de arquitectura aplica el proceso **6.4.3 (Architecture Definition)** y **6.4.4 (Design Definition)** de ISO/IEC/IEEE 12207:2017 junto con el área **Technical Solution (TS)** de CMMI para transformar la línea base de requisitos en un diseño verificable.

Por ejemplo, para resolver simultáneamente el requisito de rendimiento de búsqueda en menos de 2 segundos (`RNF-07`), la seguridad contra accesos no autorizados (`RSG-02`) y la integración con el motor OCR (`RSG-03`), el equipo selecciona vistas arquitectónicas clave (**6.4.3.3 b**) y define los mecanismos habilitadores (**6.4.4.3 b**) y soluciones de componentes (**TS SG 1**). En el diseño detallado (**TS SP 2.1**), se modela una base de datos SQL con índices invertidos sobre los campos de metadatos y texto extraído, se diseña un middleware de autorización basado en roles (RBAC) con registro inmutable en la tabla de auditoría, y se especifica una interfaz desacoplada mediante contratos JSON (**TS SP 2.3**) para comunicarse con el motor OCR y el servicio de copias de seguridad verificadas mediante sumas de comprobación SHA-256. Finalmente, todos estos modelos se integran en el paquete de datos técnicos (**TS SP 2.2**) y quedan versionados en GitHub (**GP 2.6**), habilitando sin ambigüedades el inicio del Incremento 1 (`[ACT-04]`).
