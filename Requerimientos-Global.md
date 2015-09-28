Luego de haber analizado el enunciado del proyecto relacionado con el MarketPlace de Celulares,  se propone el siguiente listado de requerimientos, clasificados por actores y referenciado por servicios y/o funcionalidad. En el transcurso del apartado se maneja referencia de las funcionalidades generales definidas.

## Requerimientos relacionados con el Proveedor.

**1. Datos:** relacionado con las funcionalidades generales FG-04 y FG-08. **A tener en cuenta:** 
* El registro debe integrarse con el servicio de stormpath. 
* Los datos propuestos son: nombre, teléfono, e-mail, país, ciudad, dirección.

**Código**| **Requerimiento**
:-- | :--: 
REQ-01 | Realizar la consulta de los datos personales.
REQ-02 | Realizar el registro de los datos personales.
REQ-03 | Realizar la actualización de los datos personales.

**2. Catálogo de Productos:** el proveedor puede ver y crear su propio catálogo de productos (Listado de teléfonos celulares)

**Código**| **Requerimiento**
:--  | :--: 
REQ-04 | El sistema presenta opciones para editar el catálogo del proveedor. 
REQ-05 | El proveedor puede consultar, agregar, editar o eliminar productos solamente de su catálogo. No debe permitirse que pueda ver o editar catálogos de otros proveedores.
REQ-06 | El sistema debe validar que no se incluya un producto con imei previamente registrado (consumir servicio imei Policía Nacional). Si existe el IMEI en el servicio no debe permitir la creación.
REQ-07 | El sistema debe validar que no se incluyan productos que se encuentren en las bases de datos de robados.
REQ-08 | El sistema debe permitir actualizar los datos de los productos son: marca, modelo, imei, nombre, breve descripción y una imágen o foto del mismo, valor de venta unitario, porcentaje de descuento e indicador de oferta.
REQ-09 | Para datos que representan valores monetarios y porcentajes, el sistema debe permitir ingresar hasta dos (2) decimales.
REQ-10 | El sistema debe permitir identificar los productos en oferta y desplegarlo a través de una opción.

**3. Ventas:** relacionado con el FG-10

**Código**| **Requerimiento**
:-- | :--: 
REQ-11 | El proveedor puede verificar el estado de sus ventas realizadas por cada producto.

**4. Comentarios:** para este aspecto hay que tener en cuenta que:

* La descripción del comentario no debe exceder los 255 caracteres.
* Los comentarios asociados con los productos se deben persistir incluyendo la fecha de registro, el usuario lo digita y la descripción del mismo.

**Código**| **Requerimiento**
:-- | :--: 
REQ-12 | El proveedor puede hacer observaciones y responder preguntas o críticas que realice algún cliente por cada producto. 
REQ 13 | El sistema permite agregar comentarios sobre cada producto. 

## Requerimientos relacionados con el cliente.

**1. Datos:** Se mantienen los requerimientos REQ-01, REQ-02 y REQ-03 pero orientado al cliente.

**2. Galería:** El cliente sólamente puede ver un listado de productos con cierta  información para poder decidir su compra. FG-01

**Código**| **Requerimiento**
:-- | :--: 
REQ-14 | El sistema debe mostrar máximo 10 productos por pantalla y permitir paginar. 
REQ-15 | El sistema debe mostrar productos creados por todos los proveedores.
REQ-16 | El sistema debe mostrar un panel de búsquedas. 
REQ-17 | El cliente puede buscar productos por los siguientes filtros: modelo, marca, ciudad de venta, rango de precios, proveedor, calificación del proveedor, producto en oferta (FG-05) y categoría de producto.
REQ-18 | Controlar las barras de navegación para avanzar entre páginas de la galería (paginación).

**3. Carrito de Compras:** El cliente selecciona productos y agrega al carrito de compras el pedido. FG-02. A tener en cuenta:

* El sistema debe mostrar una opción (ícono) del carrito.


**Código**| **Requerimiento**
:-- | :--: 
REQ-19 | El usuario puede seleccionar varios productos dentro de la galería.
REQ-20 | El sistema debe mostrar el listado de productos seleccionados por el cliente. (pedido preliminar)
REQ-21 | El cliente puede decidir finalmente por cuáles producto dejar o descartar del listado (pedido definitivo). 
REQ-22 | Al seleccionar un producto, la cantidad por defecto, de unidades a comprar debe ser una (1). 
REQ-23 | El cliente puede cambiar la cantidad de unidades dentro del listado (Número entero).
REQ-24 | El sistema debe controlar que la cantidad no exceda al máximo de inventario disponible registrado por el proveedor. (Cantidad de celulares de la misma marca-modelo).
REQ-25 | El sistema debe mostrar el precio unitario del producto y el porcentaje de descuento que el proveedor  ha asignado al mismo.
REQ-26 | El sistema debe mostrar una opción de aprobación del pedido y presentar el formulario de transacciones para gestionar el pago y generar la factura.

**4. Envío:** El cliente aprueba el envío de su pedido a la ubicación predefinida en sus datos personales u otra ubicación personalizada. FG-02. Se debe tener en cuenta:

* Los datos requeridos para el envío son: Ubicación origen, ubicación destino, estado del envío, fecha de envío, fecha estimada de llegada, fecha real de llegada, entre otros.
* El origen de partida del envío es la ubicación predefinida por el proveedor del producto. 

**Código**| **Requerimiento**
:-- | :--: 
REQ-27 | El sistema muestra los posibles medio de envío.
REQ-28 | El cliente confirma que el domicilio sea con la ubicación predefinida en sus datos personales.
REQ-29 | El cliente aprueba los recargos o costos adicionales del envío del producto a su destino.

**5. Factura:** El sistema genera la factura automáticamente. FG-02

* Los datos de la factura: No. Orden, fecha, datos cliente, estado,  total a pagar, valor impuestos, valor descuentos y el detalle asociado al pedido del carrito.

**Código**| **Requerimiento**
:-- | :--: 
REQ-30 | El sistema permite generar un reporte de la factura.  
REQ-31 | El sistema envía automáticamente al correo del cliente la factura.

**6. Transacción:** El cliente puede gestionar la transacción electrónica a realizar. FG-02.

**Código**| **Requerimiento**
:-- | :--: 
REQ-32 | Registrar datos iniciales para la transacción: seleccionar tipo de transacción, medio de pago y opciones de envío. 
REQ-33 | Validar o aprobar transacción. (Comprar).
REQ-34 | El sistema debe presentar una opción para ver la lista de transacciones realizadas por el cliente. FG-11
REQ-35 | Realizar búsqueda por rangos de fechas. FG-06

**7. Calificación:** El sistema muestra una vista que permite al usuario calificar el servicio prestado. FG-07.

* La calificación debe ser por rangos de valores de 1 a 5 (deficiente, malo, regular, bueno y excelente).

**Código**| **Requerimiento**
:-- | :--: 
REQ-36 | El usuario puede calificar los servicios de la aplicación.
REQ-37 | El sistema debe mostrar varios temas a calificar para medir la calidad por separado. 
REQ-38 | Dentro de los temas a calificar, el usuario podrá escoger un proveedor y darle su calificación.

**8. Comentarios:** El cliente puede hacer comentarios o preguntas a un proveedor sobre un producto específico.

* La descripción del comentario no debe exceder los 255 caracteres.
* Los comentarios asociados con los productos se deben persistir incluyendo la fecha de registro, el usuario lo digita y la descripción del mismo.  

**Código**| **Requerimiento**
:-- | :--: 
REQ-39 | El sistema permite agregar comentarios sobre cada producto. 
REQ-40 | El sistema permite agregar preguntas al proveedor sobre sus producto. 
REQ-41 | El sistema permite listar los comentarios hecho a un producto

## Requerimientos relacionados con el administrador.

**Código**| **Requerimiento**
:-- | :--: 
REQ-42 | El sistema debe ofrecer al usuario con el rol de administrador el servicio de ver los usuarios registrados en la aplicación y sus roles. Se debe agregar el rol de administrador en Stormpath.
REQ-43 | Disponer de una opción para actualizar los datos de los usuarios y cambiar la clave de acceso. Estos cambios se deben persistir en la base de datos y en Stormpath.