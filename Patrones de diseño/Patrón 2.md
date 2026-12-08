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

Cuando uan factura cambie su estado, la interfaz notificara automaticamente a todos los observadores y cada uno realizara su tarea correspondiente.
Proponemos las siguientes clases:

### Ventajas
### Desventajas
