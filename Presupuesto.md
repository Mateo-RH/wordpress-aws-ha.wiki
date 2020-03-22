## Presupuesto (Mensual)

_Lo primero es saber que vamos a utilizar_

### Lista de Servicios:

1. Instancias **Amazon EC2**
2. Almacenamiento **Amazon S3**
3. Servicio web para el CDN **Amazon CloudFront**
4. Base de datos **Amazon RDS**
5. Balanceador de cargas **Amazon Elastic Load Balancing**
6. Servicio de Monitoreo **Amazon CloudWatch**
7. Dominio _(Gratis)_
8. Certificado _(Gratis)_

_Amazon Ofrece una calculadora para obtener la cotización de nuestros servicios_
https://calculator.s3.amazonaws.com/index.html?key=cloudformation/fb9db249-3391-4788-a32f-a40a84a86ce1#key=NONE

### Amazon EC2

* Vamos a utilizar 29 instancias **_Linux on t2.micro_** con volúmenes de 8gb cada una.
* Este servicio nos costaría **$246,50**  Mensuales 

Imagen 

* Esta es una opción alterna que podríamos utilizar para usar menos instancias, utilizar 12 instancias **_Linux on t2.medium_** con volumenes de 8gb cada una.

Imagen 

### Amazon S3

* Vamos a utilizar un almacenamiento estándar y calculamos el precio con los requisitos predeterminados.
* La transferencia de datos entrantes es gratuita y la transferencia de datos salientes es de 1 GB gratis por región al mes
* Este servicio nos costaría **$12.73** Mensuales

Imagen

### Amazon CloudFront

* Al utilizar CloudFront para hacer de CDN necesitamos la Transferencia de datos de afuera y la transferencia de datos a origen.
* Este servicio nos costaría **$48,25** Mensuales 

Imagen

### Amazon RDS

* Necesitaremos una base de datos MySQL de clase **_db.t2.micro_**  **_Multi-AZ_** con 500 GB de almacenamiento.
* Este servicio nos costaría **$233,21**

Imagen 

### Amazon Elastic Load Balancing 

* De este servicio necesitaremos un Balanceador de cargas, con 500 GB/mensuales de procesamiento de datos.
* Este servicio nos costaría **$4,47** Mensuales 

Imagen 

### Amazon CloudWatch

* Usaremos un servicio de monitoreo para RDS, EC2, AutoScalingGroup, TargetGroup, ELB y S3. un total de 6 alarmas 
* EL tamaño de registros ingeridos, archivados y vendidos. Serán de 200GB cada uno
* Este servicio nos costaría **$209,5** Mensuales.

Imagen 


## Resumen
_con Instancias Micro_

* 29 Instancias Micro EC2 = **$246,50**  * 12 Instancias Medium EC2 = **$407,64**
* 1 S3 = **$12,73**
* CloudFront = **$48,25**
* 1 RDS = **$233,21**
* 1 ELB = **$4,47**
* 1 CloudWatch = **$209,5**
* 1 Dominio = **$0,0**
* 1 Certificado = **$0,0**

#### Total = **$655,10**                 

_con Instancias Medium_

* 12 Instancias Medium EC2 = **$407,64**
* 1 S3 = **$12,73**
* CloudFront = **$48,25**
* 1 RDS = **$233,21**
* 1 ELB = **$4,47**
* 1 CloudWatch = **$209,5**
* 1 Dominio = **$0,0**
* 1 Certificado = **$0,0**

#### Total = **$824,94**





