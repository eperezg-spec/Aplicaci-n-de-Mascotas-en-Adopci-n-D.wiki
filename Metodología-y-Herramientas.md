## **Metodología Implementada para el Proyecto PetMatch**

Para el desarrollo de este proyecto se implememtará la metodología ágil **SCRUM**, un marco de trabajo que permite gestionar proyectos de software de manera flexible, iterativa e incremental. SCRUM se basa en la colaboración constante entre los miembros del equipo, la definición de roles claros y la planificación en ciclos cortos llamados sprints, que facilitan la entrega continua de valor al usuario final. Lo que resulta especialmente adecuado para este proyecto ya que nos permite priorizar funcionalidades clave según las necesidades reales de los refugios y de los adoptantes. Esta elección facilita la adaptación a cambios en los requerimientos, prioriza la entrega continua de valor y mantiene una comunicación constante entre los miembros del equipo,
asegurando que cada incremento del sistema cumpla con las expectativas de los usuarios finales. 

Este enfoque ágil garantiza que el proyecto evolucione de manera ordenada, minimizando riesgos y maximizando el valor entregado en cada iteración, además de fomentar la transparencia y la retroalimentación constante

## **Roles del Equipo Scrum**
Los roles asignados para su realización son:

## **Roles del Equipo**

| Rol | Responsable |
|---|---|
| **Product Owner (PO)** | Eduard Camilo Bonilla Cardenas |
| **Scrum Master (SM)** | Elizabeth Pérez González |
| **Development Team** | Elizabeth Pérez González y Eduard Camilo Bonilla Cardenas |

Adicionalmente se contará con la asesoría y revisión periódica del docente Giovanny Alexander Briceño Riveros, el cual nos proporcionara paulatinamente feedback para la construcción óptima de la app.

## **Eventos**
**Sprints:** los Ciclos de trabajo serán en promedio de 10 días máximo 14 (2 semanas) cada uno. Se planificarán 4 sprints en total. Cada sprint producirá un incremento funcional de la aplicación y mínimo se deben completar de 2 a 4 historias de usuario (HU).

**Daily Scrum:** Se realizarán reuniones breves cada 2 días de 15 minutos acorde a la disponibilidad del equipo para sincronizar actividades. Cada miembro debe responder las siguientes preguntas:
¿Qué se hizo desde la última reunión?
¿Qué se hará hasta la próxima?
¿Existen bloqueos o impedimentos?

**Spring Planning:** Esta reunión se realizará al inicio de cada sprint con el fin de planificar las actividades/tareas del Sprint Backlog a completar durante la duración de ese sprint. 

**Sprint Review:** Esta reunión se realizará al final de cada sprint, como máximo durará 2 horas, donde se dejará todo listo para en clase demostrarle el incremento al mentor y stakeholders (nuestros compañeros) para obtener feedback.

**Sprint Retrospective:** Esta reunión interna se realizará después del review dado por el mentor y los stakeholders para identificar mejoras en el proceso y acciones de ajuste, durarán en promedio 1hora y 30 minutos. Se responderán preguntas como ¿Qué salió bien? y ¿Qué podemos mejorar?.

## **Plan de Sprints Detallado**

### **SPRINT 1: Configuración inicial y entidades base**
**Objetivo:** Establecer la base del sistema con las entidades principales

**Backlog del Sprint:**
- Configuración inicial del proyecto con Spring Boot
- Diseño del modelo de datos para Mascota, Refugio, DueñoRefugio y Cliente
- Configuración de la base de datos H2 para desarrollo
- Implementación de repositorios JPA
- Desarrollo de servicios básicos para CRUD básicos
- Endpoints REST iniciales para cada entidad
- Configuración de ambiente de desarrollo colaborativo

**Entregable:** API funcional con operaciones CRUD básicas para Mascota, Refugio, DueñoRefugio y Cliente.


### **SPRINT 2: Relaciones y búsquedas - filtrado por localidad**
**Objetivo:** Implementar relaciones entre entidades y búsquedas por localidad

**Backlog del Sprint:**
- Establecer relaciones JPA entre entidades (Mascota-Refugio y Refugio-DueñoRefugio)
- Desarrollo de endpoints para búsqueda de mascotas por localidad
- Implementación de filtros por tipo de mascota (perro/gato)
- Integración de datos de prueba
- Validaciones de datos en backend

**Entregable:** Sistema de búsqueda y filtrado de mascotas por localidad y tipo, con relaciones correctamente establecidas.

### **SPRINT 3: Gestión de campañas y contacto**
**Objetivo:** Implementar sistema de campañas de adopción y funcionalidades de contacto

**Backlog del Sprint:**
- Creación de entidad Campaña con relaciones
- Endpoints para gestión completa de campañas de adopción (CRUD)
- Mejora de endpoints de refugio para información de contacto
- Sistema de consulta de información de contacto de refugios
- Validaciones avanzadas en backend

**Entregable:** Sistema completo de gestión de campañas de adopción e información de contacto de refugios.





### **SPRINT 4: Optimización y preparación para producción**
**Objetivo:** Refinamiento final y preparación para despliegue

**Backlog del Sprint:**
- Optimización de consultas JPA y rendimiento
- Pruebas integrales de la aplicación (unitarias, integración, rendimiento)
- Documentación completa de API con Swagger UI
link de referencia: https://www.youtube.com/watch?v=SdsaZ-t1QwA
- Configuración de base de datos PostgreSQL para producción
- Configuración de variables de entorno y perfiles Spring
link de referencia: https://docs.spring.io/spring-boot/reference/features/profiles.html
- Preparación de scripts de despliegue
-- Documentación técnica y de usuario

**Entregable:** Aplicación optimizada y documentada, lista para producción

## **Herramientas y Tecnologías de Apoyo**

### **Stack Tecnológico Principal**

- **Backend:** Spring Boot (Framework Java para desarrollo de APIs REST)
- **Frontend Móvil:** Flutter (Framework para desarrollo multiplataforma iOS/Android)
- **Base de Datos:** H2 (Desarrollo) y PostgreSQL (Producción)
- **Entorno de Desarrollo:** IntelliJ IDEA

### **Herramientas de Soporte**

- **Control de Versiones:** Git con GitHub
-  **Comunicación:** presencial en la Universidad, Virtual por Google Meet
- **Documentación:** Wiki de GitHub
- **Google Drive** - Almacenamiento de documentación


### **Justificación Tecnológica**

La selección de **Spring Boot** para el backend garantiza estabilidad, escalabilidad y un amplio soporte comunitario, ideal para manejar la lógica de negocio de PetMatch. **Flutter** como solución frontend permite desarrollar una aplicación móvil nativa para ambas plataformas (iOS y Android) desde un único código base, optimizando recursos y tiempo de desarrollo.

Para la gestión de datos, **PostgreSQL** ofrece la confiabilidad necesaria para manejar información crítica del proceso de adopción, mientras que **H2** facilita las etapas iniciales de desarrollo y pruebas. Este stack tecnológico, combinado con la metodología SCRUM, proporciona una base sólida para el desarrollo exitoso de PetMatch, balanceando eficiencia, mantenibilidad y escalabilidad.
