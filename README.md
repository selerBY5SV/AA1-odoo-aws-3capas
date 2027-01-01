# AA1-odoo-aws-3capas
Despliegue de Odoo 19 en AWS mediante una arquitectura de tres capas en alta disponibilidad.

**Repositorio de GitHub:** [AA1-odoo-aws-3capas](https://github.com/selerBY5SV/AA1-odoo-aws-3capas)

## Fase 1. Análisis, diseño y documentación

### 1.1. Introducción y objetivos

Este proyecto consiste en diseñar y desplegar una infraestructura en AWS para alojar Odoo 19, un ERP que permite gestionar diferentes actividades de una empresa, como las ventas, la facturación y el inventario.

Actualmente, la empresa de distribución de Zaragoza tiene Odoo instalado en un único servidor. El problema de esta instalación es que, si el servidor falla, los trabajadores dejan de tener acceso a la aplicación y la empresa no puede continuar facturando.

Para solucionar este problema, se plantea migrar Odoo a AWS utilizando una arquitectura de tres capas en alta disponibilidad. Con esta arquitectura se separará el acceso de los usuarios, la ejecución de la aplicación y el almacenamiento de los datos.

La infraestructura estará distribuida en dos zonas de disponibilidad para reducir el impacto de posibles fallos. También contará con un sistema de escalado automático que permitirá adaptar el número de servidores a la demanda de la aplicación.

#### <ins>Objetivos</ins>

- Desplegar Odoo 19 en AWS utilizando Docker.
- Diseñar una infraestructura basada en una arquitectura de tres capas.
- Mejorar la disponibilidad de la aplicación ante posibles fallos.
- Repartir el tráfico entre los diferentes servidores de Odoo.
- Adaptar automáticamente el número de servidores según la demanda.
- Proteger los servidores y la base de datos frente a accesos no autorizados.
- Conservar los datos y archivos de Odoo aunque se sustituya un servidor.
- Estimar el coste mensual de la infraestructura.
- Realizar pruebas para comprobar su funcionamiento.


### 1.2. Arquitectura de tres capas

Una arquitectura de tres capas consiste en separar una aplicación en tres partes, de forma que cada una se encargue de una función diferente.

En lugar de tener toda la aplicación y sus datos en un mismo servidor, se reparten entre distintos recursos. Esto facilita el mantenimiento, mejora la seguridad y permite ampliar la infraestructura cuando sea necesario.

#### <ins>Capa de presentación</ins>

Es la parte de la infraestructura con la que se comunican los usuarios desde Internet.

En esta capa se encuentra el balanceador de carga (ALB), que recibe las peticiones de los usuarios y las reparte entre los servidores de Odoo.

También se encuentran los recursos necesarios para gestionar las conexiones con Internet y el acceso administrativo a los servidores privados, como el Internet Gateway, el NAT Gateway y el Bastion Host.

Los usuarios accederán a Odoo a través del balanceador, sin conectarse directamente a los servidores donde está instalada la aplicación.

#### <ins>Capa de aplicación</ins>

Es la capa donde se ejecuta Odoo. Para ello, voy a utilizar instancias EC2 con Ubuntu y Docker.

Estas instancias estarán en subredes privadas y no tendrán una IP pública, por lo que los usuarios no podrán acceder directamente a ellas desde Internet.

El número de instancias estará controlado por un Auto Scaling Group. Si aumenta la carga de trabajo, se podrán crear más servidores. Si una instancia falla, se podrá sustituir automáticamente por otra.

También se utilizará Amazon EFS para que todas las instancias de Odoo puedan acceder a los mismos archivos y sesiones.

#### <ins>Capa de datos</ins>

Es la capa donde se guarda la información de Odoo, como los productos, los clientes, las facturas y las ventas.

Para almacenar estos datos voy a utilizar una base de datos PostgreSQL mediante Amazon RDS.

La base de datos estará configurada en modo Multi-AZ. Esto significa que habrá una instancia principal y otra de respaldo en una zona de disponibilidad diferente. Si falla la principal, RDS podrá realizar el cambio a la de respaldo de forma automática.

Esta capa estará en subredes privadas y solo permitirá conexiones desde los servidores de aplicación.

#### <ins>Funcionamiento de la arquitectura</ins>

Cuando un usuario entra en Odoo desde su navegador, la petición llega al balanceador de carga. El balanceador selecciona una de las instancias disponibles y le envía la petición.

Si Odoo necesita consultar o guardar información, se conecta a PostgreSQL. Si necesita acceder a un archivo adjunto o a una sesión, utiliza EFS.

Una vez procesada la petición, la respuesta vuelve al usuario a través del balanceador.


### 1.3. Comparación de arquitecturas

Antes de diseñar la infraestructura, es importante conocer las diferencias entre una arquitectura monolítica, una de dos capas y una de tres capas.

#### <ins>Arquitectura monolítica</ins>

En este tipo de arquitectura, la aplicación, la base de datos y los archivos se encuentran en un mismo servidor.

Es la opción más sencilla y puede ser suficiente para una empresa pequeña que tenga pocos usuarios.

**Ventajas:**

- Es fácil de instalar y configurar.
- Tiene un coste reducido.
- Necesita menos recursos.
- Es fácil de administrar al principio.

**Inconvenientes:**

- Si falla el servidor, deja de funcionar toda la aplicación.
- La aplicación y la base de datos comparten los recursos del servidor.
- Es más difícil ampliar la capacidad del sistema.
- Las tareas de mantenimiento pueden dejar la aplicación fuera de servicio.
- Si no existen copias de seguridad, un fallo del almacenamiento puede provocar la pérdida de datos.

#### <ins>Arquitectura de dos capas</ins>

En esta arquitectura se separa la aplicación de la base de datos.

Por ejemplo, Odoo podría estar instalado en una instancia EC2 y la base de datos en Amazon RDS.

**Ventajas:**

- La aplicación y la base de datos tienen sus propios recursos.
- Se puede gestionar cada parte por separado.
- Mejora la seguridad de la base de datos.
- Es más fácil realizar tareas de mantenimiento.

**Inconvenientes:**

- Tiene un coste mayor que la arquitectura monolítica.
- La configuración de red es más compleja.
- Si solo hay un servidor de aplicación y este falla, los usuarios no pueden acceder a Odoo.
- No tiene por qué contar con balanceo de carga ni escalado automático.

#### <ins>Arquitectura de tres capas</ins>

En esta arquitectura se separan la presentación, la aplicación y los datos.

En el diseño de este proyecto, los usuarios acceden a través de un balanceador que reparte las peticiones entre varios servidores de Odoo. Estos servidores utilizan una base de datos y un almacenamiento compartido independientes.

**Ventajas:**

- Permite repartir el trabajo entre varios servidores.
- Si falla una instancia de Odoo, las demás pueden seguir funcionando.
- Permite aumentar o reducir el número de instancias.
- Mejora la seguridad al separar los recursos en diferentes subredes.
- Facilita el mantenimiento y la sustitución de servidores.
- Los datos no dependen de una instancia concreta de Odoo.

**Inconvenientes:**

- Tiene un coste mayor.
- Es más difícil de configurar.
- Requiere más conocimientos sobre redes y seguridad.
- Hay más recursos que administrar y supervisar.

#### <ins>Tabla comparativa</ins>

| Característica | Monolítica | Dos capas | Tres capas (diseño propuesto) |
|---|---|---|---|
| Coste | Bajo | Medio | Alto |
| Complejidad | Baja | Media | Alta |
| Seguridad | Menor aislamiento | Mayor separación de los datos | Separación entre las tres capas |
| Rendimiento | Recursos compartidos | Recursos separados | Carga repartida entre instancias |
| Escalabilidad | Limitada | Media | Alta |
| Tolerancia a fallos | Baja | Depende de la configuración | Alta |
| Balanceo de carga | No | No necesariamente | Sí |
| Escalado automático | No | No necesariamente | Sí |
| Mantenimiento | Afecta a todo el servidor | Independiente por componentes | Independiente por capas |

#### <ins>Elección de la arquitectura</ins>

La arquitectura de tres capas es la que mejor se adapta a las necesidades de la empresa en este caso.

El principal problema de la instalación actual es que depende de un único servidor. Con el diseño propuesto, si una instancia de Odoo falla, las demás pueden seguir atendiendo las peticiones de los usuarios.

Aunque esta arquitectura es más cara y requiere más trabajo de configuración, permite mejorar la disponibilidad de Odoo y adaptar la infraestructura si la empresa crece.


### 1.4. Componentes de la infraestructura

Para llevar a cabo el proyecto voy a utilizar diferentes servicios de AWS. Cada uno cumple una función dentro de la infraestructura.

#### <ins>Amazon VPC</ins>

Una VPC (Virtual Private Cloud) es una red virtual privada dentro de AWS.

En ella voy a crear todos los recursos necesarios para el proyecto. Tendrá un rango de direcciones IP de 10.100.0.0/16, que se dividirá en varias subredes para organizar las tres capas.

#### <ins>Zonas de disponibilidad (AZ)</ins>

Las zonas de disponibilidad son ubicaciones independientes dentro de una misma región de AWS.

Voy a repartir los recursos entre dos zonas de disponibilidad, A y B. De esta forma, un fallo en una de las zonas no tiene por qué afectar a toda la infraestructura.

#### <ins>Subredes</ins>

Las subredes sirven para dividir una red en partes más pequeñas y organizar mejor los recursos.

En este proyecto se crearán seis subredes:

- Dos subredes públicas para la capa de presentación.
- Dos subredes privadas para la capa de aplicación.
- Dos subredes privadas para la capa de datos.

Cada capa tendrá una subred en cada zona de disponibilidad.

#### <ins>Internet Gateway (IGW)</ins>

El Internet Gateway permite conectar la VPC con Internet.

Las subredes públicas tendrán una ruta hacia este componente. Esto permitirá que los recursos públicos puedan comunicarse con Internet, siempre que tengan la configuración de red y seguridad necesaria.

#### <ins>NAT Gateway</ins>

El NAT Gateway sirve para que los servidores privados puedan conectarse a Internet sin estar expuestos directamente.

En mi caso, lo necesito para que las instancias de Odoo puedan instalar paquetes, descargar actualizaciones y obtener la imagen de Docker.

Voy a utilizar un único NAT Gateway en la subred pública de la zona A para reducir costes. El inconveniente es que, si falla este componente o su zona de disponibilidad, los servidores privados pueden perder su salida a Internet.

#### <ins>Bastion Host</ins>

El Bastion Host es un servidor que sirve como punto de acceso a las instancias privadas.

Como los servidores de Odoo no tendrán una IP pública, utilizaré el bastion para conectarme a ellos mediante SSH y realizar tareas de administración.

Estará situado en una subred pública y solo permitirá conexiones SSH desde mi IP pública.

#### <ins>Application Load Balancer (ALB)</ins>

El ALB es un balanceador de carga que recibe las peticiones de los usuarios y las reparte entre las instancias de Odoo.

Estará asociado a las dos subredes públicas y permitirá que los usuarios accedan a la aplicación desde una misma dirección, independientemente del número de servidores que estén funcionando.

Si una instancia falla y las demás están disponibles, el balanceador enviará las peticiones a las que funcionan correctamente.

#### <ins>Target Group</ins>

El Target Group es el grupo de servidores al que el balanceador puede enviar las peticiones.

En este caso, estará formado por las instancias EC2 que ejecutan Odoo.

Para comprobar el estado de cada instancia se utilizarán los health checks. Estas comprobaciones se realizarán sobre la ruta /web/login de Odoo.

Así, el balanceador podrá detectar qué instancias están funcionando correctamente.

#### <ins>Launch Template</ins>

El Launch Template es una plantilla que guarda la configuración necesaria para crear una instancia EC2.

En ella se indicará el sistema operativo, el tipo de instancia, el grupo de seguridad y el script que se ejecutará al iniciar el servidor.

Esto permite crear nuevas instancias de Odoo sin tener que configurarlas manualmente cada vez.

#### <ins>Auto Scaling Group (ASG)</ins>

El Auto Scaling Group se encarga de gestionar el número de instancias EC2.

Si aumenta la carga de trabajo, puede crear nuevas instancias. Si disminuye, puede eliminar las que ya no sean necesarias.

También permite sustituir las instancias que fallen y repartir los servidores entre las dos zonas de disponibilidad.

#### <ins>Amazon EC2</ins>

Amazon EC2 es un servicio que permite crear servidores virtuales en AWS.

Voy a utilizar instancias EC2 con Ubuntu para ejecutar Odoo mediante Docker. Estas instancias estarán en las subredes privadas de aplicación.

También utilizaré una instancia EC2 como Bastion Host, situada en una subred pública.

#### <ins>Docker</ins>

Docker permite ejecutar aplicaciones dentro de contenedores.

En este proyecto voy a utilizar la imagen oficial de Odoo 19 (odoo:19.0), de forma que todas las instancias puedan ejecutar la misma versión de la aplicación.

Esto facilita la instalación de Odoo y permite crear nuevos servidores con la misma configuración.

#### <ins>Amazon EFS</ins>

Amazon EFS (Elastic File System) es un sistema de almacenamiento de archivos que puede ser utilizado por varias instancias al mismo tiempo.

Lo utilizaré para guardar los archivos adjuntos y las sesiones de Odoo. Este almacenamiento estará disponible en el directorio /var/lib/odoo del contenedor.

De esta forma, si se elimina una instancia de Odoo, los archivos seguirán estando disponibles para las demás.

#### <ins>Amazon RDS for PostgreSQL Multi-AZ</ins>

Amazon RDS es un servicio que permite utilizar bases de datos sin tener que instalar y administrar manualmente el servidor de base de datos.

Voy a utilizar PostgreSQL porque es el sistema de base de datos que utiliza Odoo.

La configuración será Multi-AZ, por lo que habrá una instancia principal y otra de respaldo en una zona de disponibilidad diferente.

Los datos se replicarán de forma síncrona entre ambas. Si falla la instancia principal, RDS realizará automáticamente el cambio a la de respaldo. Durante este cambio puede haber una breve interrupción del servicio.

La base de datos estará en subredes privadas y solo permitirá conexiones desde las instancias de Odoo.

#### <ins>Security Groups</ins>

Los Security Groups funcionan como cortafuegos virtuales que controlan las conexiones de entrada y salida de los recursos de AWS.

Voy a crear cinco grupos de seguridad, uno para cada tipo de recurso:

- Balanceador de carga.
- Bastion Host.
- Instancias de Odoo.
- Almacenamiento EFS.
- Base de datos PostgreSQL.

Cada grupo permitirá únicamente las conexiones necesarias.

Por ejemplo, la base de datos solo aceptará conexiones desde el grupo de seguridad de las instancias de Odoo. Así, aunque se creen nuevas instancias mediante el Auto Scaling Group, no será necesario modificar las reglas cada vez.


### 1.5. Diagrama de la arquitectura

Para representar la infraestructura he utilizado Draw.io. En el diagrama se pueden ver los servicios de AWS que voy a utilizar, su distribución en las dos zonas de disponibilidad y las conexiones entre ellos.

He separado la infraestructura en tres capas: presentación, aplicación y datos. También he utilizado diferentes colores para distinguir las conexiones y he indicado los puertos, los grupos de seguridad y las tablas de rutas.

![Arquitectura de tres capas de Odoo 19 en AWS](diagramaarquitectura-odoo-aws.drawio/arquitectura-odoo-aws.png)

[Diagrama original de Draw.io](diagramaarquitectura-odoo-aws.drawio/arquitectura-odoo-aws.drawio)


#### <ins>Funcionamiento de la arquitectura</ins>

Cuando un usuario quiere acceder a Odoo desde Internet, su petición llega al Application Load Balancer a través del puerto 80. El balanceador se encarga de repartir las peticiones entre las instancias EC2 que estén disponibles y funcionando correctamente.

Estas instancias se encuentran en subredes privadas y ejecutan Odoo 19 mediante Docker. Al no tener una IP pública, los usuarios no pueden acceder directamente a ellas.

Las dos instancias utilizan el mismo sistema de archivos EFS y la misma base de datos PostgreSQL. De esta manera, independientemente de la instancia que atienda al usuario, este podrá acceder a la misma información y a los mismos archivos.

Para administrar las instancias EC2 utilizaré el Bastion Host, que me permitirá conectarme por SSH sin necesidad de exponer los servidores de Odoo a Internet.

Por otro lado, las instancias privadas podrán descargar actualizaciones y paquetes mediante el NAT Gateway, mientras que las subredes de datos permanecerán aisladas de Internet.

#### <ins>Alta disponibilidad de la arquitectura</ins>

He distribuido los recursos entre dos zonas de disponibilidad para reducir el riesgo de que un fallo deje toda la aplicación fuera de servicio.

Si una instancia EC2 deja de funcionar, el balanceador dejará de enviarle peticiones y el Auto Scaling Group se encargará de crear otra para sustituirla.

En el caso de la base de datos, si falla la instancia principal, RDS podrá utilizar la instancia de respaldo situada en la otra zona de disponibilidad.

Una limitación de este diseño es que solo dispone de un NAT Gateway en la zona A. Si esta zona falla, las instancias privadas podrían perder su salida a Internet. Aun así, he mantenido esta configuración para reducir el coste de la infraestructura.


### 1.6. Plan de direccionamiento y tablas de rutas

Para organizar la red voy a utilizar una VPC llamada `odoo-vpc` con el rango de direcciones IP `10.100.0.0/16`.

Dentro de esta VPC voy a crear seis subredes, repartidas entre dos zonas de disponibilidad. Cada zona tendrá una subred pública, una privada de aplicación y otra privada de datos.

He elegido esta distribución para separar los recursos según su función y evitar que toda la infraestructura dependa de una única zona de disponibilidad.

#### <ins>Plan de direccionamiento</ins>

| Nombre de la subred | CIDR | Zona | Tipo | Recursos |
|---|---|---|---|---|
| odoo-public-a | 10.100.1.0/24 | A | Pública | ALB, NAT Gateway y Bastion Host |
| odoo-public-b | 10.100.2.0/24 | B | Pública | ALB |
| odoo-app-a | 10.100.3.0/24 | A | Privada de aplicación | EC2 de Odoo y EFS Mount Target A |
| odoo-app-b | 10.100.4.0/24 | B | Privada de aplicación | EC2 de Odoo y EFS Mount Target B |
| odoo-data-a | 10.100.5.0/24 | A | Privada de datos | RDS Primary |
| odoo-data-b | 10.100.6.0/24 | B | Privada de datos | RDS Standby |

El rango /16 de la VPC permite disponer de un espacio de direcciones bastante amplio. Para cada subred utilizaré un rango /24, que dispone de 256 direcciones IP, de las cuales AWS reserva cinco, dejando 251 disponibles.

Con esta distribución, cada subred tiene su propio rango de direcciones y no se producen solapamientos. Además, queda espacio disponible dentro de la VPC por si en un futuro fuese necesario crear más subredes.

También activaré la resolución DNS y los nombres de host DNS de la VPC, ya que serán necesarios para acceder a servicios como EFS mediante su nombre DNS.

#### <ins>Tablas de rutas</ins>

Las tablas de rutas sirven para indicar hacia dónde se debe enviar el tráfico de red dependiendo de su destino.

En lugar de crear una tabla diferente para cada subred, voy a utilizar tres tablas de rutas, una para cada tipo de subred.

| Tabla de rutas | Destino | Siguiente salto |
|---|---|---|
| odoo-rt-public | 10.100.0.0/16 | Local |
| odoo-rt-public | 0.0.0.0/0 | Internet Gateway |
| odoo-rt-app | 10.100.0.0/16 | Local |
| odoo-rt-app | 0.0.0.0/0 | NAT Gateway |
| odoo-rt-data | 10.100.0.0/16 | Local |

Cada tabla estará asociada a las siguientes subredes:

| Tabla de rutas | Subredes asociadas |
|---|---|
| odoo-rt-public | odoo-public-a y odoo-public-b |
| odoo-rt-app | odoo-app-a y odoo-app-b |
| odoo-rt-data | odoo-data-a y odoo-data-b |

La ruta local permite que los recursos de las distintas subredes puedan comunicarse dentro de la VPC, siempre que los grupos de seguridad permitan esas conexiones.

La ruta 0.0.0.0/0 indica qué camino debe seguir el tráfico cuando su destino no coincide con otra ruta más específica.

#### <ins>Justificación de las rutas</ins>

**Subredes públicas**

Las subredes públicas tendrán una ruta hacia el Internet Gateway. Esto permitirá que los recursos que necesiten comunicarse directamente con Internet puedan hacerlo si disponen de la configuración y los permisos necesarios.

En estas subredes estarán el balanceador, el NAT Gateway y el Bastion Host.

**Subredes privadas de aplicación**

Las instancias EC2 de Odoo no tendrán IP pública, pero necesitarán conectarse a Internet para descargar paquetes, imágenes de Docker y actualizaciones.

Para ello utilizaré el NAT Gateway, que permitirá realizar conexiones hacia Internet sin exponer directamente las instancias EC2.

El NAT Gateway estará situado en la subred pública de la zona A y tendrá una Elastic IP.

**Subredes privadas de datos**

Las subredes de datos solo tendrán la ruta local. No tendrán ninguna ruta por defecto hacia Internet, ya que la base de datos no necesita estar expuesta al exterior.

Las instancias de Odoo podrán comunicarse con RDS a través de la red privada de la VPC.

#### <ins>Limitaciones del diseño</ins>

Aunque la infraestructura estará repartida entre dos zonas de disponibilidad, utilizaré un único NAT Gateway para reducir los costes.

El inconveniente es que, si falla la zona A, las instancias de la zona B podrían perder su salida a Internet.

Una posible mejora en el futuro sería instalar un NAT Gateway en cada zona de disponibilidad, aunque esto aumentaría el coste mensual de la infraestructura.


### 1.7. Grupos de seguridad

Para controlar las conexiones entre los diferentes recursos de AWS voy a crear cinco grupos de seguridad.

La idea es permitir únicamente las conexiones necesarias para que funcione Odoo y evitar que los servidores privados y la base de datos estén expuestos directamente a Internet.

#### <ins>Reglas de entrada</ins>

| Grupo de seguridad | Recurso | Tipo de conexión | Puerto | Origen |
|---|---|---|---|---|
| SG-ALB | Application Load Balancer | HTTP | 80 | 0.0.0.0/0 |
| SG-Bastion | Bastion Host | SSH | 22 | Mi IP pública (/32) |
| SG-EC2 | EC2 de Odoo | HTTP | 80 | SG-ALB |
| SG-EC2 | EC2 de Odoo | SSH | 22 | SG-Bastion |
| SG-EFS | Puntos de montaje de EFS | NFS | 2049 | SG-EC2 |
| SG-Postgres | Amazon RDS | PostgreSQL | 5432 | SG-EC2 |

#### <ins>Justificación de las reglas</ins>

**SG-ALB**

Permitirá las conexiones HTTP desde cualquier dirección IP a través del puerto 80. Esto es necesario porque el balanceador será el punto de entrada de los usuarios a Odoo desde Internet.

**SG-Bastion**

Solo permitirá conexiones SSH desde mi IP pública a través del puerto 22. De esta forma, podré administrar los servidores privados sin permitir que cualquier persona pueda conectarse al Bastion Host.

**SG-EC2**

Permitirá dos tipos de conexiones. Por un lado, las peticiones HTTP que lleguen desde el balanceador a través del puerto 80. Por otro lado, las conexiones SSH que procedan del Bastion Host a través del puerto 22.

Así, los usuarios tendrán que pasar por el balanceador para acceder a Odoo y las tareas de administración se realizarán a través del Bastion Host.

**SG-EFS**

Permitirá que las instancias de Odoo puedan acceder al sistema de archivos compartido mediante el protocolo NFS, que utiliza el puerto 2049.

No será necesario permitir conexiones desde otros recursos, ya que serán las instancias de Odoo las que necesiten acceder a estos archivos.

**SG-Postgres**

Permitirá las conexiones a la base de datos PostgreSQL a través del puerto 5432 únicamente desde las instancias de Odoo.

De esta forma, la base de datos no aceptará conexiones directas desde Internet ni desde otros recursos que no tengan los permisos necesarios.

#### <ins>Uso de grupos de seguridad como origen</ins>

Para las conexiones internas voy a utilizar los propios grupos de seguridad como origen de las reglas, en lugar de indicar las direcciones IP de cada servidor.

Esto es especialmente útil en esta infraestructura porque el Auto Scaling Group puede crear y eliminar instancias EC2 de forma automática.

Si utilizase direcciones IP concretas, tendría que modificar las reglas cada vez que se crease una nueva instancia. Al utilizar grupos de seguridad, las nuevas instancias tendrán los permisos necesarios siempre que estén asociadas al grupo correspondiente.

#### <ins>Reglas de salida</ins>

En principio mantendré las reglas de salida que AWS configura por defecto, que permiten todo el tráfico saliente.

Esto facilitará la comunicación entre los servicios y permitirá que las instancias de Odoo puedan descargar los paquetes y las imágenes de Docker necesarios para su instalación.

Los grupos de seguridad son stateful, lo que significa que permiten automáticamente el tráfico de respuesta de una conexión autorizada, sin necesidad de crear una regla específica para esa respuesta.

#### <ins>Posibles mejoras de seguridad</ins>

Para este proyecto utilizaré HTTP a través del puerto 80, tal y como está planteado en el diseño de la infraestructura.

En un entorno real de producción sería recomendable utilizar HTTPS a través del puerto 443 para cifrar la información que se intercambia entre los usuarios y Odoo.

También sería conveniente revisar las reglas de salida y limitarlas a las conexiones necesarias una vez que la infraestructura esté funcionando correctamente.


### 1.8. Persistencia de datos

Uno de los problemas que tendría esta arquitectura si guardase todos los datos dentro de las instancias EC2 es que estos podrían perderse cuando se eliminase o sustituyese una instancia.

Además, si cada servidor de Odoo tuviese sus propios archivos y su propia base de datos, los usuarios podrían encontrarse con información diferente dependiendo del servidor al que les enviase el balanceador.

Para evitar estos problemas voy a utilizar Amazon EFS y Amazon RDS, separando el almacenamiento de los datos de los servidores que ejecutan Odoo.

#### <ins>Almacenamiento de archivos mediante Amazon EFS</ins>

Amazon EFS será el sistema de archivos compartido entre todas las instancias de Odoo.

En él se guardarán los archivos adjuntos, documentos y sesiones de los usuarios. Este almacenamiento estará disponible en el directorio /var/lib/odoo del contenedor.

Voy a crear un punto de montaje de EFS en cada una de las subredes privadas de aplicación. Aunque existan dos puntos de montaje, ambos permitirán acceder al mismo sistema de archivos.

De esta forma, todas las instancias podrán acceder a los mismos documentos, independientemente de la zona de disponibilidad en la que se encuentren.

Por ejemplo, si un usuario adjunta un documento a una factura desde una instancia de Odoo, podrá seguir accediendo a ese documento aunque su siguiente petición sea atendida por otra instancia.

#### <ins>Almacenamiento de la base de datos mediante Amazon RDS</ins>

Amazon RDS se encargará de almacenar la base de datos PostgreSQL utilizada por Odoo.

En ella se guardará la información relacionada con los clientes, productos, facturas, pedidos, ventas y demás registros de la aplicación.

Todas las instancias de Odoo se conectarán a la misma base de datos mediante el endpoint de RDS.

La configuración será Multi-AZ, con una instancia principal y otra de respaldo situada en una zona de disponibilidad diferente.

Los datos se replicarán de forma síncrona entre ambas instancias. Si falla la principal, AWS podrá realizar un failover y convertir la instancia de respaldo en la nueva principal.

El endpoint de conexión seguirá siendo el mismo, por lo que no será necesario cambiar manualmente la configuración de Odoo. Durante este proceso puede producirse una breve interrupción del servicio.

#### <ins>Comparación con el almacenamiento local</ins>

| Característica | Almacenamiento local en EC2 | Amazon EFS | Amazon RDS |
|---|---|---|---|
| Información almacenada | Archivos y datos locales | Archivos y sesiones | Base de datos |
| Acceso desde varias instancias | No de forma compartida por defecto | Sí | Sí |
| Independencia de las instancias de Odoo | No necesariamente | Sí | Sí |
| Disponibilidad entre zonas | No por defecto | Sí, con EFS Regional | Sí, con Multi-AZ |
| Escalado de los servidores de Odoo | Más complicado | Compatible | Compatible |
| Gestión del almacenamiento | Manual | Gestionada por AWS | Gestionada por AWS |

Aunque el almacenamiento local de una instancia EC2 puede ser suficiente para una instalación sencilla, no es la mejor opción para una arquitectura en la que los servidores se crean y eliminan automáticamente.

#### <ins>¿Qué ocurre si se elimina una instancia EC2?</ins>

Si una instancia de Odoo falla o es eliminada por el Auto Scaling Group, los archivos y los datos de la empresa seguirán estando disponibles en EFS y RDS.

El Auto Scaling Group podrá crear una nueva instancia utilizando la configuración guardada en el Launch Template.

Durante su arranque, la nueva instancia instalará los componentes necesarios, montará el sistema de archivos EFS y se conectará a la base de datos PostgreSQL.

Una vez que esté funcionando correctamente y supere las comprobaciones del balanceador, podrá empezar a recibir peticiones de los usuarios.

Gracias a esta separación, los servidores de Odoo se podrán sustituir sin que la información de la empresa dependa del almacenamiento local de una instancia concreta.

#### <ins>Alta disponibilidad y copias de seguridad</ins>

Aunque EFS y RDS Multi-AZ permiten mejorar la disponibilidad de los datos, esto no significa que no sean necesarias las copias de seguridad.

Por ejemplo, si un usuario elimina una factura por error, disponer de una instancia de respaldo de RDS no garantiza que se pueda recuperar esa información, ya que los cambios también se replican.

Por ello, en un entorno real sería recomendable configurar copias de seguridad periódicas tanto de la base de datos como del sistema de archivos.


### 1.9. Estimación de costes

Para conocer cuánto costaría mantener esta infraestructura en funcionamiento, he utilizado AWS Pricing Calculator. Esta herramienta permite calcular el precio aproximado de los servicios de AWS antes de contratarlos.

He seleccionado la región de Europa (España) y he realizado la estimación suponiendo que la infraestructura estará funcionando las 24 horas del día durante todo el mes.

#### <ins>Configuración de la estimación</ins>

Para realizar el cálculo he tenido en cuenta los siguientes recursos:

- Dos instancias EC2 de tipo t3.small para ejecutar Odoo 19, con 20 GB de almacenamiento EBS por instancia.
- Una instancia EC2 de tipo t3.micro para el Bastion Host, con 8 GB de almacenamiento EBS.
- Una base de datos RDS PostgreSQL de tipo db.t3.micro con 20 GB de almacenamiento y configuración Multi-AZ.
- Un sistema de archivos EFS con 10 GB de almacenamiento compartido.
- Un Application Load Balancer para repartir las peticiones entre las instancias de Odoo.
- Un NAT Gateway para permitir la salida a Internet de las instancias privadas.
- Cuatro direcciones IPv4 públicas estimadas y la transferencia de datos de la infraestructura.

He elegido el modelo de pago bajo demanda, ya que no es necesario contratar los servicios durante un periodo de tiempo determinado.

Para los servicios que dependen del tráfico y del almacenamiento he utilizado valores aproximados, ya que todavía no conozco el uso real que tendrá la aplicación.

#### <ins>Tabla de costes mensuales</ins>

| Servicio | Configuración | Coste mensual |
| --- | --- | ---: |
| Amazon EC2 | 2 instancias t3.small con EBS | 36,81 USD |
| Amazon EC2 | Bastion Host t3.micro con EBS | 9,02 USD |
| Amazon RDS | PostgreSQL Multi-AZ, 20 GB | 33,55 USD |
| Amazon EFS | 10 GB de almacenamiento compartido | 3,95 USD |
| Elastic Load Balancing | 1 Application Load Balancer | 19,57 USD |
| Amazon VPC | NAT Gateway, direcciones IPv4 y transferencia de datos | 55,99 USD |
| **Total mensual** | | **158,89 USD** |

El resultado de la estimación es el siguiente:

- Coste inicial: 0,00 USD.
- Coste mensual: 158,89 USD.
- Coste anual: 1.906,68 USD.

#### <ins>Justificación de los costes</ins>

Uno de los mayores gastos de la infraestructura corresponde a la parte de red, principalmente por el NAT Gateway y las direcciones IP públicas.

He decidido utilizar un único NAT Gateway en la zona de disponibilidad A para reducir el coste. Aunque disponer de uno en cada zona mejoraría la disponibilidad de la salida a Internet, también aumentaría el precio mensual.

En la calculadora aparecen algunos campos obligatorios relacionados con el NAT Gateway regional. Sin embargo, este recurso no forma parte de mi diseño y su coste aparece como 0,00 USD.

La base de datos también supone una parte importante del presupuesto debido a la configuración Multi-AZ. Considero que este gasto está justificado, ya que permite disponer de una instancia de respaldo en caso de que falle la principal.

Otros elementos como las subredes, las tablas de rutas, los grupos de seguridad y el Auto Scaling Group no tienen un coste fijo adicional por su creación.

#### <ins>Enlace y captura de la estimación</ins>

La estimación completa se puede consultar en el siguiente enlace:

[Consultar estimación en AWS Pricing Calculator](https://calculator.aws/#/estimate?id=41aee783d7915749885f36cc23efa6caf6ce45fe)

![Estimación de costes de la infraestructura AWS](AWScostes/estimacion-costes-aws.png.png)

#### <ins>Conclusión de la estimación</ins>

El coste aproximado de mantener la infraestructura funcionando durante todo el mes sería de 158,89 USD.

Este precio podría variar dependiendo del número de usuarios, la cantidad de datos almacenados y el tráfico que reciba la aplicación. También podría aumentar si el Auto Scaling Group necesita crear más instancias EC2, ya que el cálculo se ha realizado con dos instancias funcionando de forma habitual.

Esta estimación no incluye impuestos ni posibles descuentos o créditos de AWS Academy. Su finalidad es conocer cuánto costaría mantener esta arquitectura en un entorno real.

## Fase 2. Capa de red y seguridad

## Fase 3. Capa de datos y despliegue de Odoo

## Fase 4. Presentación, Auto Scaling y alta disponibilidad
