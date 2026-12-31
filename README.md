# AA1-odoo-aws-3capas
Despliegue de Odoo 19 en AWS mediante una arquitectura de tres capas en alta disponibilidad.
## Fase 1. Análisis, diseño y documentación

### 1.1. Introducción y objetivos

Este proyecto consiste en diseñar y desplegar una infraestructura en AWS para alojar Odoo 19, un ERP que permite gestionar diferentes actividades de una empresa, como las ventas, la facturación y el inventario.

Actualmente, la empresa de distribución de Zaragoza tiene Odoo instalado en un único servidor. El problema de esta instalación es que, si el servidor falla, los trabajadores dejan de tener acceso a la aplicación y la empresa no puede continuar facturando.

Para solucionar este problema, se plantea migrar Odoo a AWS utilizando una arquitectura de tres capas en alta disponibilidad. Con esta arquitectura se separará el acceso de los usuarios, la ejecución de la aplicación y el almacenamiento de los datos.

La infraestructura estará distribuida en dos zonas de disponibilidad para reducir el impacto de posibles fallos. También contará con un sistema de escalado automático que permitirá adaptar el número de servidores a la demanda de la aplicación.

#### Objetivos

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

#### Capa de presentación

Es la parte de la infraestructura con la que se comunican los usuarios desde Internet.

En esta capa se encuentra el balanceador de carga (ALB), que recibe las peticiones de los usuarios y las reparte entre los servidores de Odoo.

También se encuentran los recursos necesarios para gestionar las conexiones con Internet y el acceso administrativo a los servidores privados, como el Internet Gateway, el NAT Gateway y el Bastion Host.

Los usuarios accederán a Odoo a través del balanceador, sin conectarse directamente a los servidores donde está instalada la aplicación.

#### Capa de aplicación

Es la capa donde se ejecuta Odoo. Para ello, voy a utilizar instancias EC2 con Ubuntu y Docker.

Estas instancias estarán en subredes privadas y no tendrán una IP pública, por lo que los usuarios no podrán acceder directamente a ellas desde Internet.

El número de instancias estará controlado por un Auto Scaling Group. Si aumenta la carga de trabajo, se podrán crear más servidores. Si una instancia falla, se podrá sustituir automáticamente por otra.

También se utilizará Amazon EFS para que todas las instancias de Odoo puedan acceder a los mismos archivos y sesiones.

#### Capa de datos

Es la capa donde se guarda la información de Odoo, como los productos, los clientes, las facturas y las ventas.

Para almacenar estos datos voy a utilizar una base de datos PostgreSQL mediante Amazon RDS.

La base de datos estará configurada en modo Multi-AZ. Esto significa que habrá una instancia principal y otra de respaldo en una zona de disponibilidad diferente. Si falla la principal, RDS podrá realizar el cambio a la de respaldo de forma automática.

Esta capa estará en subredes privadas y solo permitirá conexiones desde los servidores de aplicación.

#### Funcionamiento de la arquitectura

Cuando un usuario entra en Odoo desde su navegador, la petición llega al balanceador de carga. El balanceador selecciona una de las instancias disponibles y le envía la petición.

Si Odoo necesita consultar o guardar información, se conecta a PostgreSQL. Si necesita acceder a un archivo adjunto o a una sesión, utiliza EFS.

Una vez procesada la petición, la respuesta vuelve al usuario a través del balanceador.

### 1.3. Comparación de arquitecturas

Antes de diseñar la infraestructura, es importante conocer las diferencias entre una arquitectura monolítica, una de dos capas y una de tres capas.

#### Arquitectura monolítica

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

#### Arquitectura de dos capas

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

#### Arquitectura de tres capas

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

#### Tabla comparativa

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

#### Elección de la arquitectura

La arquitectura de tres capas es la que mejor se adapta a las necesidades de la empresa en este caso.

El principal problema de la instalación actual es que depende de un único servidor. Con el diseño propuesto, si una instancia de Odoo falla, las demás pueden seguir atendiendo las peticiones de los usuarios.

Aunque esta arquitectura es más cara y requiere más trabajo de configuración, permite mejorar la disponibilidad de Odoo y adaptar la infraestructura si la empresa crece.

### 1.4. Componentes de la infraestructura

Para llevar a cabo el proyecto voy a utilizar diferentes servicios de AWS. Cada uno cumple una función dentro de la infraestructura.

#### Amazon VPC

Una VPC (Virtual Private Cloud) es una red virtual privada dentro de AWS.

En ella voy a crear todos los recursos necesarios para el proyecto. Tendrá un rango de direcciones IP de 10.100.0.0/16, que se dividirá en varias subredes para organizar las tres capas.

#### Zonas de disponibilidad (AZ)

Las zonas de disponibilidad son ubicaciones independientes dentro de una misma región de AWS.

Voy a repartir los recursos entre dos zonas de disponibilidad, A y B. De esta forma, un fallo en una de las zonas no tiene por qué afectar a toda la infraestructura.

#### Subredes

Las subredes sirven para dividir una red en partes más pequeñas y organizar mejor los recursos.

En este proyecto se crearán seis subredes:

- Dos subredes públicas para la capa de presentación.
- Dos subredes privadas para la capa de aplicación.
- Dos subredes privadas para la capa de datos.

Cada capa tendrá una subred en cada zona de disponibilidad.

#### Internet Gateway (IGW)

El Internet Gateway permite conectar la VPC con Internet.

Las subredes públicas tendrán una ruta hacia este componente. Esto permitirá que los recursos públicos puedan comunicarse con Internet, siempre que tengan la configuración de red y seguridad necesaria.

#### NAT Gateway

El NAT Gateway sirve para que los servidores privados puedan conectarse a Internet sin estar expuestos directamente.

En mi caso, lo necesito para que las instancias de Odoo puedan instalar paquetes, descargar actualizaciones y obtener la imagen de Docker.

Voy a utilizar un único NAT Gateway en la subred pública de la zona A para reducir costes. El inconveniente es que, si falla este componente o su zona de disponibilidad, los servidores privados pueden perder su salida a Internet.

#### Bastion Host

El Bastion Host es un servidor que sirve como punto de acceso a las instancias privadas.

Como los servidores de Odoo no tendrán una IP pública, utilizaré el bastion para conectarme a ellos mediante SSH y realizar tareas de administración.

Estará situado en una subred pública y solo permitirá conexiones SSH desde mi IP pública.

#### Application Load Balancer (ALB)

El ALB es un balanceador de carga que recibe las peticiones de los usuarios y las reparte entre las instancias de Odoo.

Estará asociado a las dos subredes públicas y permitirá que los usuarios accedan a la aplicación desde una misma dirección, independientemente del número de servidores que estén funcionando.

Si una instancia falla y las demás están disponibles, el balanceador enviará las peticiones a las que funcionan correctamente.

#### Target Group

El Target Group es el grupo de servidores al que el balanceador puede enviar las peticiones.

En este caso, estará formado por las instancias EC2 que ejecutan Odoo.

Para comprobar el estado de cada instancia se utilizarán los health checks. Estas comprobaciones se realizarán sobre la ruta /web/login de Odoo.

Así, el balanceador podrá detectar qué instancias están funcionando correctamente.

#### Launch Template

El Launch Template es una plantilla que guarda la configuración necesaria para crear una instancia EC2.

En ella se indicará el sistema operativo, el tipo de instancia, el grupo de seguridad y el script que se ejecutará al iniciar el servidor.

Esto permite crear nuevas instancias de Odoo sin tener que configurarlas manualmente cada vez.

#### Auto Scaling Group (ASG)

El Auto Scaling Group se encarga de gestionar el número de instancias EC2.

Si aumenta la carga de trabajo, puede crear nuevas instancias. Si disminuye, puede eliminar las que ya no sean necesarias.

También permite sustituir las instancias que fallen y repartir los servidores entre las dos zonas de disponibilidad.

#### Amazon EC2

Amazon EC2 es un servicio que permite crear servidores virtuales en AWS.

Voy a utilizar instancias EC2 con Ubuntu para ejecutar Odoo mediante Docker. Estas instancias estarán en las subredes privadas de aplicación.

También utilizaré una instancia EC2 como Bastion Host, situada en una subred pública.

#### Docker

Docker permite ejecutar aplicaciones dentro de contenedores.

En este proyecto voy a utilizar la imagen oficial de Odoo 19 (odoo:19.0), de forma que todas las instancias puedan ejecutar la misma versión de la aplicación.

Esto facilita la instalación de Odoo y permite crear nuevos servidores con la misma configuración.

#### Amazon EFS

Amazon EFS (Elastic File System) es un sistema de almacenamiento de archivos que puede ser utilizado por varias instancias al mismo tiempo.

Lo utilizaré para guardar los archivos adjuntos y las sesiones de Odoo. Este almacenamiento estará disponible en el directorio /var/lib/odoo del contenedor.

De esta forma, si se elimina una instancia de Odoo, los archivos seguirán estando disponibles para las demás.

#### Amazon RDS for PostgreSQL Multi-AZ

Amazon RDS es un servicio que permite utilizar bases de datos sin tener que instalar y administrar manualmente el servidor de base de datos.

Voy a utilizar PostgreSQL porque es el sistema de base de datos que utiliza Odoo.

La configuración será Multi-AZ, por lo que habrá una instancia principal y otra de respaldo en una zona de disponibilidad diferente.

Los datos se replicarán de forma síncrona entre ambas. Si falla la instancia principal, RDS realizará automáticamente el cambio a la de respaldo. Durante este cambio puede haber una breve interrupción del servicio.

La base de datos estará en subredes privadas y solo permitirá conexiones desde las instancias de Odoo.

#### Security Groups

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

### 1.6. Plan de direccionamiento y tablas de rutas

### 1.7. Grupos de seguridad

### 1.8. Persistencia de datos

### 1.9. Estimación de costes

## Fase 2. Capa de red y seguridad

## Fase 3. Capa de datos y despliegue de Odoo

## Fase 4. Presentación, Auto Scaling y alta disponibilidad
