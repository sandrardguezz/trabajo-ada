### Patrón 4
## Singleton
- Es un patrón creacional
- Garantiza que una clase tenga una única instancia en toda la aplicación y proporciona un punto de acceso global a ella

### Problema
El sistema necesita mantener una serie de parámetros de configuración centralizados que afectan transversalmente al funcionamiento de varias clases, como se refleja en los siguientes requisitos:

- **FR10.2:** Configuración global de valores como tarifas, plazos de pago, cadencia de recordatorios, series de facturación, impuestos, canales y reglas de aprobación.
- **FR1.1:** Validación del dominio corporativo permitido (`dominioCorreoPermitido`).
- **FR3.3:** Comprobación del límite a partir del cual un descuento requiere aprobación (`umbralAprobacionDescuento`).
- **FR5.3 y FR6.3:** Aplicación de los plazos de pago por defecto (`plazoPagoDefectoDias`) y de los tiempos para el envío de recordatorios (`diasRecordatorioPrevio` y `frecuenciaImpagoDias`).

Si distintas clases del sistema como `Factura`, `Suscripcion`, `Comunicacion` o `SuperAdministrador` pudieran crear sus propias instancias independientes de `ConfiguracionGlobal`, podrían existir copias con valores desactualizados o inconsistentes en memoria. Por ejemplo, un `SuperAdministrador` podría modificar el umbral de aprobación de descuentos o los días de vencimiento en una instancia mientras `Factura` sigue leyendo los valores antiguos en otra, dificultando además el control centralizado de cambios en `Auditoria` (**FR10.3**).

### Solución
Aplicaremos el patrón **Singleton** a la clase `ConfiguracionGlobal` (que ya aparece relacionada con cardinalidad `1` en el diagrama de clases) para asegurar que todos los módulos de Turbine accedan exactamente a la misma instancia en memoria:

- **Constructor privado (`- ConfiguracionGlobal()`):** impide que cualquier otra clase del sistema pueda crear nuevas instancias directamente mediante el operador `new`.
- **Atributo estático privado (`- instancia : ConfiguracionGlobal`):** almacena dentro de la propia clase la única instancia existente de la configuración global.
- **Método estático público (`+ getInstancia() : ConfiguracionGlobal`):** actúa como punto de acceso global. Si la instancia aún no ha sido creada, la inicializa y la devuelve; en llamadas posteriores, retorna siempre la misma referencia ya existente.
- **Integración con el resto del sistema:** cuando un `SuperAdministrador` invoca `modificar(clave, valor, usuario)` sobre esa única instancia, el cambio queda registrado en `Auditoria` y es visible de inmediato para cualquier `Factura` o proceso que consulte la configuración.

### Ventajas
- Garantiza la consistencia de los parámetros globales en toda la aplicación al existir una única fuente de verdad
- Proporciona un punto de acceso global y sencillo desde cualquier clase del sistema (`Factura`, `SuperAdministrador`, etc.)
- Evita el consumo innecesario de memoria y recursos al no tener que cargar o instanciar repetidamente los parámetros de configuración
- Centraliza las modificaciones de configuración, facilitando su trazabilidad junto con la clase `Auditoria`

### Desventajas
- Introduce un estado global en el sistema, lo que puede ocultar las dependencias reales entre las clases que consumen la configuración
- Dificulta la ejecución de pruebas unitarias aisladas, ya que los cambios realizados en la instancia única persisten entre distintos tests si no se reinician explícitamente
- En entornos con acceso concurrente de múltiples usuarios o procesos automáticos (**FR10.4**), requiere controlar la sincronización al inicializar la instancia para evitar que se creen dos copias simultáneas
