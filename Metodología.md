**Metodología Scrum **
La metodología que se empleara para la elaboración del proyecto es la metodología scrum. Scrum es un marco de trabajo ágil para el desarrollo de productos complejos, caracterizado por su enfoque iterativo e incremental. Para el proyecto PetMatch, se adoptará Scrum para garantizar una entrega continua de valor, adaptación a cambios y máxima transparencia en el progreso del desarrollo.

**Roles que se manejan en el Equipo Scrum:**

* **Product Owner (PO):** Representante de los stakeholders y refugios. Define el Product Backlog y prioriza las funcionalidades.

* **Scrum Master (SM):** Facilita el proceso Scrum, elimina impedimentos y asegura que el equipo siga las prácticas ágiles.

* **Equipo de Desarrollo:** Grupo multidisciplinario (desarrolladores móviles, backend, QA) encargado de entregar incrementos funcionales al final de cada sprint.

En nuestro caso ambos tomamos el rol de desarrolladores como se planteo en el inicio del proyecto.

**Artefactos y Eventos Clave:**

**Sprints:** Ciclos de trabajo de 10 días.

**Daily Scrum: **Reuniones diarias de 15 minutos para sincronizar actividades.

**Sprint Planning:** Planificación de tareas al inicio de cada sprint.

**Sprint Review:** Demostración del incremento al final del sprint.

**Sprint Retrospective:** Reflexión interna para mejorar el proceso

**2. Plan de Sprints **
**Sprint 0 (Preparatorio) - 5 días**
**Objetivo: **Configuración inicial del entorno y definición de alcance.
**Actividades:**

* Definición de arquitectura (Frontend: Flutter, Backend: REST API, BD: PostgreSQL).

* Configuración de repositorios Git y herramientas de CI/CD.

* Creación del Product Backlog.

* Diseño de wireframes y prototipos de baja fidelidad.

**Entregables:**

* Repositorios configurados con estructura base.

* Documentación de arquitectura y decisiones técnicas.

* Product Backlog priorizado y plan de sprints.

Sprint 1 - 10 días
Objetivo: Construir la base del sistema: autenticación, gestión de refugios y CRUD básico de mascotas.
Requerimientos:

RQ-1: Sistema de autenticación (registro e inicio de sesión para refugios y usuarios).

RQ-2: Roles (Usuario, Refugio, Admin).

RQ-3: CRUD de refugios (solo admin y refugios autenticados).

RQ-4: CRUD básico de mascotas (nombre, especie, foto, refugio).

RQ-5: API REST básica con endpoints para mascotas y refugios.

Entregables:

API con endpoints de autenticación y gestión de refugios/mascotas.

App móvil con pantallas de login, registro y listado básico de mascotas.

Base de datos con tablas: Usuario, Refugio, Mascota.

Release v0.1.0 (MVP básico).

Sprint 2 - 10 días
Objetivo: Implementar búsqueda, filtros y perfiles detallados de mascotas.
Requerimientos:

RQ-6: Búsqueda de mascotas por nombre, especie o raza.

RQ-7: Filtros avanzados (edad, tamaño, sexo, ubicación).

RQ-8: Vista detallada de mascota (galería de fotos, vacunas, descripción).

RQ-9: Integración de mapas para ubicación de refugios.

RQ-10: Gestión de vacunas (añadir/editar por refugio).

Entregables:

Funcionalidad de búsqueda y filtros en app móvil.

Pantalla de perfil detallado de mascota con galería.

Integración con API de mapas (Google Maps).

Release v0.2.0.

Sprint 3 - 10 días
Objetivo: Funcionalidades de interacción y gestión de adopciones.
Requerimientos:

RQ-11: Sistema de solicitudes de adopción (usuarios → refugios).

RQ-12: Panel de control para refugios (ver solicitudes, cambiar estado de mascota).

RQ-13: Notificaciones push para actualizaciones de solicitudes.

RQ-14: Historial de mascotas vistas y favoritos por usuario.

Entregables:

Flujo completo de solicitud de adopción.

Panel de admin para refugios.

Sistema de notificaciones push configurado.

Release v0.3.0.

Sprint 4 - 10 días
Objetivo: Refinamiento, seguridad y preparación para producción.
Requerimientos:

RQ-15: Validación y sanitización de datos en backend.

RQ-16: Pruebas de carga y optimización de consultas.

RQ-17: Documentación de API (Swagger/OpenAPI).

RQ-18: Pruebas de usabilidad con usuarios reales.

Entregables:

API documentada y optimizada.

App estable en versión beta.

Reporte de pruebas de usabilidad.

Release candidate v1.0.0.

3. Herramientas y Prácticas Adicionales
Gestión de Proyecto: Jira o Trello para seguimiento de backlog y tareas.

Control de Versiones: Git con flujo GitFlow.

CI/CD: Pipelines automáticos para testing y despliegue en entornos staging/producción.

Comunicación: Slack para comunicación async y Daily Scrums via Google Meet.

Documentación: Confluence o Wiki para documentación técnica y de usuario.

4. Métricas de Seguimiento
Velocidad del equipo: Puntos de historia completados por sprint.

Burndown chart: Seguimiento de trabajo restante en el sprint.

Defect density: Número de bugs reportados por funcionalidad.

Satisfacción del usuario: Feedback cualitativo tras cada Sprint Review.

