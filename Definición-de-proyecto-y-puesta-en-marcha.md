Práctica 1 - Semana 1 

## Definición de la empresa

InforEX es una empresa especializada en el desarrollo de proyectos software para entidades públicas.

La universidad de Extremadura ha contratado a InforEX con el objetivo de renovar y mejorar la actual página web de la universidad, mejorando así la experiencia de los usuarios de la página. En la página actual se puede encontrar información para todo lo relacionado con la universidad, pero muchos usuarios se quejan de que la página puede resultar ligeramente laberíntica a la hora de buscar información específica, procedimientos, profesores determinados...

Por lo tanto, el proyecto se centrará en realizar un "lavado de cara" a la página actual, renovando el sistema de navegación y búsqueda, y facilitando algunos procedimientos como el de solicitud de becas y matriculaciones. 

## Definición del equipo de trabajo

| Rol | Miembro | Coste/Hora | Justificación del coste |
|:---:|:---|:---:|:---|
| **Product Owner** | Pedro Fernández Germán | 35 €/hora | Perfil estratégico responsable de maximizar el valor y definir el alcance. Evita desarrollos innecesarios. |
| **Tech Lead** | Gonzalo Aparicio Ortiz | 40 €/hora | Máximo responsable de la arquitectura y viabilidad tecnológica. Mitiga riesgos y deuda técnica a largo plazo. |
| **Scrum Master** | Lucas Méndez Fernández | 35 €/hora | Perfil centrado en la facilitación, protección del proceso y eliminación de bloqueos. |
| **DevOps / QA** | Pablo Márquez Hernández | 35 €/hora | Rol especializado en automatización y control de calidad. Su coste se justifica por el ahorro económico de detectar errores en fases tempranas. |
| **Developer** | Francisco Javier Borox González | 30 €/hora | Fuerza base de desarrollo. Dedicación intensiva a la escritura de código apoyándose en las directrices técnicas. |

## Planificación de capacidad.

Se ha planificado el desarrollo del proyecto bajo una metodología de Scrum, con sprints de una semana cada uno. Cada uno de los integrantes ha calculado las horas que puede dedicarle al proyecto cada día, teniendo en cuenta otros proyectos en los que participan y las horas que dedican al ocio y proyectos personales. 

| Miembro | Horas diarias | Horas por sprint | Horas totales (5 sprints) |
|:---:|:---|:---:|:---|
| Pedro Fernández | 2h | 10h | 50h|
| Gonzalo Aparicio | 1,5h | 7,5h | 37,5h|
| Lucas Méndez Fernández | 2,2h | 11h | 55h|
| Pablo Márquez | 2,5h | 12,5h | 62,5h|
| Francisco Javier Borox | 2,9h | 14,5h | 72,5h|

## Coste del proyecto.

Teniendo en cuenta las horas que cada integrante va a dedicar al proyecto y su tarifa, podemos definir un presupuesto aproximado de los costes del proyecto.

| Rol | Miembro | Horas totales | Tarifa horaria | Coste total |
|:---:|:---|:---:|:---|:---|
|Product owner | Pedro Fernández | 50h | 35€/h | 1.750€ |
|Tech lead | Gonzalo Aparicio | 37,5h | 40€/h | 1.500€ |
| Scrum master | Lucas Méndez Fernández | 55h | 35€/h | 1.925€ |
| DevOps / QA | Pablo Márquez | 62,5h | 35€/h | 2.188€ |
| Developer | Francisco Javier Borox | 72,5h | 30€/h | 2.170€ |

## Team charter.

Se han llegado a los siguientes acuerdos y decisiones en cuanto a la comunicación del grupo:
* Canal de comunicación síncrona: Reuniones presenciales y llamadas grupales de Discord.
* Canal de comunicación asíncrona: WhatsApp para la comunicación diaria entre integrantes del proyecto, con respuesta en menos de 24h, y Outlook para comunicaciones con agentes externos al grupo de desarrollo.
* Frecuencia y duración de reuniones: Una reunión a la semana de 9:30 a 11:30, pudiendo planear reuniones adicionales si fueran necesarias.
* Disponibilidad y procedimiento de ausencias: Cualquier ausencia debe ser justificada con un mínimo de 12 horas de antelación. Si un integrante no se comunicase con el resto del grupo en un lapso de 72 horas, se procederá a comunicarlo al profesor encargado. Si se volviera a repetir sin justificación, se expulsaría a dicha persona del grupo.
* Forma de tomar decisiones: Se plantearan las ideas al resto de integrantes y se tomará una decisión en consenso.
* Gestión de conflictos: Se priorizará aquello que la mayoría de integrantes consideren importante, pero las opiniones de los integrantes con más experiencia tendrán más peso que la de los integrantes con menos experiencia.
* Acuerdos de calidad: Una vez terminado el trabajo de una persona, esta lo presentará al resto de integrantes para comprobar su calidad.
* Señales de alerta y actuación asociada: En caso de que uno de los integrantes no pueda avanzar en su trabajo, y esto perjudique el avance de otro integrante, se avisará al grupo en un periodo de 24 horas para planificar una reunión en la que se solucionará el problema.

## Épicas, requisitos e historias de husuario.

markdown
| Épica | Nombre | US | h-p (est.) | Rango (h-p) | Objetivos | Descripción | Historias |
|---|---|:---:|:---:|:---:|---|---|---|
| `EP-01` | Simplificación de trámites | 4 | 19 | 14–24 | G-02, G-03, G-04 | Digitalización de los trámites académicos clave (matrícula, desmatriculación, becas con seguimiento de estado y descarga de documentos oficiales) en un flujo online guiado. | HU-01 a HU-04 |
| `EP-02` | Facilitación de navegación | 4 | 3,5 | 0–6 | G-02, G-03, G-06, G-08 | Navegación clara con menús, migas de pan y buscador global, más acceso a la información de asignaturas, eventos y servicio CAUX. | HU-05 a HU-08 |
| `EP-03` | Mejora de accesibilidad | 1 | 2 | 1–3 | G-04, G-05, G-06 | Cumplimiento de WCAG 2.1 AA en los formularios críticos, empezando por una solicitud ERASMUS accesible con seguimiento de fases. | HU-09 |
| `EP-04` | Cambio de diseño | 4 | 15,5 | 11–20 | G-02, G-03, G-04 | Nueva guía de estilo y rediseño estético, directorio de perfiles y apps de escritorio y móvil. | HU-10 a HU-13 |
| `EP-05` | Mejora de administración técnica | 4 | 32 (mín.) | 32+ | G-01, G-04, G-06, G-07, G-08 | Base técnica estable: autoguardado ante fallos, BD robusta con backups, alta disponibilidad (≥99,5 %) e integración con Outlook. | HU-14 a HU-17 |
| **Total** | | **17** | **72** | **58+** | | | |

Con esto podemos calcular la capacidad y el esfuerzo que se dispone y necesita el proyecto:

* Capacidad disponible: 277,5h  en conjunto de todos los miembros del equipo para los sprints planificados.
* Esfuerzo necesario: 72h+ repartidas en los cinco sprints planificados.

Esto significa que se dispone de alrededor de 205,5h para gestionar imprevistos, mejorar partes ya terminadas, realizar pruebas, y cualquier cosa que mejore el proyecto en su conjunto.

## Definition of Ready (DoR)

Una historia está preparada para entrar en un Sprint Backlog cuando:

* Tiene un identificador único y estable (`US-XXX`) y una épica asociada (`EP-XXX`).
* Está relacionada con al menos un objetivo del producto o del proyecto, con trazabilidad entre la necesidad, la historia y sus criterios de aceptación.
* Identifica al usuario o stakeholder y el valor esperado, con un alcance delimitado y sus principales exclusiones.
* Define criterios de aceptación claros, observables y verificables, incluyendo casos de error y casos límite cuando correspondan.
* Tiene prioridad MoSCoW justificada y una estimación consensuada en horas-persona.
* Identifica su grado de incertidumbre, sus dependencias y los requisitos predecesores necesarios.
* Recoge los requisitos no funcionales (usabilidad, accesibilidad, seguridad, privacidad) y las restricciones técnicas, organizativas y académicas aplicables.
* No tiene dudas abiertas que impidan comprenderla, estimarla o planificarla, y tiene documentados sus supuestos y riesgos conocidos.

La lista completa de comprobación se mantiene en `docs/quality/definition-of-ready.md`.

## Definition of Done (DoD)

Una historia está terminada cuando:

* La funcionalidad está implementada conforme a la historia de usuario, respetando la arquitectura y los principios del proyecto.
* Se han verificado todos sus criterios de aceptación, incluidos los casos de error y las situaciones límite.
* Se han ejecutado las pruebas necesarias, que cubren el comportamiento esperado y las condiciones de error importantes.
* El cambio está integrado en la rama o entorno acordado, compila y funciona correctamente, sin regresiones críticas conocidas.
* Se han comprobado los requisitos no funcionales aplicables: seguridad, privacidad, usabilidad, accesibilidad, dispositivos y rendimiento.
* La documentación técnica y de usuario está actualizada y se mantiene la trazabilidad necesidad → requisito → historia → implementación → pruebas → validación.
* El trabajo ha sido revisado según el proceso acordado por el equipo, cumple `constitution.md` y los problemas detectados están resueltos o aceptados.
* No queda ninguna incidencia ni defecto crítico o bloqueante abierto.

La lista completa de comprobación se mantiene en `docs/quality/definition-of-done.md`.



