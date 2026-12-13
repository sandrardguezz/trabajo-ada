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
  
## 4. Sprint 2

### 4.1 Duración

- **Inicio**: 9 de diciembre de 2026
- **Fin**: 14 de diciembre de 2026

---

### 4.2 Objetivo del Sprint 2

El objetivo principal del Sprint 2 fue finalizar el diseño de la aplicación TurbineH, continuando con el trabajo iniciado durante el primer sprint y completando los artefactos correspondientes a la tercera entrega.

Durante este sprint se buscaba completar:

- La selección y justificación de los cuatro patrones de diseño.
- La elaboración del nuevo diagrama de clases UML incorporando los patrones seleccionados sobre el diagrama realizado durante la segunda entrega.
- La finalización de los dos bloques de la interfaz gráfica en Penpot, así como la revisión de su coherencia visual y de navegación.
- La elaboración del PDF con las capturas de la interfaz gráfica y sus casos de uso asociados.
- El desarrollo del manual de usuario utilizando las pantallas definitivas de Penpot.
- La documentación Scrum del Sprint 2 y la elaboración del Informe Scrum final.
- La preparación de las diapositivas y el guion para la exposición del 15 de diciembre.

Al tratarse del último sprint del proyecto, también se buscaba mantener la coherencia entre los artefactos realizados durante esta entrega y los requisitos, casos de uso y diagramas desarrollados en las entregas anteriores.

Respecto a la posible implementación de la aplicación, se mantuvo la decisión tomada durante el Sprint 1 de priorizar los artefactos obligatorios frente a esta posible ampliación.

---

### 4.3 Sprint Planning

Al comienzo del Sprint 2, el 9 de diciembre, se revisaron las tareas realizadas durante el primer sprint y aquellas que todavía quedaban pendientes.

Se mantuvieron los roles de Scrum Master (Sergio Ruiz Navas) y Product Owner (Loretta Martín), así como la distribución de responsabilidades establecida al comienzo de la tercera entrega.

Las tareas correspondientes al Sprint 2 se distribuyeron de la siguiente manera:

| **Tarea** | **Responsable** | **Apoyo** |
| --- | --- | --- |
| Finalización de la selección y documentación de los patrones State y Observer | Loretta Martín | Adiel Rodríguez |
| Selección y documentación de los patrones Strategy y Singleton | Adiel Rodríguez | Loretta Martín |
| Elaboración del nuevo diagrama de clases UML con los cuatro patrones de diseño | Adiel Rodríguez y Loretta Martín | — |
| Finalización de la interfaz gráfica en Penpot (Bloque 1) | Sergio Ruiz Navas | Robert Marian Mustafa |
| Finalización de la interfaz gráfica en Penpot (Bloque 2) | Hugo Trujillo | Telesforo Romero |
| Revisión estética y coherencia de la interfaz gráfica | Sandra Rodríguez | Sergio y Hugo |
| Elaboración del PDF de la interfaz y casos de uso asociados | Responsables de Penpot | Resto del equipo |
| Redacción final e incorporación de capturas al manual de usuario | Sandra Rodríguez | Sergio y Hugo |
| Documentación Scrum del Sprint 2 | Telesforo Romero | — |
| Elaboración y unificación del Informe Scrum final | Robert Marian Mustafa y Telesforo Romero | — |
| Preparación de las diapositivas y el guion de la exposición | Sandra Rodríguez | Todo el equipo |
| Revisión general y preparación de la exposición | Todo el equipo | — |

Al disponer de una primera base de los diferentes artefactos, no fue necesario modificar de manera importante la organización del equipo. Cada integrante pudo continuar trabajando en la parte que tenía asignada durante el Sprint 1.

Debido al reducido margen de tiempo disponible, se estableció un cierre escalonado de los artefactos: los primeros días se centraron en los patrones de diseño, el diagrama UML y los bloques de Penpot, reservando los días 12 y 13 de diciembre para completar el manual de usuario con las capturas definitivas, avanzar en la documentación y realizar la revisión conjunta de coherencia.

El 14 de diciembre se cerró el Sprint 2, elaborando el guion final, unificando el Informe Scrum final y realizando la preparación y el ensayo de la exposición de cara a la presentación del 15 de diciembre.

---

### 4.4 Dependencias entre las tareas

Durante la planificación y ejecución del Sprint 2 se continuaron teniendo en cuenta las dependencias existentes entre los diferentes artefactos de la entrega:

- **Patrones de diseño y Diagrama de clases UML**: Loretta y Adiel debían completar la selección y justificación de los cuatro patrones de diseño antes de poder finalizar el nuevo diagrama de clases. De esta manera, se evitaba tener que modificar el diagrama a medida que se decidían nuevos patrones.

- **Bloques de Penpot y Revisión estética**: Sergio y Hugo continuaron desarrollando sus respectivos bloques de la interfaz gráfica de manera paralela, con el apoyo de Robert y Telesforo. Ambos bloques debían mantener la nomenclatura, navegación y estética establecidas durante el primer sprint para representar una misma aplicación.

- **Interfaz gráfica y Manual de usuario**: Sandra necesitaba disponer de las pantallas definitivas de Penpot para poder incorporar las capturas y explicar correctamente los pasos necesarios para realizar las diferentes operaciones del sistema.

- **Artefactos técnicos y Preparación de la exposición**: Los responsables de cada artefacto debían facilitar a Sandra la información necesaria para elaborar las diapositivas y el guion, incluyendo las principales decisiones tomadas durante el desarrollo y las imágenes o diagramas correspondientes.

- **Documentación de los sprints e Informe Scrum final**: Robert y Telesforo debían coordinar la elaboración de sus respectivos apartados para que el informe final mantuviera una misma estructura y recogiera el trabajo realizado durante los dos sprints.

El flujo general de trabajo seguido fue:

**Finalización de los patrones de diseño** → **Nuevo diagrama de clases UML** → **Revisión del diagrama y preparación de su explicación**

De manera paralela:

**Finalización de los dos bloques de Penpot** → **Revisión global de la interfaz** → **Capturas definitivas y manual de usuario**

Finalmente, el trabajo realizado en ambas partes serviría como base para la preparación de la exposición y el cierre de la tercera entrega.

---

### 4.5 Organización mediante GitHub

Durante el Sprint 2 se continuó utilizando el repositorio de GitHub empleado durante las entregas anteriores.

El objetivo era mantener organizado el trabajo de los diferentes integrantes, conocer el estado de las tareas y disponer de un espacio común donde almacenar los artefactos realizados.

Durante este sprint se incorporaron al repositorio la documentación de los cuatro patrones de diseño, el nuevo diagrama UML de clases, los dos bloques de Penpot, el PDF con las capturas y casos de uso asociados, el manual de usuario y la documentación Scrum completa de la tercera entrega.

También se utilizó el tablero de GitHub Projects junto con el grupo de WhatsApp para la comunicación diaria, compartir borradores previos y coordinar revisiones rápidas antes de subir las versiones definitivas al repositorio. Aunque este flujo agilizó las revisiones entre compañeros, fue necesario estar atentos para mantener el tablero y el repositorio siempre sincronizados con los avances compartidos por el grupo.

---

### 4.6 Seguimiento del Sprint 2

Durante el Sprint 2 se distinguen tres puntos principales de seguimiento, en los que se revisó el avance de las tareas y se fueron coordinando los diferentes artefactos necesarios para el cierre de la entrega.

#### Seguimiento 1 - Inicio del Sprint y planificación

Al comienzo del Sprint 2 se revisó el estado en el que habían quedado las tareas durante el primer sprint.

En ese momento se disponía de una primera propuesta de dos patrones de diseño, aproximadamente la mitad de las pantallas de ambos bloques de Penpot y una estructura inicial del manual de usuario.

Se decidió mantener el reparto de responsabilidades establecido anteriormente, permitiendo que cada integrante continuara con el trabajo que tenía asignado.

Loretta y Adiel continuarían con los patrones de diseño y el nuevo diagrama de clases UML, mientras que Sergio y Hugo finalizarían sus respectivos bloques de Penpot con el apoyo de Robert y Telesforo.

Por su parte, Sandra continuaría trabajando en el manual de usuario y en la preparación de la exposición, mientras Robert avanzaba en el Informe Scrum final y Telesforo se encargaba de la documentación correspondiente al segundo sprint.

También se mantuvo la prioridad sobre los artefactos obligatorios, dejando la posible implementación de la aplicación como una tarea opcional.

---

#### Seguimiento 2 - Finalización de patrones de diseño y Penpot

Durante este segundo seguimiento se produjeron los principales avances técnicos del Sprint 2.

El 10 de diciembre, Hugo comunicó al resto del equipo que Sergio y él habían terminado el diseño de los dos bloques de Penpot.

Sergio incorporó al repositorio el archivo correspondiente a la interfaz y compartió material de la interfaz gráfica con el equipo para facilitar su revisión.

Respecto a los patrones de diseño, Loretta había terminado la documentación de State y Observer, mientras que Adiel completó la documentación de Strategy y Singleton.

Los cuatro patrones seleccionados fueron los siguientes:

| **Patrón de diseño** | **Aplicación en TurbineH** | **Responsable** |
| --- | --- | --- |
| State | Gestión del comportamiento de las suscripciones según su estado | Loretta Martín |
| Observer | Notificación de los cambios de estado de las facturas | Loretta Martín |
| Strategy | Gestión de los diferentes canales de comunicación | Adiel Rodríguez |
| Singleton | Centralización de la configuración global del sistema | Adiel Rodríguez |

Una vez definidos los cuatro patrones, Adiel y Loretta elaboraron una versión del nuevo diagrama UML de clases incorporándolos sobre el diagrama realizado durante la segunda entrega.

El diagrama se compartió con el resto del equipo para facilitar su revisión y comprobar la coherencia entre los patrones seleccionados y el diseño de la aplicación.

De esta manera, se avanzó en las dos principales áreas técnicas de la entrega, lo que permitió continuar con el manual de usuario y la preparación de la exposición.

---

#### Seguimiento 3 - Revisión de cierre del Sprint y preparación de la exposición

Una vez compartidos los principales avances técnicos, el trabajo comenzó a centrarse en la revisión de los artefactos y la preparación de la exposición.

Sandra comenzó a organizar el contenido disponible para elaborar las diapositivas y el guion.

Durante este proceso se detectó que el tamaño del nuevo diagrama de clases UML podía dificultar su visualización durante la presentación, debido al aumento del número de clases e interfaces que supone la incorporación de los cuatro patrones de diseño.

Para facilitar su explicación, se propuso mostrar primero el diagrama completo y posteriormente representar cada patrón de diseño por separado, de forma que se pudieran explicar mejor las modificaciones realizadas sobre el diagrama anterior.

Sandra también solicitó información adicional a Sergio y Hugo sobre las pantallas y funcionalidades de sus respectivos bloques de Penpot, necesaria para completar el manual de usuario.

Por otro lado, teniendo en cuenta las indicaciones del profesor durante la exposición de la segunda entrega, se decidió ampliar la explicación de la organización del equipo mediante Scrum.

Para ello, Sandra solicitó a Robert y Telesforo un resumen detallado de sus respectivos sprints, independiente del Informe Scrum final, en el que se explicara el trabajo realizado por cada integrante, la organización del equipo y las decisiones tomadas durante el desarrollo.

Entre el 12 y 14 de diciembre se completó el manual de usuario con las capturas definitivas de Penpot y se realizó una revisión conjunta de todos los artefactos para verificar su coherencia global. Finalmente, el 14 de diciembre se cerró el guion final, se unificó el Informe Scrum final y se preparó y ensayó la exposición del 15 de diciembre.

---

### 4.7 Sprint Review

Al finalizar el Sprint 2 se revisaron los resultados obtenidos respecto a los objetivos establecidos durante la planificación.

Los principales avances del sprint fueron:

- Finalización de la selección, justificación y documentación de los cuatro patrones de diseño.
- Elaboración del nuevo diagrama UML de clases incorporando State, Observer, Strategy y Singleton.
- Finalización del diseño funcional de los dos bloques de la interfaz gráfica en Penpot.
- Elaboración del PDF de la interfaz gráfica y sus casos de uso asociados.
- Elaboración de la documentación Scrum correspondiente al Sprint 2.
- Elaboración y unificación del Informe Scrum final.
- Finalización del manual de usuario, los resúmenes de ambos sprints, las diapositivas y el guion final, junto con la revisión conjunta de coherencia y el ensayo de la exposición.

El estado de las principales tareas al cierre del sprint fue el siguiente:

| **Tarea** | **Estado al finalizar el Sprint 2** |
| --- | --- |
| Patrones State y Observer | Completada |
| Patrones Strategy y Singleton | Completada |
| Nuevo diagrama UML de clases | Completado |
| Diseño funcional de Penpot (Bloque 1) | Completada |
| Diseño funcional de Penpot (Bloque 2) | Completada |
| PDF de la interfaz gráfica y casos de uso asociados | Completada |
| Manual de usuario | Completado |
| Sprint Planning | Completado |
| Sprint Review | Completado |
| Sprint Retrospective | Completado |
| Informe Scrum final | Completado |
| Resúmenes Scrum para la exposición | Completado |
| Diapositivas y guion de la exposición | Completado |
| Revisión general y ensayo de la exposición | Completada |

#### Grado de cumplimiento del Sprint Goal

Al cierre del 14 de diciembre, el objetivo principal del Sprint 2 se ha alcanzado al 100%.

Se han completado tanto los artefactos técnicos (los cuatro patrones de diseño, el nuevo diagrama de clases UML, los dos bloques unificados de Penpot y el PDF de casos de uso asociados) como los documentales y de presentación (manual de usuario con capturas definitivas, documentación Scrum del sprint, Informe Scrum final, resúmenes de ambos sprints, diapositivas y guion final).

Esto supone una evolución completa respecto al Sprint 1, culminando el trabajo iniciado en la primera semana con una revisión conjunta de coherencia y el ensayo general previo a la exposición del 15 de diciembre.

#### Decisiones y ajustes realizados durante el Sprint

Durante este segundo sprint se tomaron diferentes decisiones relacionadas tanto con el desarrollo de los artefactos como con la preparación de la exposición:

- Mantener la prioridad sobre los artefactos obligatorios frente a la posible implementación de la aplicación mediante IA.
- Utilizar los patrones State, Observer, Strategy y Singleton para ampliar el diseño del sistema.
- Conservar el diagrama de clases realizado durante la segunda entrega para poder compararlo con la nueva versión que incorpora los patrones de diseño.
- Dividir la explicación del nuevo UML durante la exposición, mostrando primero el diagrama completo y posteriormente cada patrón de forma individual.
- Ampliar la explicación de Scrum mediante la elaboración de un resumen detallado de cada sprint.

Esta última decisión supuso añadir una tarea al trabajo inicialmente previsto, con el objetivo de mejorar la explicación de la organización del equipo durante la exposición final.

---

### 4.8 Sprint Retrospective

Durante la retrospectiva del Sprint 2 se han analizado los principales aspectos relacionados con la organización del equipo, la comunicación entre los integrantes y las dificultades encontradas durante el desarrollo del sprint.

#### Aspectos positivos

Uno de los principales aspectos positivos ha sido mantener la distribución de responsabilidades establecida durante el Sprint 1, lo que ha permitido que cada integrante continuara trabajando directamente en su parte sin necesidad de reorganizar las tareas.

El reparto del diseño de la interfaz gráfica en dos bloques permitió avanzar simultáneamente en diferentes funcionalidades del sistema y distribuir la carga de trabajo entre varios compañeros.

También ha sido positivo tener en cuenta desde el comienzo de la entrega las dependencias existentes entre los diferentes artefactos.

Durante la segunda entrega se habían detectado problemas de coherencia entre los modelos estructurales y los diagramas de secuencia, lo que hizo necesario recopilar y unificar los cambios antes de corregir los diagramas.

En esta tercera entrega se ha intentado aplicar lo aprendido anteriormente, estableciendo desde el principio que los patrones de diseño debían estar definidos antes de finalizar el nuevo UML y que el manual de usuario debía completarse a partir de las pantallas definitivas de Penpot.

Otro aspecto positivo ha sido compartir los avances con el resto del equipo, permitiendo que los compañeros pudieran revisar el trabajo realizado y aportar posibles mejoras antes del cierre definitivo de los artefactos.

Por último, se han tenido en cuenta las indicaciones del profesor durante las exposiciones anteriores, tanto para mejorar la representación visual de los diagramas como para dar más importancia a la explicación del trabajo realizado mediante Scrum.

---

#### Dificultades encontradas

La principal dificultad del Sprint 2 ha sido el reducido margen de tiempo disponible para finalizar los artefactos, revisar el trabajo realizado y preparar la exposición.

La existencia de tareas dependientes ha hecho necesario mantener una comunicación entre los integrantes, especialmente en aquellos casos en los que un compañero necesitaba disponer del trabajo de otro para completar su parte.

En el caso del manual de usuario, Sandra necesitaba las capturas definitivas de Penpot, así como información adicional sobre las funcionalidades representadas en ambos bloques.

También se ha encontrado una dificultad a la hora de preparar el nuevo diagrama UML de clases para la exposición, debido al aumento del tamaño del diagrama tras la incorporación de los cuatro patrones de diseño.

Otro aspecto que se ha detectado es que, aunque combinar GitHub, GitHub Projects y WhatsApp agilizó compartir avances rápidos y coordinar revisiones, en algunos momentos el tablero o el repositorio tardaban en reflejar el estado real de las tareas compartidas primero por el grupo.

Por último, ha sido necesario ampliar el contenido relacionado con Scrum durante la exposición, añadiendo la elaboración de un resumen de cada sprint al trabajo inicialmente previsto.

---

#### Aspectos que podemos mejorar

A partir de las dificultades encontradas durante este sprint, se han identificado diferentes aspectos que podrían mejorar nuestra forma de trabajar:

- Mantener más actualizado el repositorio de GitHub y el estado de las tareas, facilitando que todos los integrantes dispongan de la misma información.
- Diferenciar entre las tareas realizadas, aquellas que se encuentran pendientes de revisión y las que pueden considerarse completamente terminadas.
- Facilitar con mayor antelación la información necesaria a los compañeros encargados de la documentación y de la exposición.
- Continuar realizando revisiones entre compañeros para detectar posibles incoherencias entre los diferentes artefactos.
- Reservar suficiente tiempo para la integración del trabajo, la revisión general y la preparación de la exposición.
- Dar una mayor importancia a explicar la organización del equipo, las decisiones tomadas y la gestión de las dependencias mediante Scrum.

Estas mejoras no solo están relacionadas con el trabajo realizado durante el Sprint 2, sino también con los aprendizajes obtenidos a lo largo de las tres entregas del proyecto.

---

### 4.9 Cierre de la entrega

Al cerrarse el Sprint 2 el 14 de diciembre, todas las tareas previstas para la tercera entrega y la preparación de la exposición del 15 de diciembre han quedado completadas:

- Revisión conjunta de la versión definitiva del nuevo diagrama de clases UML y de los cuatro patrones de diseño.
- Verificación de la coherencia visual y de navegación de ambos bloques de Penpot y de su PDF de casos de uso asociados.
- Finalización del manual de usuario con las capturas definitivas de Penpot.
- Cierre de la documentación Scrum del Sprint 2 y unificación del Informe Scrum final.
- Elaboración de los resúmenes detallados de ambos sprints, diapositivas y guion final de la exposición.
- Comprobación de todos los artefactos definitivos en el repositorio, evaluación interna del equipo y ensayo general de la exposición.

---

### 4.10 Conclusión del Sprint 2

El Sprint 2 ha permitido terminar el trabajo iniciado durante el primer sprint y completar todos los artefactos técnicos y documentales de la tercera entrega.

Se ha finalizado la documentación de los cuatro patrones de diseño, el nuevo diagrama UML de clases, el diseño funcional de los dos bloques de la interfaz gráfica en Penpot con su PDF de casos de uso asociados, el manual de usuario con capturas definitivas y la documentación Scrum completa.

El reparto de responsabilidades y la organización del trabajo teniendo en cuenta las dependencias entre las tareas han permitido aprovechar el reducido margen de tiempo disponible.

A lo largo del sprint también se ha consolidado la importancia de mantener actualizados el repositorio de GitHub y el tablero de GitHub Projects junto con la comunicación por WhatsApp, compartir los avances entre compañeros y facilitar con antelación la información necesaria para aquellas tareas que dependen del trabajo de otros integrantes.

El trabajo realizado durante este segundo sprint, junto con las bases establecidas durante el primero, la revisión conjunta de coherencia y el cierre del guion y ensayo de la exposición el 14 de diciembre, permitió dar por finalizada la tercera entrega y afrontar con garantías la exposición del 15 de diciembre.

---
## 5. Evolución entre Sprint 1 y Sprint 2

Los dos sprints representan dos fases claramente diferenciadas del proyecto, ya que la primera se basa en la estructura base del proyecto (donde se realizan los primeros borradores de la mitad del proyecto) mientras que en el segundo sprint se completan los artefactos entregables del proyecto, manteniendo una coherencia clara entre todos. De una forma más específica:

| **Sprint 1** | **Sprint 2** |
| --- | --- |
| 2 primeros patrones de diseño | Finalización de los patrones de diseño |
| — | Nuevo diagrama UML de clases |
| Primera mitad de cada bloque de la interfaz gráfica en Penpot | Finalización de los bloques |
| Estructura base del manual de usuario | Explicación detallada del manual de usuario con las capturas definitivas |
| — | PDF con los casos de uso asociados |
| Documentación Scrum Sprint 1 | Documentación Scrum Sprint 2 |
| — | Informe Scrum Final |
| — | Guion final de la exposición y presentación de diapositivas |

---

## 6. Gestión del cambio

Durante la tercera entrega del proyecto TurbineH no se produjeron cambios externos en los requisitos del sistema, pero sí fue necesario aplicar ajustes internos de organización, control de versiones y planificación para adaptarnos a las dependencias entre tareas y al tiempo disponible.

- **Control de versiones y subida de artefactos**: Durante el Sprint 1 se decidió mantener en local la estructura base del manual de usuario y posponer su incorporación al repositorio hasta contar con pantallas y capturas más avanzadas. También, a lo largo de la entrega se compartieron borradores previos por WhatsApp antes de subir versiones al repositorio, lo que obligó a reforzar la sincronización entre los archivos de GitHub, el tablero de GitHub Projects y los avances reales del equipo.
- **Reorganización y priorización de tareas**: Las tareas que no pudieron cerrarse en la primera semana (los dos patrones restantes, el diagrama de clases UML con los cuatro patrones, la segunda mitad de la interfaz gráfica en Penpot y su unificación, y el cierre del manual de usuario) se abordaron de forma prioritaria en el Sprint 2. De igual forma, se mantuvo la decisión de priorizar los entregables obligatorios frente a ampliaciones opcionales como la implementación con IA.
- **Ajustes en la preparación de la exposición**: A raíz de las observaciones de entregas anteriores y de la complejidad del nuevo diagrama de clases UML con cuatro patrones, se incorporó la tarea de elaborar resúmenes detallados de cada sprint para explicar mejor la organización del equipo y se acordó presentar primero el diagrama completo y después cada patrón por separado. Además, se puso el margen de cierre hasta el 14 de diciembre para completar el manual de usuario con capturas definitivas, realizar la revisión conjunta de coherencia y ensayar la exposición del 15 de diciembre.

---

## 7. Comunicación y coordinación del equipo

La comunicación y coordinación entre los integrantes del equipo ha sido fundamental durante esta tercera entrega, especialmente debido a las dependencias existentes entre los diferentes artefactos y al reducido margen de tiempo disponible para realizarlos.

Aunque cada integrante tenía una responsabilidad asignada, se ha mantenido una colaboración entre los compañeros cuyas tareas estaban relacionadas. Loretta y Adiel se han coordinado para seleccionar los cuatro patrones de diseño e incorporarlos al nuevo diagrama de clases, mientras que Sergio y Hugo, con el apoyo de Robert y Telesforo respectivamente, han trabajado en los dos bloques de Penpot, manteniendo una estructura visual y de navegación común.

También ha sido importante la coordinación con Sandra, ya que la elaboración del manual de usuario y la preparación de la exposición dependían directamente del trabajo realizado por los demás compañeros. Para facilitar esta tarea, se han ido compartiendo los avances, diagramas, capturas y explicaciones de las diferentes funcionalidades de la aplicación.

Por otra parte, Robert y Telesforo se han repartido la elaboración de la documentación Scrum de ambos sprints, manteniendo una estructura común para su posterior unificación en el Informe Scrum final.

Para realizar el seguimiento del trabajo hemos combinado el uso del repositorio de GitHub y el tablero de GitHub Projects con la comunicación mediante el grupo de WhatsApp. Esto nos ha permitido compartir avances, resolver dudas y plantear posibles modificaciones antes de incorporar las versiones definitivas al repositorio.

Sin embargo, también hemos comprobado que es importante mantener actualizado el estado de las tareas en GitHub Projects y los archivos del repositorio, ya que en algunas ocasiones el trabajo compartido mediante WhatsApp estaba más avanzado de lo que reflejaban estas herramientas.

En general, la comunicación entre los integrantes ha permitido mantener el reparto de responsabilidades establecido inicialmente, gestionar las dependencias entre las tareas y adaptar el trabajo a las necesidades que han ido apareciendo durante la entrega.

---

## 8. Herramientas utilizadas

Para el desarrollo, gestión y documentación de esta tercera entrega del proyecto TurbineH, el equipo se ha apoyado principalmente en las siguientes herramientas:

* **GitHub:** Utilizado como repositorio centralizado para almacenar los documentos de los patrones de diseño, los diagramas, los archivos de Penpot y la documentación Scrum, manteniendo un registro de los cambios realizados durante la entrega.
* **GitHub Projects:** Empleado como tablero para organizar el trabajo, asignar responsabilidades y realizar un seguimiento visual del estado de las diferentes tareas a lo largo de los dos sprints.
* **PlantUML:** Herramienta utilizada para elaborar el nuevo diagrama UML de clases, tomando como referencia el realizado durante la segunda entrega e incorporando las clases, interfaces y relaciones correspondientes a los cuatro patrones de diseño seleccionados.
* **Penpot:** Herramienta utilizada para diseñar la interfaz gráfica de la aplicación. Ha permitido trabajar en paralelo en los dos bloques funcionales, representar las diferentes pantallas del sistema y establecer los flujos de navegación entre ellas. También ha servido como base para obtener las capturas necesarias para el manual de usuario.
* **WhatsApp:** Utilizado como medio de comunicación entre los integrantes del equipo para compartir avances, resolver dudas, coordinar tareas dependientes y organizar la preparación de la exposición.

El uso combinado de estas herramientas nos ha permitido avanzar de manera paralela en los diferentes artefactos, mantener organizada la documentación y facilitar la comunicación y revisión del trabajo entre los integrantes del equipo.

---

## 9. Resultado Global

El trabajo desarrollado durante los dos sprints de la tercera entrega ha permitido ampliar el diseño del sistema TurbineH a partir de los requisitos, casos de uso y modelos realizados durante las dos entregas anteriores.

Mediante la incorporación de los patrones de diseño se ha buscado mejorar la estructura interna de la aplicación, facilitando su mantenimiento y posibles ampliaciones futuras. Por otra parte, el diseño de la interfaz gráfica en Penpot ha permitido representar de manera visual las funcionalidades del sistema y la forma en la que los usuarios interactuarían con la aplicación.

Como resultado de esta tercera entrega, los principales entregables son:

* Documentación y justificación de los cuatro patrones de diseño: State, Observer, Strategy y Singleton.
* Nuevo diagrama UML de clases con los cuatro patrones de diseño incorporados.
* Diseño de la interfaz gráfica en Penpot, dividido en dos bloques funcionales.
* PDF con las capturas de la interfaz gráfica y sus casos de uso asociados.
* Manual de usuario con las instrucciones de uso de las principales funcionalidades de la aplicación y sus capturas correspondientes.
* Documentación Scrum de ambos sprints: Sprint Planning, Sprint Review y Sprint Retrospective.
* Informe Scrum final de la tercera entrega.
* Resúmenes detallados de ambos sprints para la exposición.
* Material para la exposición final (presentación de diapositivas y guion).

A diferencia de las entregas anteriores, en las que nos centramos principalmente en el análisis y modelado del sistema, esta tercera entrega nos ha permitido acercarnos más a la visión que tendría el usuario de la aplicación, representando gráficamente las funcionalidades definidas desde el comienzo del proyecto.

Más allá de los artefactos realizados, el desarrollo del trabajo durante los dos sprints nos ha permitido aplicar los aprendizajes obtenidos en las anteriores entregas, mejorar la coordinación entre los integrantes y organizar las tareas teniendo en cuenta las dependencias existentes entre ellas.

---

## 10. Conclusión

La utilización de Scrum durante esta tercera entrega nos ha permitido organizar el trabajo de forma progresiva, distribuir las responsabilidades entre los integrantes del equipo y adaptar la planificación a las necesidades que han ido apareciendo durante el desarrollo del proyecto.

El Sprint 1 sirvió para establecer las bases de los diferentes artefactos, realizar la selección inicial de los primeros patrones de diseño, comenzar el desarrollo de los dos bloques de la interfaz gráfica en Penpot y preparar la estructura del manual de usuario. También se estableció una nueva rotación de roles, pasando Sergio Ruiz Navas a desempeñar el rol de Scrum Master y Loretta Martín el de Product Owner.

Durante el Sprint 2 se continuó con el trabajo iniciado anteriormente, completando la documentación de los cuatro patrones de diseño, elaborando el nuevo diagrama UML de clases y finalizando el diseño funcional de los dos bloques de Penpot. A partir de estos artefactos se ha trabajado en el cierre del manual de usuario, la documentación Scrum y la preparación de la exposición final.

Uno de los aspectos más importantes de esta tercera entrega ha sido aplicar lo aprendido durante las anteriores. En la segunda entrega encontramos problemas de coherencia entre los diferentes diagramas al trabajar sobre modelos que todavía no estaban completamente definidos. Por ello, en esta ocasión hemos tenido en cuenta desde el comienzo las dependencias entre las tareas, estableciendo un orden de trabajo que permitiera reducir posibles modificaciones posteriores.

También hemos aprendido la importancia de mantener actualizado el repositorio, compartir los avances con el resto del equipo y facilitar con suficiente antelación la información necesaria para aquellos compañeros cuyo trabajo depende de otros artefactos.

A lo largo de las tres entregas, Scrum nos ha permitido evolucionar tanto en el desarrollo del proyecto como en nuestra forma de trabajar. En la primera entrega nos centramos en analizar los requisitos y definir los casos de uso; en la segunda, en elaborar los modelos estructurales y de comportamiento; y en la tercera, en mejorar el diseño mediante la incorporación de patrones y representar visualmente el funcionamiento de la aplicación.

La principal aportación de esta metodología no ha sido únicamente dividir el trabajo entre los integrantes del equipo, sino permitirnos establecer objetivos comunes, revisar los resultados obtenidos, detectar dificultades y aplicar mejoras de manera progresiva durante los diferentes sprints.

De este modo, el trabajo realizado a lo largo de las tres entregas nos ha permitido evolucionar desde el análisis inicial de las necesidades del cliente hasta un diseño estructural, funcional y visual de la aplicación TurbineH, ofreciendo una visión clara y organizada del sistema y de sus principales funcionalidades.
