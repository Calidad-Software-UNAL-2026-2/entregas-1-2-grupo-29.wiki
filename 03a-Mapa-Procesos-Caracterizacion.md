# Paso 3 — Mapa de Procesos

## 1. Modelo de ciclo de vida seleccionado

Para el desarrollo de la Plataforma de Archivo Digital Paperless se selecciona un **modelo de ciclo de vida iterativo e incremental con enfoque ágil**.

El proyecto se desarrollará en incrementos durante un periodo estimado de seis meses, permitiendo construir y validar funcionalidades por etapas, recibir retroalimentación de los interesados y ajustar los requisitos cuando sea necesario.

Este modelo permite organizar el desarrollo de manera progresiva, evaluar los resultados de cada iteración y realizar ajustes cuando se identifiquen necesidades o problemas durante el proceso.

## 2. Clasificación de los procesos

Los procesos de Paperless se clasifican en estratégicos, de apoyo y clave o misionales, de acuerdo con su función dentro del proyecto y del ciclo de vida del software.

### 2.1 Procesos estratégicos

**Gestión y dirección del proyecto**

- **Justificación:** permite establecer los objetivos, alcance, planificación y seguimiento del proyecto.
- **Entradas:** modelo verbal, necesidades del negocio e interesados, alcance y restricciones.
- **Actividades:** definir objetivos, planificar iteraciones, asignar responsabilidades, revisar avances y gestionar cambios.
- **Salidas:** plan de gestión, cronograma, acuerdos de trabajo e informes de seguimiento.
- **Recursos:** equipo de desarrollo, GitHub Projects, GitHub Issues y documentación.

**Gestión de la calidad**

- **Justificación:** asegura que el producto cumpla los requisitos funcionales y no funcionales.
- **Entradas:** requisitos, criterios de aceptación, métricas y estándares.
- **Actividades:** definir criterios de calidad, revisar entregables, monitorear métricas y proponer mejoras.
- **Salidas:** plan de calidad, resultados de revisiones e informes.
- **Recursos:** equipo de calidad, herramientas de pruebas y repositorio GitHub.

### 2.2 Procesos de apoyo

**Gestión de riesgos**

- **Justificación:** identifica y controla riesgos que puedan afectar el desarrollo, la seguridad o la recuperación de documentos.
- **Entradas:** alcance, requisitos, planificación y posibles amenazas.
- **Actividades:** identificar riesgos, analizar probabilidad e impacto, asignar responsables y definir respuestas.
- **Salidas:** registro de riesgos, planes de respuesta y acciones de mitigación.
- **Recursos:** equipo del proyecto, matriz de riesgos y GitHub Issues.

**Gestión de configuración**

- **Justificación:** mantiene el control de versiones del código, documentos, requisitos y cambios.
- **Entradas:** código fuente, documentos, requisitos y entregables.
- **Actividades:** controlar versiones, gestionar ramas, revisar cambios y mantener trazabilidad.
- **Salidas:** repositorio controlado, historial de cambios y líneas base.
- **Recursos:** Git, GitHub y equipo de desarrollo.

**Gestión de infraestructura y herramientas**

- **Justificación:** proporciona los entornos y herramientas necesarios para desarrollar, integrar, probar y desplegar Paperless.
- **Entradas:** necesidades técnicas, arquitectura y requisitos de infraestructura.
- **Actividades:** configurar entornos, administrar herramientas y automatizar validaciones.
- **Salidas:** entornos configurados, herramientas disponibles y workflows.
- **Recursos:** GitHub Actions, entorno de desarrollo y herramientas de pruebas.

**Medición y seguimiento**

- **Justificación:** evalúa el avance y el cumplimiento de objetivos de esfuerzo, cronograma y calidad.
- **Entradas:** plan del proyecto, estimaciones, tareas y resultados de pruebas.
- **Actividades:** recopilar datos, comparar resultados con lo planificado y reportar desviaciones.
- **Salidas:** indicadores, informes de seguimiento y acciones correctivas.
- **Recursos:** GitHub Projects, registro de tareas y herramientas de análisis.

### 2.3 Procesos clave o misionales

**Análisis y gestión de requisitos**

- **Justificación:** identifica las necesidades de los interesados y define los requisitos de Paperless.
- **Entradas:** modelo verbal, necesidades del negocio, necesidades de los interesados y restricciones.
- **Actividades:** identificar actores, elicitar necesidades, definir requisitos funcionales y no funcionales y gestionar cambios.
- **Salidas:** registro de requisitos, criterios de aceptación y requisitos priorizados.
- **Recursos:** GitHub Issues, GitHub Projects y documentación.

**Diseño y arquitectura del sistema**

- **Justificación:** define la estructura de la plataforma y la interacción entre sus componentes.
- **Entradas:** requisitos aprobados, restricciones técnicas y necesidades de calidad.
- **Actividades:** diseñar componentes, definir interfaces, modelar datos y establecer decisiones arquitectónicas.
- **Salidas:** arquitectura, modelos de datos y especificaciones de interfaces.
- **Recursos:** equipo de desarrollo, herramientas de diagramación y documentación técnica.

**Implementación del software**

- **Justificación:** transforma los requisitos y diseños en funcionalidades ejecutables.
- **Entradas:** requisitos, diseños, arquitectura y tareas de desarrollo.
- **Actividades:** codificar funcionalidades, revisar código e integrar componentes.
- **Salidas:** código fuente, componentes implementados y versiones de desarrollo.
- **Recursos:** equipo de desarrollo, tecnologías seleccionadas, Git y GitHub.

**Integración y pruebas**

- **Justificación:** verifica que los componentes funcionen individualmente y en conjunto, y que cumplan los requisitos.
- **Entradas:** componentes implementados, requisitos, diseños y criterios de aceptación.
- **Actividades:** integrar componentes, ejecutar pruebas funcionales y no funcionales, registrar defectos y validar correcciones.
- **Salidas:** resultados de pruebas, defectos registrados y versiones validadas.
- **Recursos:** equipo de desarrollo y pruebas, herramientas de testing y GitHub Actions.

**Despliegue y transición**

- **Justificación:** permite entregar la plataforma en un entorno de uso y facilitar su adopción.
- **Entradas:** versión validada, documentación, configuración y plan de despliegue.
- **Actividades:** preparar el entorno, desplegar la solución, verificar su funcionamiento y orientar a los usuarios.
- **Salidas:** sistema desplegado, documentación de usuario y registro de entrega.
- **Recursos:** equipo técnico, infraestructura y usuarios representantes.

**Operación, mantenimiento y recuperación**

- **Justificación:** mantiene la plataforma operativa, corrige fallos y permite recuperar documentos ante incidentes.
- **Entradas:** sistema desplegado, reportes de incidentes, respaldos y solicitudes de mantenimiento.
- **Actividades:** monitorear el sistema, corregir errores, realizar respaldos, verificar su integridad y restaurar documentos.
- **Salidas:** sistema actualizado, incidentes resueltos, respaldos verificados y registros de recuperación.
- **Recursos:** administrador del sistema, equipo de TI, infraestructura de almacenamiento y herramientas de respaldo.

## 3. Mapa de procesos clave del ciclo de vida

El mapa de procesos generado automáticamente mediante el workflow `mapa-procesos-flujo-unico.yml` se encuentra en `docs/mapa-procesos.md`.

Este mapa representa la secuencia principal de requisitos, diseño, implementación y pruebas. Los procesos de despliegue, transición, operación y mantenimiento complementan el ciclo de vida y se documentan en esta página.

## 4. Relación entre los procesos y el modelo iterativo e incremental

Dentro de cada iteración se desarrolla una secuencia de análisis de requisitos, diseño, implementación e integración y pruebas. Los resultados obtenidos permiten validar el incremento y recibir retroalimentación.

Cuando se identifican errores, cambios o nuevas necesidades, se pueden ajustar los requisitos y las decisiones de diseño para iniciar una nueva iteración.

Una vez que los incrementos cumplen los criterios de aceptación y se encuentran preparados para su entrega, se realizan las actividades de despliegue y transición. Posteriormente, la operación y el mantenimiento permiten conservar el funcionamiento de Paperless y atender incidentes o necesidades de recuperación.

Los procesos estratégicos y de apoyo acompañan el ciclo de vida y proporcionan dirección, control, recursos y seguimiento durante el desarrollo.

## Diagrama del mapa de procesos

![Mapa de procesos](imagenes/mapa-procesos.png)
