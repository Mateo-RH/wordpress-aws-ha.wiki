# Descripción
***
Para esta implementación se creara **2 instancias _EC2_**, una en la _Subnet_ publica y la otra en la _Subnet_ privada.

La **primera** instancia servirá para poder acceder a la segunda instancia y realizar las configuraciones debidas de la aplicación.
> Este tipo de instancias se conoce como _Bastion Host_

La **segunda** instancia sera donde se despliegue y configure la aplicación.

### 1. Creamos el _Bastion Host_
* Desplegamos una instancia en la _VPC_ que creamos, y lo asociamos a la _Subnet_ publica

![DescripcionDelBastion.jpeg](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/2.Bastion/1.DescripcionDelBastion.jpeg?raw=true)

### 2. Configuramos el grupo de seguridad para el _Bastion Host_
* Habilitamos el puerto 22 para cualquier fuente o exclusivamente para nuestra ip si deseamos una capa extra de seguridad

![2.SG-Bastion](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/2.Bastion/2.SG-Bastion.jpeg?raw=true)

### 3. Creamos la instancia privada
* Desplegamos una instancia en la _VPC_ que creamos, y lo asociamos a la _Subnet_ privada
> Esta sera la instancia donde configuraremos wordpress mas adelante

![3.DescripcionDelWordpress](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/2.Bastion/3.DescripcionDelWordpress.jpeg?raw=true)

### 4. Configuramos el grupo de seguridad para la instancia privada
* Habilitamos el puerto 22 exclusivamente para el grupo de seguridad del _Bastion Host_
* Habilitamos el puerto 80 para cualquier tipo de fuente

![4-SG-Wordpress](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/2.Bastion/4-SG-Wordpress.jpeg?raw=true)

### 5. Accedemos a nuestra instancia privada utilizando _SSH port forwarding_
* **ssh-agent bash**: Desbloquea nuestras llaves y las almacena en memoria (este programa finaliza al cerrar la terminal)
* **ssh-add**: Carga al _ssh-agent bash_ la llave que queremos desbloquear
* **ssh -A**: Permite pasar la llave entre maquinas cargándola desde nuestro computador

![5.SSH-Wordpress](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/2.Bastion/5.SSH-Wordpress.jpeg?raw=true)