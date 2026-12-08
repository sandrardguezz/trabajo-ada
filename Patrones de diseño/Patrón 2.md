### Patrón 2
## Observer
- Es un patrón de comportamiento
- Observa el comportamiento de un objeto y permite que otros objetos sean notificados automaticamente cuando se produce un cambio

### Problema
En la aplicación hemos visto que los cambios de estado de la factura pueden causar diferentes situaciones como podemos ver en los requisitos:
  - FR6.3:  Generación de recordatorios automáticos de pago.
  - FR6.4:	Pausa de recordatorios cuando existe una disputa.
  - FR7.4:	Finalización del seguimiento de cobro.
  - FR8.1:	Generación de notificaciones internas y tareas pendientes.
Si tenemos que plantear todas estas situaciones en la clase factura, deberíamos conocer el funcionamiento de todos los demás objetos del sistema como la clase Pago y Comunicación. Si juntamos todo eso en la clase Factura, aumentaría el acoplamiento entre las clases y dificultaría su mantenimiento.

### Solución 
Podemos usar Observer en la clase Factura, que actuará como objeto observador. Crearemos una interfaz llamada ObservadorFactura, que permitirá que las diferentes clases reciban los cambios que sufren las facturas. 

Cuando una factura cambie su estado, la interfaz notificara automaticamente a todos los observadores y cada uno realizara su tarea correspondiente.
- ObservadorFactura: es la interfaz que va a definir el modo mediante el cual los observadores reciben las notificaciones.
- Gestor de recordatorios: se encarga de paralizar los recoratorios cuando una factura está en disputa o detenerlos cuando esté pagada
- Gestor de notificaciones: genera las notificaciones internas de los cambios importantes de las facturas

### Ventajas
- Reduce el acoplamiento entre la clase factura y todos los elementos que la necesitan
- Separa las responsabilidades
- Reacciones automaticas ante los cambios de las facturas
- Permite añadir fácilmente nuevos observador, que serian nuevos objetos que tienen que reaccionar ante un cambio en una factura
  
### Desventajas
- Aumenta el numero de clases en el sistema
- Hay que tener controlado el numero de observadores
- Puede resultar mas difícil el seguimiento de todas las acciones que se producen tras un cambio de estado
