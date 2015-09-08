A continuación se encuentra la exposición de la arquitectura de la aplicación basada en tres (3) vistas, la de despliegue, desarrollo y funcional.

**1. Vista de despliegue**

El despliegue de la aplicación se encuentra expuesto así:

* Se tiene un cliente el cual se encuentra en el Browser.
* Desde el navegador web se envian solicitudes HTTP para tener relación con los servicios web, intermediarios para la transmisión de información entre backend y frontend.
* En el servidor Web se tiene la capa de presentación la cual está montada su lógica en lenguaje de Programación Javascript con el framework Angular.
* En el servidor también se tiene servicios REST intermediarios para la realización del traspaso de información y además se tiene la lógica de la aplicación plasmada a través de EJB y los mapeos con la base de datos haciendo uso de JPA.
* En la parte de base de datos se está manejando una base de datos PostgreSQL.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Vista%20Despliegue.png)

**2. Vista Funcional**

En la vista funcional se plasman los componentes de la aplicación y la relación entre ellos y con el ambiente. En seguida se muestra un diagrama de componentes en el cual se muestran las principales partes que conforman Market de CellPhones.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Vista%20Funcional.png)

Cabe resaltar que los componentes actuales de la aplicación son los mostrados en la figura anterior, en donde se encuentra **Questions**, **Comments**, **Shopping Cart**, **Orders**, **Payment**, **Catalog**; cada uno de estos componentes según su enfoque funcional se despliegan de acuerdo con los diferentes roles que se involucran en la aplicación ya sea el cliente, proveedor y el administrador, y el uso que cada uno tiene de estos para el buen funcionamiento de la aplicación.

**3. Vista Desarrollo**

Esta vista se enfoca en mostrar la organización del software en su ambiente de desarrollo. Como se muestra en la figura en la capa de presentación se encuentra los componentes WEB que conforman cada parte del aplicativo; luego se encuentra una capa de Integración en donde se tiene los referente al proceso de autenticación y administración de los usuarios con StormPath; por otro lado se tiene el API REST en donde se encuentran los servicios REST referente a cada componente con su respectivo mapeo a la lógica de negocio y base de datos a través de EJB y JPA. Finalmente se tiene la base de datos la cual se encuentra montada en PostgreSQL.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Vista%20de%20Desarrollo.png)

El proyecto actualmente se encuentra organizado de la siguiente manera:

**1.** Proyecto Maven el cual cuenta con dos módulos uno de lógica y el otro que contiene la parte web.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Maven.PNG)

**2.** En el módulo de la lógica se encuentra los EJB y clases de JPA de cada uno de los componentes de la aplicación, teniendo manejo de DTO's, Entidades, Convertidores (Paquete en donde se encuentra relacionado el DTO con su respectiva Entidad), API (Contiene las interfaces implementadas en los EJB la cuales se inyectan en los servicios REST para lograr la comunicación), EJB's, Persistence.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Logic.PNG)

**3.** En el módulo web, se encuentran los componentes web de la aplicación a través del manejo de Angular por tal motivo se encuentran 3 archivos básicos en cada componente el ctrl, svc, model; estos archivos javascript que manipulan la información de cada componente en la parte web. Por otra parte se encuentra el paquete que contiene los servicios REST y la configuración del sistema de autenticación trabajados.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/web.PNG)