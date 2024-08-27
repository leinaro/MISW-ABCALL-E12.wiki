# Capacidad

En esta sección se describe la capacidad del equipo para llevar a cabo el proyecto. Se detalla el tiempo disponible por semana, la duración del proyecto en semanas, el número de desarrolladores y las tareas transversales que forman parte del proceso de desarrollo.

**Equipo:** | 12 - Tears of the devs
-- | --
**Nº Horas por Semana** | 12 horas. Donde 3 y 4 horas son para actividades de aprendizaje y  que no  hacen parte del proyecto.
**Nº Semanas** |8
**Nº de Desarrolladores** | 4
**Tareas transversales al proyecto** | Refinamiento de historias, planning, scrum activities


# Estimación Historia de Usuario Base 

## Historia de Usuario Base

En esta sección se presenta la historia de usuario principal para el proyecto, incluyendo una descripción de la funcionalidad que se debe implementar y la estimación de esfuerzo en términos de puntos de historia de usuario y horas.
Esta historia fue escogida por el equipo para basar las estimaciones de las demas tareas.

ID | ABCALL-9
-- | --
Titulo | [WEB] Registro de Incidentes Multicanal
Descripción | Como cliente de ABCall, quiero poder registrar incidentes a través de varios canales (web, móvil, correo, telefónico), para asegurar que mis clientes puedan reportar problemas por el medio que prefieran. 
Puntos de historia de usuario | 5
Sumatoria de Horas | 8,25

## Actividades

Aquí se desglosan las actividades necesarias para completar la historia de usuario base, junto con una estimación de las horas requeridas para cada tarea.

**ID** | **Descripción** | **Estimación de Horas**  
-- | -- | --
1 | [Back] Crear modelo incidencias | 0,25
2 | [Back] Crear vista para POST | 0,5
3 | [Back] Pruebas unitarias back | 1
4 | [Back] Crear servicio | 0,5
5 | [Back] Crear mensaje error en back | 0,5
6 | [Back] Testear pipeline | 0,25
7 | [Front] Crear componente incidencia crear | 1
8 | [Front] Crear modelo incidencia | 0,5
9 | [Front] Crear HTML del incidencia | 1,5
10 | [Front] Crear CSS del incidencia | 0,25
11 | [Front] Pruebas unitarias front | 2


# Velocidad del Equipo

## Detalle de Velocidad del Sprint Equipo

En esta sección se detalla la velocidad del equipo para un sprint específico, incluyendo las horas asignadas y la velocidad total alcanzada.


| Equipo |  Tears of the devs | ****
| -- | -- | --
| Nº Horas por Semana || 7,2
| Nº Semanas || 2
| Nº de Desarrolladores || 4
| Tareas transversales al proyecto | scrum master | 6
| | refinamiento - reunion product owner | 6
| | daily | 6  
| Total Horas Asignadas para el Sprint || 39,6
| **Velocidad del Sprint** || **24**

## Fórmula de Velocidad

La velocidad del sprint se calcula utilizando la siguiente fórmula:

`Velocdad = Total Horas Asignadas para el Sprint / (Horas_HUBase / PHU_HUBase)`

**Donde:**
- **Total Horas Asignadas para el Sprint:** La cantidad total de horas asignadas para el sprint.
- **Horas_HUBase:** La cantidad de horas estimadas para la historia de usuario base.
- **PHU_HUBase:** Los puntos de historia de usuario asignados a la historia de usuario base.

## Explicación

La capacidad del equipo se basa en un total de 12 horas semanales, de las cuales 3 a 4 horas están dedicadas a actividades no directamente relacionadas con el desarrollo del proyecto. El equipo trabaja durante 8 semanas con un total de 4 desarrolladores. Las tareas transversales, como el refinamiento de historias y las actividades de Scrum, también se consideran en la planificación del sprint.

Para la historia de usuario base, se ha estimado un total de 8,25 horas. Las actividades desglosadas incluyen tanto tareas de backend como de frontend, con un enfoque en la implementación, pruebas y diseño de la funcionalidad de registro de incidentes multicanal.

La velocidad del equipo para el sprint actual se calcula utilizando la fórmula mencionada, lo que permite estimar el número de historias de usuario que el equipo puede completar en función de las horas asignadas y las horas estimadas por historia de usuario.


## Conclusión

**La velocidad del equipo para el sprint actual es de 24 puntos. Este valor se ha obtenido aplicando la fórmula de velocidad, que toma en cuenta las horas asignadas al sprint y las horas estimadas por historia de usuario. Una velocidad de 24 puntos sugiere que el equipo tiene la capacidad de completar una cantidad significativa de trabajo en el sprint. Esta métrica es útil para planificar futuros sprints, permitiendo ajustes en la carga de trabajo y mejorando la precisión en la estimación de la capacidad del equipo. Un seguimiento continuo de esta velocidad ayudará a ajustar las expectativas y optimizar la gestión del proyecto a medida que avanza.**

**Las 8 semanas de trabajo planeadas equivalen a 4 sprints, donde realizaremos 96 puntos de historia de usuario.**


## Historias estimadas

Para los 96 puntos de historias, estimamos y priorizamos las historias en Jira https://uniandes-team-12-abcall.atlassian.net/jira/software/projects/ABCALL/boards/1/backlog

<img width="913" alt="Screenshot 2024-08-27 at 10 13 07 PM" src="https://github.com/user-attachments/assets/a7b4ba8d-0dd5-480f-9aba-0413fcded17d">


