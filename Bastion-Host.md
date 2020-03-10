# Descripción
***
Para esta implementación se creara **2 instancias _EC2_**, una en la _Subnet_ publica y la otra en la _Subnet_ privada.

La **primera** instancia servirá para poder acceder a la segunda instancia y realizar las configuraciones debidas de la aplicación.
> Este tipo de instancias se conoce como _Bastion Host_

La **segunda** instancia sera donde se despliegue y configure la aplicación.

### 1. Creamos el _Bastion Host_
* Desplegamos una instancia

![CrearSubnet.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/1.VPC/2.CrearSubnet.JPG?raw=true)
