### 1. Imagen
* Creamos una imagen _AMI_ de la instancia _EC2_ donde configuramos el wordpress

![1.AMIS.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/3.ScalingGroups/1.AMIS.JPG?raw=true)

### 2. Configuración de lanzamiento
* Creamos una configuración de lanzamiento
* Seleccionamos la imagen que creamos
* Asignamos el grupo de seguridad que configuramos para nuestras instancias privadas en la configuración del _Bastion Host_
* Dejamos el resto de la configuración por defecto 

![2.Lanzamiento.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/3.ScalingGroups/2.Lanzamiento.JPG?raw=true)

### 3. Grupo de _AutoScaling_
* Seleccionamos la configuración de lanzamiento creada en el paso anterior

![3.crearAutoScaling.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/3.ScalingGroups/3.crearAutoScaling.JPG?raw=true)

* Seleccionamos nuestra VPC con ambas _Subnets_ privadas.

![4.crearAutoScaling2.JPG](https://github.com/Mateo-RH/wordpress-aws-ha/blob/master/Imagenes/3.ScalingGroups/4.crearAutoScaling2.JPG?raw=true)
