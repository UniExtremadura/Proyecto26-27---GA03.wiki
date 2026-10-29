El presente informe detalla el proceso seguido por el equipo GA03 para trasladar la planificación del proyecto de renovación de la plataforma digital de la UNEX a Jira. El objetivo ha sido mantener la trazabilidad entre el catálogo de requisitos (épicas e historias de usuario del repositorio), la planificación temporal y de costes elaborada en ProjectLibre y el tablero ágil de Jira.

## 1. Configuración Inicial y Auditoría de la Planificación

Antes de volcar la planificación a la herramienta, el equipo revisó los artefactos de la práctica anterior para garantizar su coherencia:

**1. Revisión del catálogo y de las estimaciones.** Se comprobó que las 17 historias de usuario (US-01 a US-17) suman 72 horas-persona, que coinciden con los totales por épica publicados en la definición del proyecto (EP-01: 19 h, EP-02: 3,5 h, EP-03: 2 h, EP-04: 15,5 h, EP-05: 32 h). Como las especificaciones expresan las estimaciones en rangos, se utilizó el punto medio de cada rango.

**2. Revisión de la capacidad.** La capacidad del equipo es de 277,5 horas en los 5 sprints (55,5 h por sprint). A las 72 h de historias se añadieron 50 h de ceremonias (una reunión semanal de 2 h por persona, según el Team Charter), lo que da 122 h programadas (≈ 44 % de la capacidad) y un coste de 4.200 €, con 155,5 h de reserva para imprevistos y pruebas.

**3. Construcción de la planificación en ProjectLibre.** Se generaron dos modelos sobre el mismo calendario (del 19/10/2026 al 20/11/2026), recursos y dependencias: uno por sprints (IT-001 a IT-005) y otro por épicas (EP-01 a EP-05). Las tareas se configuraron con duración fijada de 5 días laborables (lunes a viernes), de modo que cada sprint ocupa exactamente una semana y la columna de Trabajo conserva el esfuerzo estimado. Se comprobó que ningún miembro supera su máximo semanal de dedicación (sin sobreasignación).

## 2. Proceso Seguido para el Volcado a Jira

El traslado se realizó en dos sesiones de trabajo, respetando el orden jerárquico de los requisitos y las dependencias identificadas en ProjectLibre.

### 2.1 Estructura creada en Jira

| Elemento | Cantidad | Descripción 
| --- | --- | --- |
Épicas | 5 | EP-01 a EP-05, con el objetivo de cada épica en la descripción
Historias de usuario | 17 | US-01 a US-17, con la historia en formato "Como… quiero… para…"
Subtareas | 69 | Desglose de cada historia, etiquetadas por tipo de trabajo
Sprints | 5 | SCRUM Sprint 1 a SCRUM Sprint 5 (una semana cada uno)
Enlaces de dependencia | 27 | Relaciones blocks / is blocked by entre historias

### 2.2 Fases

* **Fase 1 · Épicas y backlog de historias (21/10/2026).** Creación de las 5 épicas y las 17 historias, vinculando cada historia a su épica (campo Padre). Cada historia recoge la descripción del requisito tal y como figura en las especificaciones.
* **Fase 2 · Priorización, sprints y dependencias (21/10/2026).** Se asignó la prioridad de cada historia traduciendo la priorización MoSCoW a la escala de Jira, se encajó cada historia en su sprint según la planificación de ProjectLibre y se registraron las dependencias.
* **Fase 3 · Desglose en subtareas (28/10/2026).** Cada historia se descompuso en subtareas pequeñas, con título y descripción, y se etiquetaron con Análisis, Desarrollo o Test para distinguir el tipo de trabajo. Las subtareas heredan el sprint de su historia.

### 2.3 Traducción de la priorización MoSCoW

Prioridad en Jira | Equivalencia MoSCoW | Historias
--- | --- | ---
Highest | Must | US-01, US-02, US-03, US-05, US-14, US-15, US-16
High | Should | US-04, US-11
Medium | Should / Could | US-06, US-08
Low | Could | US-07, US-09, US-13, US-17
Lowest | Won't | US-10, US-12

### 2.4 Distribución en sprints

Sprint en Jira | Fechas | Historias
--- | --- | ---
SCRUM Sprint 1 | 19/10/26 – 23/10/26 | US-15, US-16, US-05
SCRUM Sprint 2 | 26/10/26 – 30/10/26 | US-14, US-04, US-06, US-07, US-08, US-11
SCRUM Sprint 3 | 02/11/26 – 06/11/26 | US-01, US-02, US-03
SCRUM Sprint 4 | 09/11/26 – 13/11/26 | US-09, US-13, US-17
SCRUM Sprint 5 | 16/11/26 – 20/11/26 | US-10, US-12

## 3. Asignación de Tareas al Equipo

### 3.1 Criterios de asignación

El equipo aplicó los siguientes criterios para repartir el trabajo:

**1. Rol y especialización.** Las historias de carácter técnico (base de datos, estabilidad, aplicaciones) se asignaron a los perfiles técnicos (Tech Lead y DevOps/QA); las historias de producto con más desarrollo de interfaz y trámites, al desarrollador; y el análisis de requisitos, el diseño de la experiencia de usuario y la validación al Product Owner.

**2. Capacidad real.** El reparto de horas respeta la dedicación diaria de cada miembro (2 h, 1,5 h, 2,2 h, 2,5 h y 2,9 h). El límite de máximo 2 tareas en progreso por persona del Team Charter se aplicará durante la ejecución de cada sprint.

**3. Dependencias.** Las historias sin predecesores (US-15, US-16, US-05) se concentran en el primer sprint, porque de ellas dependen casi todas las demás.

### 3.2 Un responsable por historia en Jira, reparto de horas en ProjectLibre

Jira permite un único responsable (assignee) por incidencia, mientras que en ProjectLibre varias personas colaboran en una misma historia con un reparto de horas. Por ello se utilizan dos niveles complementarios:

* **Jira:** el responsable de cada historia es la persona que responde de su cumplimiento y de su cierre.

* **ProjectLibre:** recoge el reparto de horas entre las personas que participan, sin duplicar esfuerzo ni coste (la suma de horas por historia coincide siempre con su estimación).

### 3.3 Responsable de cada historia en Jira

Miembro | Rol | Historias asignadas en Jira
--- | --- | ---
Francisco Javier Borox González | Developer | US-01, US-05, US-06, US-07, US-08, US-10, US-14 (6)
Lucas Méndez Fernández | Scrum Master | US-02, US-11, US-13, US-15 (4)
Gonzalo Aparicio Ortiz | Tech Lead | US-04, US-12, US-17 (3)
Pablo Márquez Hernández (cuenta Emprior EsMuishy) | DevOps / QA | US-03, US-09, US-16 (3)
Pedro Fernández Germán | Product Owner | Sin historias propias; redacta subtareas de análisis y diseño de US-02, US-03, US-09, US-10, US-12, US-13 y US-17

### 3.4 Carga prevista por persona (ProjectLibre)

Miembro | Máx. semanal | IT-001 | IT-002 | IT-003 | IT-004 | IT-005 | Total (h) | Coste (€)
--- | --- | --- | --- | --- | --- | --- | --- | ---
Pedro Fernández (PO) | 10 h | 2,5 | 3,5 | 3,0 | 3,0 | 3,0 | 15,0 | 525,00
Gonzalo Aparicio (TL) | 7,5 h | 7,0 | 4,0 | 4,0 | 5,0 | 4,0 | 24,0 | 960,00
Lucas Méndez (SM) | 11 h | 3,0 | 5,0 | 4,0 | 4,5 | 2,0 | 18,5 | 647,50
Pablo Márquez (DevOps/QA) | 12,5 h | 7,0 | 5,0 | 6,0 | 5,0 | 3,5 | 26,5 | 927,50
Francisco J. Borox (Dev) | 14,5 h | 7,0 | 6,0 | 10,0 | 9,0 | 6,0 | 38,0 | 1.140,00
TOTAL | 55,5 h | 26,5 | 23,5 | 27,0 | 26,5 | 18,5 | 122,0 | 4.200,00

### 3.5 Subtareas: tipos de trabajo

Cada historia se descompone en subtareas clasificadas con etiquetas, lo que permite repartir el trabajo por tipo dentro de una misma historia:

* **Análisis:** definición de requisitos, flujos y modelos de datos.

* **Desarrollo:** implementación de funcionalidades, interfaces y servicios.

* **Test:** pruebas funcionales, de carga, de usabilidad y de resiliencia

4. Trazabilidad ProjectLibre ↔ Jira

US | Clave Jira | Épica | Sprint | Prioridad | Responsable | Subtareas | Bloqueada por
-- | -- | -- | -- | -- | -- | -- | --
US-01 | SCRUM-24 | EP-01 | S3 | Highest | Francisco | 5 | US-05, US-14, US-15, US-16
US-02 | SCRUM-25 | EP-01 | S3 | Highest | Lucas | 3 | US-05, US-14, US-15, US-16
US-03 | SCRUM-26 | EP-01 | S3 | Highest | Pablo | 4 | US-04, US-14, US-15
US-04 | SCRUM-27 | EP-01 | S2 | High | Gonzalo | 3 | US-15
US-05 | SCRUM-10 | EP-02 | S1 | Highest | Francisco | 4 | —
US-06 | SCRUM-32 | EP-02 | S2 | Medium | Francisco | 5 | US-15
US-07 | SCRUM-33 | EP-02 | S2 | Low | Francisco | 6 | US-15
US-08 | SCRUM-28 | EP-02 | S2 | Medium | Francisco | 3 | US-05
US-09 | SCRUM-12 | EP-03 | S4 | Low | Pablo | 3 | US-03
US-10 | SCRUM-15 | EP-04 | S5 | Lowest | Francisco | 4 | US-05
US-11 | SCRUM-16 | EP-04 | S2 | High | Lucas | 4 | US-05, US-15
US-12 | SCRUM-17 | EP-04 | S5 | Lowest | Gonzalo | 4 | US-15, US-16
US-13 | SCRUM-18 | EP-04 | S4 | Low | Lucas | 5 | US-15, US-16
US-14 | SCRUM-20 | EP-05 | S2 | Highest | Francisco | 6 | US-15, US-16
US-15 | SCRUM-21 | EP-05 | S1 | Highest | Lucas | 3 | —
US-16 | SCRUM-22 | EP-05 | S1 | Highest | Pablo | 4 | —
US-17 | SCRUM-23 | EP-05 | S4 | Low | Gonzalo | 3 | US-15, US-16

## 5. Conclusiones y Análisis de Asignación

**1. Coherencia entre planificación y tablero.** La revisión del tablero confirma que las 5 épicas, las 17 historias, su distribución en 5 sprints y las 27 dependencias son las mismas que en ProjectLibre. Cada historia se puede rastrear desde el requisito hasta su clave de Jira y su sprint.

**2. Viabilidad del proyecto.** La carga programada (122 h, 4.200 €) usa un 44 % de la capacidad del equipo (277,5 h, 9.537,50 €) y deja 155,5 h de reserva. Todas las historias de prioridad Must quedan cerradas al final del sprint 3, de manera que los sprints 4 y 5 actúan como margen. El punto más ajustado es el Tech Lead en el sprint 1 (7 h de 7,5 h), porque concentra el trabajo técnico previo a las demás historias.

**3. Reparto acorde a los roles.** La carga de desarrollo se concentra en el Developer (38 h), seguido de DevOps/QA (26,5 h) y Tech Lead (24 h), mientras que el Product Owner y el Scrum Master dedican menos horas a desarrollo y más a análisis, diseño y gestión, como corresponde a sus roles.

**4. Limitación de Jira y solución adoptada.** El campo de responsable único de Jira no refleja el trabajo compartido entre varias personas. El equipo lo resuelve combinando un responsable por historia en Jira con el reparto de horas en ProjectLibre, sin duplicar horas ni costes.

**5. Lecciones aprendidas.** Definir las dependencias antes de repartir el trabajo evitó bloqueos en la secuencia de sprints; mantener la misma estructura en ProjectLibre y en Jira (épicas, historias, sprints) facilita comprobar la coherencia entre ambas herramientas; y descomponer las historias en subtareas etiquetadas por tipo hace más visible el trabajo de análisis y de pruebas, que de otro modo queda diluido en el desarrollo.
