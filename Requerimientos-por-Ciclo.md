Los requerimientos se referencian para cada ciclo por su código.

Ciclo | Fecha Inicio | Fecha Fin | Semanas | Alcance
:-- | :--: | :--: | :--: | :--:
Ciclo 1 | 25 agosto | 8 de septiembre | 2 semanas | REQ-16, REQ-25, REQ-26, REQ-32, REQ-33, REQ-40, REQ-41
Ciclo 2 | 8 septiembre | 29 septiembre | 3 semanas | REQ-01, REQ-02, REQ-03, REQ-17, REQ-18, REQ-30, REQ-31, REQ-41, REQ-42, REQ-08.
Ciclo 3 | 29 septiembre | 20 octubre | 3 semanas | REQ-20, REQ-21, REQ-24, REQ-34, REQ-36, REQ-37, REQ-38, REQ-39
Ciclo 4 | 20 octubre | 10 Noviembre | 3 semanas | REQ-43, REQ-04, REQ-05, REQ-06, REQ-07, REQ-08, REQ-09, REQ-10

### Requerimientos Ciclo 1

Los requerimientos del ciclo 1 son los mostrados a continuación, los cuales se encuentran mapeados a un código en el listado general de requerimientos.

**R1.** El sistema debe ofrecer al comprador la opción de pagar la compra. Se debe mostrar un formulario para realizar el pago que despliegue el total de la compra y el desglose en impuestos. Suponga que hay un impuesto a las ventas del 16% . Debe estar la posibilidad de seleccionar el tipo de tarjeta crédito/debito con el que se realizará el pago. Cuando el usuario seleccione pagar, el sistema debe guardar la información sobre el pago de forma persistente en la base de datos. **Cindy Hernández**

**R2.** El sistema debe ofrecer al comprador la posibilidad de agregar comentarios sobre los productos. El comentario va  asociado con un producto específico y es una descripción en texto libre de no más de 255 caracteres. Los comentarios asociados con los productos se deben persistir incluyendo la fecha, el usuario y la descripción.  **Jorge Rubiano**

**R3.** El sistema debe ofrecer al usuario con el rol de administrador el servicio de ver los usuarios registrados en la aplicación y sus roles. Se debe agregar el rol de administrador en Stormpath (el mecanismo de seguridad que está utilizando la aplicación). **Jhonatan del Chiaro**

**R4.** El sistema debe ofrecer al comprador la posibilidad de registrar preguntas sobre un producto de un proveedor específico. La pregunta se debe persistir con el producto al que hace referencia, el usuario, su email, la fecha y la descripción.  Cuando se registre la pregunta al proveedor al proveedor debe llegarle una notificación por email. **German González**

**R5.**  El sistema debe ofrecer al comprador la posibilidad de realizar una búsqueda sobre el catálogo de productos que retorne el producto más barato de un proveedor dado o el proveedor que ofrece el producto más barato de un tipo de producto dado. **Miguel Olivares**

**R6.** El sistema debe ofrecer al proveedor la posibilidad de agregar un descuento especial a alguno de sus productos. Esta información debe desplegarse en el catálogo. **Todos**

### Requerimientos Ciclo 2

Los requerimientos del ciclo 2 son los mostrados a continuación.

**Código**| **Requerimiento**
:-- | :--: 
REQ-01 | Realizar la consulta de los datos personales.
REQ-02 | Realizar el registro de los datos personales.
REQ-03 | Realizar la actualización de los datos personales.

**German González**

**Código**| **Requerimiento**
:--  | :--:
REQ-08 | Los datos de los productos son: marca, modelo, imei, nombre, breve descripción y una imágen o foto del mismo, valor de venta unitario, porcentaje de descuento e indicador de oferta.

**Jhonatan del Chiaro**

**Código**| **Requerimiento**
:-- | :--: 
REQ-17 | El cliente puede buscar productos por los siguientes filtros: modelo, marca, ciudad de venta, rango de precios, proveedor, calificación del proveedor, producto en oferta (FG-05) y categoría de producto.
REQ-18 | Controlar las barras de navegación para avanzar entre páginas de la galería (paginación).

**Miguel Olivares**

**Código**| **Requerimiento**
:-- | :--: 
REQ-30 | El sistema permite generar un reporte de la factura.  
REQ-31 | El sistema envía automáticamente al correo del cliente la factura.

**Cindy Hernández**

**Código**| **Requerimiento**
:-- | :--: 
REQ-39 | El sistema permite agregar comentarios sobre cada producto. 
REQ-40 | El sistema permite agregar preguntas al proveedor sobre sus producto. 
REQ-41 | El sistema permite listar los comentarios hecho a un producto

 **Jorge Rubiano**
