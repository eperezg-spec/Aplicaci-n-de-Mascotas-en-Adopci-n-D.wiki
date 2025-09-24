**## Metodología implementada para el Proyecto PetMatch**
Para el desarrollo de la aplicación móvil PetMatch de nuestro proyecto, se adoptará la metodología ágil Scrum, ya que esta nos permitirá gestionar le proyecto de manera iterativa e incremental, también nos permite que se vayan haciendo avances frecuentes en las entregas que se van haciendo del mismo y adaptar los cambios que sean necesarios de forma constante. Por lo que este enfoque no solo facilita la colaboración constante entre los miembros del equipo, sino que también asegura que cada incremento del producto se alinee con las necesidades de los usuarios que la van a emplear y los refugios en donde se encuentran las mascotas.

Continuando con lo anterior, la metodología seleccionada también es ideal para el desarrollo de la aplicación por su flexibilidad, capacidad para priorizar funcionalidades clave y su énfasis en la mejora continua. 

**## Roles del Equipo Scrum **
Los roles asignados para su realización son: 

|**Rol**|**Encargado**|
|-|-|
|Product Owner (PO)| Eduard Camilo Bonilla Cardenas|
|Scrum Master (SM)| Elizabeth Pérez González|
|Equipo de Desarrollo| Elizabeth Pérez González y Eduard Camilo Bonilla Cardenas|

Adicionalmente se contará con la asesoría y revisión periódica del docente Giovanny Alexander Briceño Riveros, el cual nos proporcionara paulatinamente feedback para la construcción óptima de la app.

**## Eventos Scrum**
* ** Sprints:** Ciclos de trabajo de 10 días cada uno. Se planificarán 5 sprints en total. Cada sprint producirá un incremento funcional de la aplicación y mínimo se deben completar 2 historias de usuario (HU).

* **Sprint Planning:** Reunión que se realizará al inicio de cada sprint para definir el objetivo y seleccionar las tareas del Sprint Backlog a completar durante la duración de ese sprint.

* **Daily Scrum:** Reuniones breves que se realizarán cada 48 horas (es decir 2 días y acorde a la disponibilidad del equipo) con una duración máxima de 15 minutos. Cada miembro debe responder las siguientes preguntas:

     * ¿Qué se hizo desde la última reunión?

     *  ¿Qué se hará hasta la próxima?

     * ¿Existen bloqueos o impedimentos?

* **Sprint Review:** Al final de cada sprint, se demuestra el incremento al mentor y stakeholders para obtener feedback.

* **Sprint Retrospective:** Reunión interna después del review para identificar mejoras en el proceso y acciones de ajuste.

**## Plan de Sprints**
a continuación se describe los sprints y lo que se debe realizar en cada sprint

**## Sprint 1**
Se realiza la definición y planificación inicial del proyecto, incluyendo los requisitos y funcionalidades que se quiere que tenga. Se establecen aspectos como la arquitectura del sistema, se realiza la creación de las historias de usuario (HU), casos de uso (CU) y los requisitos (RQ) del proyecto, se realiza la configuración de herramientas de desarollo (Git, IntelliJ IDEA) y se elabora el Product Backlog priorizado y la planificación de los sprints. 

**## Sprint 2**
Construir la base del sistema: los clientes, los refugios y la gestión que se realiza para la adopción de los animales. Implementación de  HU 008 (Ingresar animal nuevo), HU 007 (Ingresar al dueño del refugio al sistema) y HU 008. Se implementan las clases de dominio (Mascota, Cliente, Dueño del Refugio) y conexión con la base de datos. Como entregables se esperan el API funcional con endpoints para animales, Dueños del refugio y clientes, Base de datos PostgreSQL con datos de prueba.

**## Sprint 3**
Implementar funcionalidades de selección de mascotas y modificación de datos de clientes, implementación de HU 006 (Selección de mascota), HU 002 (Modificación datos del cliente), mejora de la UI/UX para búsqueda y filtros de mascotas e integración de validaciones en el backend.

**## Sprint 4**
Gestionar la descarga y subida de los formularios de adopción, historias de usuario HU 003 Y HU 004, desarrollo del flujo de los formularios (Descarga, Llenado y Subida).

**## Sprint 5**
Revisión de formularios y preparación para su producción, realización de la HU 005 (Revisión del formulario), validación y depuración de los datos en el backend y pruebas de usabilidad y optimización.

**### Herramientas y Tecnologías Implementadas**
**Backend:** Spring Boot, un framework Java ampliamente utilizado y conocido, seleccionado por su robustez, facilidad de configuración y amplio soporte en la creación de APIs REST.

F**rontend:** Flutter (Dart) para desarrollo multiplataforma (iOS y Android).

**Base de Datos:** PostgreSQL para producción y pruebas.

**Entorno de Desarrollo:** IntelliJ IDEA como IDE principal.

**Control de Versiones: ** se realizara utilizando GitHub para el repositorio que se llevará de la app.

_**Justificación: **_La combinación de Spring Boot para el backend y Flutter para el frontend representa un stack moderno y eficiente para el desarrollo de PetMatch. Spring Boot, con su amplia adopción en la industria, garantiza estabilidad y facilidad de mantenimiento, mientras que Flutter permite una experiencia de usuario consistente y de alto rendimiento en ambas plataformas móviles. La elección de PostgreSQL asegura la confiabilidad en el manejo de datos críticos para el proceso de adopción, y el conjunto de herramientas de apoyo optimiza la colaboración y productividad del equipo.