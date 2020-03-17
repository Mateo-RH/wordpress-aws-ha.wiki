# Descripción
***
Para esta implementación, se creara **1 _VPC_** con **2 zonas de disponibilidad** y **3 _Subnets_** en cada zona.

La **primera** _Subnet (Public Subnet)_ sera de acceso publico y estará ruteada al **_Intertnet gateway_**, dentro de esta _Subnet_ se ubicara un **_NAT Gateway_** y un **_Autoscaling group_** de **_Bastion Hosts_**.
> La _NAT Gateway_ le permitirá la salida a Internet de las instancias _EC2_ alojadas en la _Subnet_
privada.

> El Bastion Host es para acceder via _SSH_ a las instancias _EC2_ alojadas en la _Subnet_
privada.

La **segunda** _Subnet (Private Subnet)_ sera ruteada a la _NAT Gateway_ de cada zona de disponibilidad y dentro de esta _Subnet_ se ubicara un grupo de escalabilidad de instancias **_EC2_** con la aplicación de _Wordpress_.

La **tercera** _Subnet (Data Subnet)_ no es realmente una _Subnet_ pero si un grupo de _Subnets_ que agrupa ambas _Subntes_ privadas, y sera donde se implemente toda la capa de datos.

***
# Implementación 

## Pasos

1.
2.
3.
4.
5.
6.
7.

### 1. Creamos la _VPC_

![CrearVPC](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/1.CrearVPC.JPG?raw=true)

### 2. Creamos las _Subnets_
* Dos _Subnets_ por cada Zona de disponibilidad.

![CrearSubnet.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/2.CrearSubnet.JPG?raw=true)

### 3. Creamos la _Internet Gateway_

![CrearGW.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/3.CrearGW.JPG?raw=true)

### 4. Creamos las _NAT Gateway_
* Una _NAT_ por cada _Subnet_ publica
* Cada _NAT_ debe tener asignada una _Elastic IP_

![CrearNAT.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/4.CrearNAT.JPG?raw=true)

### 5. Configuramos la _Route Table_ principal
* Esta tabla de enrutamiento debe ser la que se encuentre asociada a la _VPC_
* Agregamos una ruta nueva con _Destination_ = 0.0.0.0/0 y _Target_ = nuestra _Internet Gateway_

![RT-Routes.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/5.RT-Routes.JPG?raw=true)

* Asociamos las dos _Subnets_ publicas

![RT-Subnets.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/6.RT-Subnets.JPG?raw=true)

### 6. Configuramos las _Route Tables_ privadas
* Creamos una _Route Table_ por cada _Subnet_ privada
* Agregamos una ruta nueva con _Destination_ = 0.0.0.0/0 y _Target_ = la _NAT_ que se encuentra en la misma zona de disponibilidad que nuestra _Subnet_ privada.

![PrivateRT-Routes.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/7.PrivateRT-Routes.JPG?raw=true)

* Asociamos la _Subnets_ privada
> Este proceso se realiza por cada _Subnet_ privada

![PrivateRT-Association.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/8.PrivateRT-Association.JPG?raw=true)

### 7. Vinculamos el _Internet Gateway_ con la _VPC_
> Este proceso puede hacerse inmediatamente después de la creación, seleccionando la opción _Attach to VPC_

![IGWAttach.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/9.IGWAttach.JPG?raw=true)

***

## Referencias
1. [Conceptos teóricos de VPC's](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html)
2. [Tutorial para configurar VPC](https://www.assistanz.com/creating-vpc-public-private-subnets/)
3. [Tutorial para configurar NAT Gateways](https://aws.amazon.com/es/premiumsupport/knowledge-center/nat-gateway-vpc-private-subnet/)