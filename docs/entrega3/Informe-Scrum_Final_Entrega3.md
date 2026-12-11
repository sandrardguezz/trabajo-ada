# Informe Scrum - Proyecto TurbineH (Entrega 3)

## 1. Introducción

Para el desarrollo de la tercera entrega del proyecto TurbineH hemos utilizado una organización basada en Scrum, dividiendo el trabajo en dos sprints.

El objetivo de trabajar de esta forma ha sido organizar las tareas entre todos los integrantes del equipo, repartir responsabilidades, realizar un seguimiento continuo del avance y gestionar de manera ordenada las dependencias entre los distintos artefactos técnicos y documentales.

Durante este proceso ha resultado fundamental priorizar los entregables obligatorios de la entrega (patrones de diseño, diagrama de clases UML actualizado, interfaz gráfica en Penpot y manual de usuario) frente a ampliaciones opcionales como la posible implementación con IA, así como controlar el estado de los documentos antes de incorporarlos al repositorio.

Para centralizar el trabajo y facilitar su seguimiento hemos utilizado el repositorio de GitHub junto con el tablero de GitHub Projects, donde se han almacenado los artefactos y se ha actualizado el estado de cada tarea.

---
## 2. Organización del equipo

Durante esta tercera entrega del proyecto se establecieron los siguientes roles principales:

- **Scrum Master**: Sergio Ruiz Navas
- **Product Owner**: Loretta Martín

Sergio Ruiz Navas, como Scrum Master, se ha encargado de facilitar la organización del equipo, resolver posibles bloqueos y realizar el seguimiento general del avance en el tablero.

Loretta Martín, como Product Owner, se ha encargado de revisar las prioridades, asegurar que las tareas responden a lo exigido en la entrega y validar la coherencia de los artefactos desarrollados.

El trabajo técnico y documental se distribuyó entre los siete miembros del equipo de la siguiente forma:

| **Área de trabajo** | **Responsable/s** |
| --- | --- |
| Selección y propuesta de los 2 primeros patrones de diseño | Loretta Martín |
| Selección y propuesta de los 2 patrones de diseño restantes | Adiel Rodríguez |
| Diagrama de clases UML con patrones de diseño | Loretta Martín y Adiel Rodríguez |
| Interfaz gráfica en Penpot (Bloque 1) | Sergio Ruiz Navas (con apoyo de Robert Marian Mustafa) |
| Interfaz gráfica en Penpot (Bloque 2) | Hugo Trujillo (con apoyo de Telesforo Romero) |
| Estructura base, redacción final y capturas del manual de usuario | Sandra Rodríguez |
| Documentación Scrum del Sprint 1 | Robert Marian Mustafa |
| Documentación Scrum del Sprint 2 | Telesforo Romero |

Aunque cada miembro tenía una responsabilidad principal, varios entregables dependían directamente del avance de otros compañeros. Por ello, la coordinación interna ha sido constante durante todo el desarrollo.

---
## 3. Sprint 1

### 3.1 Duración

- **Inicio**: 2 de diciembre de 2026
- **Fin**: 8 de diciembre de 2026

---

### 3.2 Objetivo del Sprint 1

El objetivo principal del Sprint 1 fue organizar y repartir los artefactos correspondientes a la tercera entrega del sistema TurbineH entre todos los integrantes del equipo, estableciendo una base sólida y arrancando el desarrollo de los primeros entregables.

Durante este sprint se buscaba avanzar en:

- La selección y justificación inicial de los patrones de diseño (de cara al nuevo diagrama de clases UML con un mínimo de 4 patrones incorporados).
- La definición de la estructura visual común y primeras pantallas de la interfaz gráfica en Penpot (Bloque 1 y Bloque 2).
- La preparación de la estructura base e índice de apartados del manual de usuario.
- La elaboración de la documentación Scrum del Sprint 1 (Planning, Review y Retrospective).

Respecto a la posible implementación del sistema con IA, al tratarse de un extra opcional, se acordó mantenerla en espera hasta finalizar todos los artefactos obligatorios.

---

### 3.3 Sprint Planning

Al comienzo del Sprint 1, el 2 de diciembre de 2026, se realizó la planificación inicial del trabajo.

Durante esta reunión se establecieron los roles de Scrum Master (Sergio Ruiz Navas) y Product Owner (Loretta Martín), se definieron las tareas prioritarias y estas se distribuyeron para trabajar en paralelo:

| **Tarea** | **Responsable** | **Apoyo** |
| --- | --- | --- |
| Selección inicial y propuesta de 2 patrones de diseño | Loretta Martín | Adiel Rodríguez |
| Selección inicial y propuesta de otros 2 patrones de diseño | Adiel Rodríguez | Loretta Martín |
| Estructura base en Penpot y primer borrador de pantallas (Bloque 1) | Sergio Ruiz Navas | Robert Marian Mustafa |
| Primer borrador de pantallas en Penpot (Bloque 2) | Hugo Trujillo | Telesforo Romero |
| Creación de la estructura, índice y textos base del manual de usuario | Sandra Rodríguez | Sergio y Hugo |
| Apoyo en Penpot (Bloque 2) y revisión inicial de casos de uso asociados | Telesforo Romero | Hugo Trujillo |
| Documentación Scrum del Sprint 1 + Apoyo en Penpot | Robert Marian Mustafa | Sergio Ruiz Navas |

Esta división permitió arrancar simultáneamente las distintas áreas de la entrega durante la primera semana, sabiendo que el Sprint 1 se centraría en las bases y los primeros borradores. En el caso de la interfaz gráfica, ambos bloques se iniciaron de forma paralela, quedando su cierre, la revisión completa de los casos de uso asociados y la unificación estética y de navegación global pendientes para completarlos en el **Sprint 2**.

---

### 3.4 Dependencias entre las tareas 

Durante la planificación y ejecución del Sprint 1 se tuvieron en cuenta las dependencias directas entre los artefactos de la entrega:

- **Patrones de diseño y Diagrama de clases UML**: El nuevo diagrama de clases UML no puede cerrarse de forma definitiva hasta acordar los 4 patrones de diseño y su encaje en la arquitectura de TurbineH.
- **Bloques de Penpot y Revisión estética**: Los dos bloques funcionales de Penpot (desarrollados en paralelo) debían compartir pautas visuales, tipografía y navegación desde el inicio para garantizar una unificación estética coherente en el siguiente sprint.
- **Interfaz gráfica (Penpot) y Manual de usuario**: El manual de usuario depende directamente de las pantallas y capturas definitivas de Penpot, por lo que en el Sprint 1 se planteó su estructura base dejando las capturas finales para el Sprint 2.

El flujo general de trabajo seguido fue:

**Bases comunes y primeros borradores** → **Selección de patrones y pantallas en Penpot** → **Diagrama de clases UML y cierre de pantallas** → **Manual de usuario completo con capturas**

---

### 3.5 Organización mediante GitHub

Para organizar el proyecto se continuó utilizando el repositorio de GitHub de las entregas anteriores junto con el tablero de GitHub Projects asociado a TurbineH.

El tablero permitió representar el estado de cada tarea del Sprint 1 y distinguir entre aquellas que estaban pendientes, en progreso y completadas.

GitHub también se utilizó para almacenar la documentación en formato Markdown, registrar los cambios realizados y mantener un espacio común accesible para todo el equipo.

---

### 3.6 Seguimiento del Sprint 1

Durante el Sprint 1 se realizaron tres puntos de seguimiento para comprobar la evolución del trabajo y coordinar las tareas dependientes entre los miembros del equipo.

#### Seguimiento 1 - Inicio del Sprint y planificación

En el primer seguimiento se realizó la planificación general del sprint. Se establecieron los roles de Scrum Master y Product Owner, se definieron los entregables prioritarios y se distribuyeron las tareas entre todos los miembros del equipo. 

También, se actualizaron las tarjetas correspondientes en el tablero de GitHub Projects y se acordó arrancar en paralelo la selección de patrones de diseño, los dos bloques de Penpot y el esquema del manual de usuario.

---

#### Seguimiento 2 - Puesta en común de diseño y patrones

Durante el segundo seguimiento se revisó el avance en las diferentes áreas. En el apartado de diseño se acordaron las pautas visuales y tipográficas comunes para mantener la coherencia entre el Bloque 1 y el Bloque 2 de Penpot, comenzando a estructurar los flujos principales de navegación.

De forma paralela, se puso en común la propuesta inicial de los dos primeros patrones de diseño adecuados para el sistema TurbineH.

---

#### Seguimiento 3 - Revisión de cierre del Sprint

En el seguimiento final se comprobó el estado de los artefactos desarrollados hasta el cierre del sprint (8 de diciembre de 2026). Se dio un avance sólido en los dos bloques de la interfaz gráfica en Penpot (completados aproximadamente al 50 %) y en la selección preliminar de los dos primeros patrones de diseño.

Además, se verificó que la estructura inicial del manual de usuario sobre las primeras pantallas estaba guardada en local, acordando posponer su subida definitiva al repositorio de GitHub hasta consolidar el borrador y disponer de más capturas. Se reorganizaron las tareas pendientes para trasladarlas al **Sprint 2**.

---

### 3.7 Gestión del cambio durante el Sprint 1

Durante el desarrollo del sprint no se produjeron cambios externos en los requisitos del sistema, pero sí fue necesario ajustar la organización y control de versiones de forma interna.

En primer lugar, dado que el manual de usuario depende directamente de las pantallas de Penpot y todavía se encontraba en su estructura base sobre las primeras vistas, se decidió mantenerlo en local y posponer su subida al repositorio hasta contar con una versión más completa.

En segundo lugar, al no completarse la propuesta de los 2 patrones de diseño restantes ni el nuevo diagrama de clases UML dentro del margen temporal del sprint, ambas tareas se reorganizaron para abordarse de forma prioritaria al inicio del Sprint 2 junto con la segunda mitad de las pantallas de Penpot y su unificación.

---

### 3.8 Estado final del Sprint 1

Al finalizar el Sprint 1, el 8 de diciembre de 2026, se habían completado los siguientes elementos:

- Selección y propuesta inicial de los 2 primeros patrones de diseño.
- Primera mitad (50 %) de la interfaz gráfica en Penpot de los 2 bloques.
- Estructura base e índice de apartados del manual de usuario.
- Documentación Scrum del Sprint 1.

Quedaron pendientes para el Sprint 2:

- Selección y justificación de los 2 patrones de diseño restantes.
- Elaboración del nuevo diagrama de clases UML con los patrones de diseño integrados.
- Segunda mitad de las pantallas de Penpot, revisión completa de los casos de uso asociados y unificación estética y de navegación global.
- Redacción final, incorporación de capturas definitivas y subida al repositorio del manual de usuario.

Por tanto, el objetivo del Sprint 1 se consideró alcanzado de forma parcial y satisfactoria, dejando establecida una base sólida para finalizar los entregables en el segundo sprint.

---

### 3.9 Valoración del Sprint 1

Entre los principales aspectos positivos del sprint a destacar, encontramos:

- El reparto de tareas en paralelo permitió avanzar simultáneamente en patrones de diseño, interfaz gráfica y estructura documental sin bloqueos graves.
- La definición temprana de una estética y tipografía comunes facilitó que los dos bloques de Penpot mantengan una línea visual coherente desde el inicio.
- El uso del tablero de GitHub Projects ayudó a visualizar el estado real de cada tarea y a coordinar los apoyos entre compañeros.

Las principales dificultades encontradas fueron:

- El margen de tiempo reducido obligó a centrar los esfuerzos en sentar las bases estructurales y avanzar la mitad del diseño, trasladando el cierre completo y la unificación de los artefactos al Sprint 2.
- La dependencia directa entre las pantallas de Penpot y el manual de usuario impidió cerrar y subir este último durante el Sprint 1 al requerir que los flujos visuales estuvieran más avanzados.

---
  

