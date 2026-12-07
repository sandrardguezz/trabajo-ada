# Patrón 1
## STATE
- Es un patrón de comportamiento
- Un mismo objeto puede realizar diferentes acciones dependiendo del estado en el que esté
### Problema
Las suscripciones tienen diferentes comportamientos dependiendo de sus estados como podemos ver en los FR4.1, 4.2, 4.3 y 4.4.
Si tenemos que gestionar el comportamiento de los demás elementos como las facturas  dependiendo del estado en el que se encuentre la suscripción solo con estructuras condicionales como los if, resultaría muy poco legible e ineficiente.


### Solución
Podemos usar el patrón State para la clase suscripción, que nos permite crear una interfaz para identificar el estado de esta, y a partir de ahí crear tres clases diferentes, EstadoActiva, EstadoPausada y EstadoCancelada, que nos permitirán gestionar el comportamiento de cada uno de los estados de manera independiente, utilizando la interfaz correspondiente.

Una de sus ventajas es que si en el futuro tenemos que añadir un nuevo estado, nos permite hacer de forma sencilla. 

- **Estadoactiva:** permite la generación de facturas recurrentes y las transiciones correspondientes a una pausa o una baja.
- **EstadoPausada:** impide la generación de nuevas mensualidades durante el periodo de pausa y permite la reanudación de la suscripción.
- **EstadoCancelada:** impide la generación de nuevas facturas recurrentes una vez que se ha dado la baja, siguiendo de forma corriente el cobro de las facturas pendientes.


### Ventajas 
- Reducir las estructuras condicionales de los estados
- Separar las responsabilidades
- Facilita el mantenimiento de la estructura y la incorporación de un nuevo estado o funcionalidad
### Desventajas
- Aumenta el numero de clases del sistema
- Hay que llevar un mayor control de las transiciones entre los diferentes estados y tener en cuenta las fechas de efectividad.
