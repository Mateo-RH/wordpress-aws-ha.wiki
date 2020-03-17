# Creación de una base de datos MySQL con RDS
***
Para esta implementación se creara una base de datos MySQL para nuestro sitio de _WordPress_
Al usar Amazon RDS, la base de datos estará en una instancia separada de la instalación de _WordPress_, por lo que no competirán por los recursos

### Crear Base de datos MySQL. 

* En la consola de **AWS**, encontramos **Amazon RDS** y al dar click en el boton _Create database_ empezamos la creación y configuración de la base de datos

![CreateDB.png](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/5.DB/CreateDB.png)

### Elegir el motor de la base de datos.
* Para este caso seleccionaremos MySQL

![MySQL](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/5.DB/MySql.jpeg)

### Templates
* En la sección **Templates** hay 3 opciones disponibles. Nosotros escogeremos **Production**, ya que deseamos utilizar funciones de producción e implementar **multi-AZ**, para _failover_ automático y recuperación en caso de un problema de insfraestructura;

![Template](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/5.DB/Template.png)

### Settings 
* En este paso se incluirá el nombre de la base de datos, el nombre de usuario y la contraseña.
* en la sección **Settings**, ingresamos **wordpress** como el identificador de instancia de la base de datos. luego especificamos el nombre de usuario y contraseña _master_ para la base de datos.

![Settings](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/5.DB/Settings.png) 

### Storage
*  A continuación  seleccionaremos detalles de almacenamiento para que la base de datos sea auto-escalable, y tenga una mayor capacidad 

![Storage](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/5.DB/Storage.jpeg)

### Availability & durability

* En esta parte seleccionamos la opción marcada , ya que **Multi-AZ** lo que nos permite es mantener automáticamente una réplica en espera, sincrónica en una zona de disponibilidad diferente.
![Multi](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/5.DB/Multi.jpeg)

### Connectivity

* En este caso vamos a seleccionar la **VPC** que creamos previamente y le asignaremos un _VPC Security Groupt_
que nosotros configuremos con las _Subnets_ privadas. 

![Subnet](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/5.DB/Subnet.jpeg)

### Additional Configuration
* Establecemos un nombre de la base de datos inicial en **wordpress**. Esto asegura que RDS cree la base de datos en la instancia de MySQL luego de la inicialización.

![Aditional](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/5.DB/AdicionalConfig.png)

> Esta es la configuración de la base de datos , para finalizar basta con dar click en el boton **Create database** en la esquina inferior derecha 




