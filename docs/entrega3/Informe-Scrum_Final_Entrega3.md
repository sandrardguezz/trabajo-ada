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

Al comienzo del Sprint 2, el 9 de diciembre de 2026, se revisaron las tareas realizadas durante el primer sprint y aquellas que todavía quedaban pendientes.

Se mantuvieron los roles de Scrum Master (Sergio Ruiz Navas) y Product Owner (Loretta Martín), así como la distribución de responsabilidades establecida al comienzo de la tercera entrega.

Las tareas correspondientes al Sprint 2 se distribuyeron de la siguiente manera:

| **Tarea** | **Responsable** | **Apoyo** |
| --- | --- | --- |
| Finalización de la selección y documentación de los patrones State y Observer | Loretta Martín | Adiel Rodríguez |
| Selección y documentación de los patrones Strategy y Singleton | Adiel Rodríguez | Loretta Martín |
| Elaboración del nuevo diagrama de clases UML con los cuatro patrones de diseño | Adiel Rodríguez | Loretta Martín |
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

El 14 de diciembre de cerró el Sprint 2, elaborando el guion final, unificando el Informe Scrum final y realizando la preparación y el ensayo de la exposición de cara a la presentación del 15 de diciembre.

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

Durante este sprint se incorporaron al repositorio la documentación de los cuatro patrones de diseño, el archivo correspondiente al primer bloque de Penpot y la documentación Scrum del Sprint 2, además de continuar con la elaboración del Informe Scrum final.

También se utilizó el grupo de WhatsApp como medio de comunicación entre los integrantes del equipo, complementando el seguimiento realizado mediante GitHub.

En algunos casos, los compañeros compartieron primeras versiones de su trabajo mediante el grupo antes de incorporarlas al repositorio. Esto permitió que el resto del equipo pudiera revisar los avances y plantear posibles modificaciones sin tener que esperar a que estuvieran disponibles las versiones definitivas.

Sin embargo, también se ha comprobado que es importante mantener actualizado el repositorio, ya que el estado de los archivos disponibles en GitHub no siempre reflejaba todo el trabajo realizado por los integrantes.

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

Sergio incorporó al repositorio el archivo correspondiente al primer bloque y compartió material de la interfaz gráfica con el equipo para facilitar su revisión.

Respecto a los patrones de diseño, Loretta había terminado la documentación de State y Observer, mientras que Adiel completó la documentación de Strategy y Singleton.

Los cuatro patrones seleccionados fueron los siguientes:

| **Patrón de diseño** | **Aplicación en TurbineH** | **Responsable** |
| --- | --- | --- |
| State | Gestión del comportamiento de las suscripciones según su estado | Loretta Martín |
| Observer | Notificación de los cambios de estado de las facturas | Loretta Martín |
| Strategy | Gestión de los diferentes canales de comunicación | Adiel Rodríguez |
| Singleton | Centralización de la configuración global del sistema | Adiel Rodríguez |

Una vez definidos los cuatro patrones, Adiel elaboró una versión del nuevo diagrama UML de clases incorporándolos sobre el diagrama realizado durante la segunda entrega.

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
- Avance en la elaboración del Informe Scrum final.
- Preparación del material necesario para el manual de usuario y la exposición.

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

El objetivo principal del Sprint 2 se ha alcanzado en gran medida respecto al desarrollo de los principales artefactos técnicos.

Se dispone de la documentación de los cuatro patrones de diseño, el nuevo diagrama de clases UML y el diseño funcional de los dos bloques de Penpot.

Esto supone un avance importante respecto al Sprint 1, en el que se disponía de una primera selección de dos patrones de diseño y aproximadamente la mitad de las pantallas de la interfaz gráfica.

Sin embargo, todavía quedaban algunos aspectos que revisar antes del cierre definitivo de la entrega, además de completar el manual de usuario, unificar la documentación Scrum y finalizar las diapositivas y el guion de la exposición.

La finalización del manual de usuario estaba prevista para los días 12 y 13 de diciembre, por lo que su estado al cierre del sprint responde a la planificación establecida previamente.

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

Otro aspecto que se ha detectado es que el estado de los archivos disponibles en GitHub no siempre reflejaba el avance real del equipo, ya que algunos compañeros compartían su trabajo mediante WhatsApp antes de incorporarlo al repositorio.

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

### 4.9 Trabajo pendiente para el cierre de la entrega

Al tratarse del último sprint de la tercera entrega, el trabajo restante estará centrado principalmente en la revisión de los artefactos, el cierre de la documentación y la preparación de la exposición.

Durante los días previos a la presentación será necesario:

- Revisar la versión definitiva del nuevo diagrama de clases UML.
- Comprobar la coherencia visual y de navegación de la interfaz gráfica.
- Completar el manual de usuario con las capturas definitivas de Penpot.
- Finalizar y unificar el Informe Scrum final.
- Elaborar los resúmenes detallados de ambos sprints para la exposición.
- Terminar las diapositivas y el guion.
- Comprobar que todos los artefactos definitivos se encuentran disponibles en el repositorio.
- Realizar la evaluación interna de los integrantes del equipo.
- Realizar el ensayo general de la exposición.

La finalización del manual de usuario está prevista para los días 12 y 13 de diciembre, mientras que el 14 de diciembre se dedicará principalmente a la preparación y ensayo de la exposición.

El objetivo será llegar al 15 de diciembre con todos los artefactos revisados y con el equipo preparado para explicar tanto el diseño de la aplicación como el trabajo realizado durante las tres entregas.

---

### 4.10 Conclusión del Sprint 2

El Sprint 2 ha permitido continuar con el trabajo iniciado durante el primer sprint y avanzar en la finalización de los principales artefactos de la tercera entrega.

Se ha completado la documentación de los cuatro patrones de diseño, se ha elaborado una nueva versión del diagrama UML de clases y se ha finalizado el diseño funcional de los dos bloques de la interfaz gráfica en Penpot.

El reparto de responsabilidades y la organización del trabajo teniendo en cuenta las dependencias entre las tareas han permitido aprovechar el reducido margen de tiempo disponible.

A lo largo del sprint también se ha comprobado la importancia de mantener actualizado el repositorio, compartir los avances entre compañeros y facilitar con antelación la información necesaria para aquellas tareas que dependen del trabajo de otros integrantes.

El trabajo realizado durante este segundo sprint, junto con las bases establecidas durante el primero, permite afrontar el cierre de la tercera entrega y la preparación de la exposición final del proyecto TurbineH.
