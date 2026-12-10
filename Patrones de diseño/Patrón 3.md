### Patrón 3
## Strategy
- Es un patrón de comportamiento
- Permite definir una familia de algoritmos, encapsular cada uno de ellos en una clase independiente y hacerlos intercambiables en tiempo de ejecución

### Problema
En la aplicación, el envío de facturas, recordatorios y notificaciones a los clientes puede realizarse a través de distintos canales, tal y como se indica en los requisitos:

- **FR6.1:** Envío y seguimiento de comunicaciones mediante correo electrónico y WhatsApp, registrando el resultado y permitiendo reintentos en caso de fallo.
- **FR6.3:** Envío de recordatorios automáticos de pago respetando las condiciones de cada cliente.
- **FR10.2:** Configuración global de los canales disponibles en el sistema.

Si gestionamos la lógica de envío, el formateo del mensaje y la conexión con las APIs externas de cada canal dentro del método `enviar()` de la clase `Comunicacion` mediante estructuras condicionales (`if` o `switch` sobre el atributo `canal`), la clase se volvería muy extensa, compleja de mantener y fuertemente acoplada a servicios externos. Además, cada vez que Turbine quisiera incorporar un nuevo canal (como SMS o notificaciones *push*), habría que modificar directamente la clase `Comunicacion`, aumentando el riesgo de introducir errores en los canales que ya funcionan.

### Solución
Podemos aplicar el patrón **Strategy** sobre la clase `Comunicacion`, que actuará como clase contexto. En lugar de implementar directamente el envío en `Comunicacion`, crearemos una interfaz llamada `EstrategiaEnvio` que definirá la operación común de envío, y delegaremos en ella la ejecución según el canal seleccionado:

- **EstrategiaEnvio:** interfaz que define el método común (`enviar(comunicacion : Comunicacion)`) mediante el cual `Comunicacion` ejecuta el envío sin conocer los detalles técnicos de cada plataforma.
- **EnvioEmail:** implementa la lógica específica para construir y enviar comunicaciones a través de correo electrónico, gestionando sus propios reintentos y respuestas.
- **EnvioWhatsApp:** implementa la integración con el servicio de mensajería de WhatsApp, adaptando el formato del mensaje y el control de entrega a dicho canal.

De esta forma, si en el futuro se necesita añadir un nuevo canal de comunicación, basta con crear una nueva clase que implemente `EstrategiaEnvio` sin alterar la clase `Comunicacion`.

### Ventajas
- Elimina las estructuras condicionales (`if` / `switch`) asociadas al tipo de canal dentro de la clase `Comunicacion`
- Separa las responsabilidades: `Comunicacion` se encarga del registro y seguimiento del envío, mientras cada estrategia encapsula la lógica técnica de su canal
- Facilita la incorporación de nuevos canales de envío sin modificar el código existente (principio Abierto/Cerrado)
- Permite seleccionar o cambiar el canal de envío dinámicamente en tiempo de ejecución

### Desventajas
- Aumenta el número de clases e interfaces del sistema
- El código que instancia o prepara la `Comunicacion` debe conocer las distintas estrategias disponibles para asignarle la adecuada según el canal requerido

---
