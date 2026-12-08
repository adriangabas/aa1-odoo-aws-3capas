# Despliegue de Odoo 19 en AWS – Arquitectura de 3 capas

**Actividad de Aprendizaje 1 – Cloud 2**

**Curso:** 2026-2027  
**Ciclo:** 2.º Desarrollo de Aplicaciones Multiplataforma (DAM)  
**Centro:** Centro San Valero  
**Alumno:** Adrián Gabás Andreu

---

## 1. Introducción

En esta actividad se realizará el despliegue del ERP Odoo 19 en Amazon Web Services (AWS), utilizando una arquitectura de tres capas con alta disponibilidad.

El objetivo es construir una infraestructura cloud capaz de mantener el funcionamiento de la aplicación ante posibles fallos, permitir el escalado automático de los servidores y garantizar la persistencia de los datos.

El proyecto se desarrollará utilizando los servicios de AWS Academy y se documentará mediante este repositorio de GitHub.

## 2. Análisis de arquitecturas

### 2.1. Arquitectura monolítica

Una arquitectura monolítica es un modelo en el que los principales componentes de una aplicación se encuentran instalados y funcionan dentro de un mismo servidor. En este modelo, la aplicación, la base de datos y el almacenamiento están centralizados en una única máquina.

Por ejemplo, una empresa puede utilizar Odoo para gestionar sus ventas, facturación e inventario, teniendo todos estos servicios instalados en un único servidor.

**Funcionamiento:**

Cuando un usuario realiza una petición desde su navegador, el servidor recibe la solicitud, ejecuta la aplicación, consulta o modifica la base de datos y devuelve el resultado. Todas estas operaciones dependen del mismo servidor.

**Ventajas:**

- Instalación y configuración relativamente sencillas.
- Menor complejidad inicial.
- Administración centralizada.
- Menor coste inicial de infraestructura.

**Inconvenientes:**

- Si el servidor falla, toda la aplicación deja de estar disponible.
- Los recursos del servidor son compartidos por todos los componentes.
- El crecimiento de la aplicación obliga a ampliar los recursos de toda la máquina.
- Existe un único punto de fallo, lo que reduce la disponibilidad del sistema.

**Aplicación al escenario planteado:**

En el escenario de esta actividad, la empresa dispone de Odoo instalado en un único servidor. Si este servidor deja de funcionar, la empresa no puede continuar realizando sus operaciones de facturación e inventario. Por este motivo, se plantea migrar la infraestructura a AWS mediante una arquitectura distribuida en tres capas y con alta disponibilidad.

### 2.2. Arquitectura de dos capas

Una arquitectura de dos capas divide una aplicación en dos partes principales: la capa de aplicación y la capa de datos. Cada una puede ejecutarse en un servidor o servicio independiente.

**Primera capa: aplicación**

Contiene el servidor donde se ejecuta Odoo. Es el encargado de recibir las peticiones de los usuarios, procesar las operaciones y comunicarse con la base de datos.

**Segunda capa: datos**

Contiene la base de datos, que almacena la información de la aplicación. En este proyecto se utilizaría PostgreSQL mediante Amazon RDS.

**Funcionamiento:**

Cuando un usuario accede a Odoo, el servidor de aplicación recibe su petición y realiza las consultas necesarias a la base de datos. PostgreSQL devuelve la información solicitada y Odoo procesa el resultado antes de mostrarlo al usuario.

**Ventajas:**

- Separa la aplicación de la base de datos.
- Permite administrar los recursos de cada capa de forma independiente.
- Facilita el mantenimiento y la organización de la infraestructura.
- Permite ampliar los recursos de la base de datos sin tener que modificar necesariamente el servidor de aplicación.

**Inconvenientes:**

- Requiere configurar correctamente la comunicación entre los servidores.
- La aplicación sigue dependiendo de sus servidores de aplicación.
- Si falla la única instancia que ejecuta Odoo, los usuarios pierden el acceso.
- La separación de componentes no garantiza por sí sola la alta disponibilidad.

**Aplicación a AWS:**

Un ejemplo sería utilizar una instancia Amazon EC2 para ejecutar Odoo y Amazon RDS para alojar PostgreSQL. Ambos servicios estarían separados y se comunicarían mediante la red privada de AWS.


### 2.3. Arquitectura de tres capas

Una arquitectura de tres capas divide una aplicación en tres partes independientes: presentación, aplicación y datos. Cada capa tiene una función específica y se comunica con las demás para permitir el funcionamiento del sistema.

En esta actividad se utilizará esta arquitectura para desplegar Odoo 19 en AWS con alta disponibilidad.

**Primera capa: presentación (pública)**

Es la capa que permite a los usuarios acceder a la aplicación desde Internet. Está formada por un Internet Gateway, un Application Load Balancer (ALB), un NAT Gateway y una instancia Bastion Host.

El ALB recibe las peticiones HTTP de los usuarios y las distribuye entre las instancias de Odoo que se encuentran disponibles. El NAT Gateway permite que los servidores privados inicien conexiones hacia Internet y el Bastion Host permite administrar las instancias privadas mediante SSH.

**Segunda capa: aplicación (privada)**

Es la encargada de ejecutar Odoo 19 y procesar las operaciones solicitadas por los usuarios. Está formada por instancias Amazon EC2 con Ubuntu y Docker, gestionadas mediante un Auto Scaling Group (ASG).

Las instancias se distribuyen entre dos zonas de disponibilidad y no tienen dirección IP pública. El ASG mantiene un mínimo de dos instancias y puede ampliar o reducir su número según las necesidades de la aplicación.

Además, se utiliza Amazon EFS como almacenamiento compartido para conservar los adjuntos y las sesiones de Odoo, permitiendo que todas las instancias accedan a los mismos archivos.

**Tercera capa: datos (privada)**

Es la encargada de almacenar la información de Odoo. Para ello se utiliza Amazon RDS for PostgreSQL con configuración Multi-AZ.

RDS mantiene una instancia principal y una instancia standby en otra zona de disponibilidad. Si se produce un fallo en la instancia principal, AWS puede realizar una conmutación automática hacia la instancia standby.

**Funcionamiento de la arquitectura:**

1. El usuario accede a Odoo desde su navegador.
2. El Application Load Balancer recibe la petición.
3. El ALB la dirige a una instancia EC2 disponible que ejecuta Odoo mediante Docker.
4. Odoo procesa la operación y se comunica con Amazon RDS cuando necesita consultar o guardar información.
5. Los archivos adjuntos y las sesiones se almacenan en Amazon EFS, compartido por todas las instancias.
6. Finalmente, Odoo devuelve la respuesta al usuario a través del balanceador.

**Ventajas:**

- Alta disponibilidad mediante la distribución de los recursos entre dos zonas de disponibilidad.
- Escalabilidad automática de los servidores de aplicación.
- Mayor seguridad al mantener las capas de aplicación y datos en subredes privadas.
- Persistencia de los datos mediante Amazon EFS y Amazon RDS.
- Mayor tolerancia a fallos gracias al Auto Scaling Group y a RDS Multi-AZ.
- Separación de responsabilidades entre las diferentes capas.

**Inconvenientes:**

- Mayor complejidad de configuración y administración.
- Mayor número de servicios que requieren supervisión.
- Coste de infraestructura superior al de una arquitectura monolítica.
- Necesidad de configurar correctamente las comunicaciones y los permisos entre las diferentes capas.

Esta arquitectura permite solucionar el problema planteado en el escenario de la actividad, evitando depender de un único servidor y proporcionando una infraestructura preparada para soportar fallos y aumentos de carga.

### 2.4. Comparación de arquitecturas

Las tres arquitecturas presentan diferencias importantes en cuanto a organización, escalabilidad, disponibilidad, seguridad y complejidad.

| Característica | Monolítica | Dos capas | Tres capas |
|---|---|---|---|
| Organización | Todos los componentes en un servidor | Aplicación y base de datos separadas | Presentación, aplicación y datos separadas |
| Escalabilidad | Limitada | Permite ampliar las capas por separado | Mayor flexibilidad para escalar los componentes |
| Seguridad | Menor aislamiento | Mejor separación de los datos | Mayor segmentación de la infraestructura |
| Disponibilidad | Depende de un único servidor | Depende de la configuración de redundancia | Permite implementar alta disponibilidad |
| Complejidad | Baja | Media | Alta |
| Coste de infraestructura | Generalmente menor | Intermedio | Generalmente superior |

**Valoración de las arquitecturas:**

La arquitectura monolítica es sencilla de instalar y administrar, pero presenta limitaciones cuando la aplicación crece y existe una dependencia de un único servidor.

La arquitectura de dos capas mejora la organización al separar la aplicación de la base de datos. Esto facilita su mantenimiento y permite gestionar los recursos de ambas partes de forma independiente. Sin embargo, si solamente existe una instancia de aplicación, sigue habiendo un punto único de fallo.

La arquitectura de tres capas ofrece una mayor separación de responsabilidades y permite incorporar mecanismos de alta disponibilidad y escalabilidad. Su principal inconveniente es que requiere una configuración y administración más complejas, además de una mayor inversión en infraestructura.

**Arquitectura elegida para el proyecto:**

Para el despliegue de Odoo 19 en AWS se ha elegido una arquitectura de tres capas porque es la que mejor se adapta a las necesidades de la empresa planteada en el escenario.

Esta solución permite distribuir las instancias de aplicación entre dos zonas de disponibilidad, utilizar un Application Load Balancer para repartir las peticiones, gestionar las instancias mediante Auto Scaling Group y mantener la base de datos mediante Amazon RDS PostgreSQL en configuración Multi-AZ.

De esta manera, se consigue una infraestructura más preparada para soportar fallos, mantener el servicio disponible y adaptarse a los cambios de carga.

## 3. Componentes de AWS

### 3.1. VPC, zonas de disponibilidad y subredes

**VPC (Virtual Private Cloud)**

Una VPC es una red virtual privada dentro de AWS que permite desplegar y organizar los recursos de una infraestructura cloud.

En este proyecto se utilizará una VPC denominada `odoo-vpc`, con el rango de direcciones IP `10.100.0.0/16`. Dentro de ella se crearán las subredes necesarias para separar los recursos según su función.

**Zonas de disponibilidad (Availability Zones)**

Son ubicaciones físicas independientes dentro de una región de AWS. Permiten distribuir los recursos entre diferentes zonas para mejorar la disponibilidad de la infraestructura.

En este proyecto se utilizarán dos zonas de disponibilidad, AZ A y AZ B, distribuyendo los recursos entre ambas para evitar depender de una única zona.

**Subredes (Subnets)**

Son divisiones de una VPC que permiten organizar los recursos y controlar su conectividad mediante las tablas de rutas.

Se crearán seis subredes, tres en cada zona de disponibilidad:

| Subred | CIDR | Zona | Tipo |
|---|---|---|---|
| odoo-public-a | 10.100.1.0/24 | AZ A | Pública |
| odoo-public-b | 10.100.2.0/24 | AZ B | Pública |
| odoo-app-a | 10.100.3.0/24 | AZ A | Privada de aplicación |
| odoo-app-b | 10.100.4.0/24 | AZ B | Privada de aplicación |
| odoo-data-a | 10.100.5.0/24 | AZ A | Privada de datos |
| odoo-data-b | 10.100.6.0/24 | AZ B | Privada de datos |

Las subredes públicas alojarán los recursos de acceso y conectividad con Internet. Las subredes privadas de aplicación contendrán las instancias EC2 que ejecutan Odoo y las subredes privadas de datos estarán destinadas a la base de datos RDS.

Esta distribución permite separar las diferentes capas de la infraestructura y mejorar su seguridad y disponibilidad.
### 3.2. Internet Gateway (IGW)

El Internet Gateway es un componente de AWS que permite la comunicación entre una VPC e Internet.

En este proyecto se asociará un Internet Gateway a la VPC `odoo-vpc`. Se utilizará para proporcionar conectividad a los recursos ubicados en las subredes públicas, siempre que tengan configuradas las rutas y los permisos necesarios.

Por ejemplo, permitirá que el Application Load Balancer reciba peticiones de los usuarios desde Internet y que el Bastion Host pueda recibir conexiones SSH desde nuestra dirección IP pública.

### 3.3. NAT Gateway

El NAT Gateway permite que los recursos ubicados en subredes privadas inicien conexiones hacia Internet sin estar expuestos directamente a conexiones entrantes iniciadas desde Internet.

En esta infraestructura se utilizará para proporcionar salida a Internet a las instancias EC2 privadas que ejecutan Odoo.

Esta conectividad es necesaria durante la instalación para descargar paquetes, instalar Docker y obtener la imagen de Odoo 19.

Se creará un único NAT Gateway en la subred pública de la AZ A, asociado a una dirección IP elástica, tal como indica el enunciado.

Una limitación de esta configuración es que, si falla la zona de disponibilidad donde se encuentra el NAT Gateway, las instancias privadas que dependan de él pueden perder su salida a Internet.

### 3.4. Bastion Host

El Bastion Host es una instancia que actúa como punto de acceso intermedio para administrar servidores ubicados en subredes privadas mediante SSH.

En este proyecto se creará una instancia Amazon EC2, por ejemplo, de tipo `t3.micro` con Amazon Linux 2023, ubicada en la subred pública de la AZ A.

Desde nuestro ordenador nos conectaremos al Bastion Host mediante SSH y, posteriormente, accederemos desde él a las instancias privadas de Odoo.

Para proteger el acceso, el grupo de seguridad del Bastion Host permitirá conexiones SSH por el puerto 22 únicamente desde nuestra dirección IP pública.

De esta forma, podremos administrar las instancias privadas sin necesidad de asignarles direcciones IP públicas.
### 3.5. Application Load Balancer (ALB)

El Application Load Balancer es un servicio de AWS que permite distribuir las peticiones de los usuarios entre diferentes servidores de aplicación.

En este proyecto se utilizará para recibir las conexiones HTTP de los usuarios y repartirlas entre las instancias EC2 que ejecutan Odoo 19.

Se configurará como internet-facing, ubicado en las dos subredes públicas de la VPC (`odoo-public-a` y `odoo-public-b`), con el grupo de seguridad `SG-ALB` y un listener HTTP en el puerto 80.

Los usuarios accederán a Odoo mediante el nombre DNS público del balanceador, evitando conectarse directamente a las instancias EC2.

### 3.6. Target Group y Health Checks

El Target Group es el grupo que contiene los servidores de destino a los que el Application Load Balancer puede enviar las peticiones.

En esta actividad se utilizará un Target Group de tipo instancia, con protocolo HTTP y puerto 80, asociado a las instancias EC2 que ejecutan Odoo.

Además, se configurará un Health Check para comprobar periódicamente que las instancias responden correctamente.

La configuración será:

| Parámetro | Valor |
|---|---|
| Protocol | HTTP |
| Port | Traffic port |
| Path | /web/login |
| Success codes | 200-399 |

Si una instancia deja de superar las comprobaciones de salud, el balanceador deja de enviarle nuevas peticiones mientras permanezca en estado `Unhealthy`.

De esta forma, el ALB distribuye el tráfico entre las instancias que están funcionando correctamente y contribuye a mantener la disponibilidad de Odoo.

### 3.7. Amazon EC2

Amazon EC2 es un servicio de AWS que permite crear y utilizar servidores virtuales en la nube.

En este proyecto se utilizarán instancias EC2 para ejecutar Odoo 19. Estas instancias utilizarán Ubuntu Server 24.04 LTS, Docker y el grupo de seguridad `SG-EC2`.

Se ubicarán en las subredes privadas de aplicación de las dos zonas de disponibilidad y no tendrán direcciones IP públicas.

El enunciado propone utilizar instancias de tipo `t3.small` o `t3.medium`.

### 3.8. Docker

Docker es una plataforma que permite ejecutar aplicaciones dentro de contenedores, incluyendo sus dependencias y configuración necesaria.

En esta actividad se utilizará para ejecutar Odoo 19 mediante la imagen oficial `odoo:19.0` en las instancias EC2.

El uso de Docker permite mantener una configuración homogénea entre los diferentes servidores y facilita la instalación y sustitución de las instancias.

Los datos persistentes de Odoo no dependerán únicamente del contenedor, ya que se utilizarán Amazon EFS y Amazon RDS para almacenar los archivos y la información de la aplicación.

### 3.9. Launch Template

El Launch Template o plantilla de lanzamiento contiene la configuración necesaria para crear nuevas instancias EC2.

En este proyecto incluirá la imagen Ubuntu Server 24.04 LTS, el tipo de instancia, el grupo de seguridad `SG-EC2` y el script de inicialización mediante User Data.

Se utilizará el script `odoo_ec2_02_y_siguientes.sh`, proporcionado por el profesor, para configurar las nuevas instancias que cree el Auto Scaling Group.

### 3.10. Auto Scaling Group (ASG)

El Auto Scaling Group es un servicio de AWS que permite gestionar automáticamente el número de instancias EC2 que necesita una aplicación.

En esta actividad se configurará para mantener dos instancias Odoo como capacidad deseada, con un mínimo de dos y un máximo de cuatro.

Las instancias se distribuirán entre las dos subredes privadas de aplicación y se asociarán al Target Group del Application Load Balancer.

Se configurarán las comprobaciones de salud de tipo ELB y una política de escalado basada en seguimiento de objetivo (Target Tracking), utilizando como referencia una utilización media de CPU del 50 %.

El ASG permite sustituir instancias que dejan de funcionar correctamente y aumentar o reducir el número de servidores según las necesidades de la aplicación.

### 3.11. Amazon EFS (Elastic File System)

Amazon EFS es un servicio de almacenamiento de archivos compartido que permite que varias instancias EC2 accedan al mismo sistema de ficheros.

En este proyecto se utilizará para almacenar los archivos adjuntos y las sesiones de Odoo, evitando que cada instancia tenga que guardar estos datos de forma independiente.

Se creará un sistema de archivos EFS dentro de la VPC, con un punto de montaje en cada una de las dos subredes privadas de aplicación.

Se utilizará el grupo de seguridad `SG-EFS`, que permitirá conexiones NFS por el puerto 2049 únicamente desde el grupo de seguridad `SG-EC2`.

El sistema de archivos se montará en las instancias como `/var/lib/odoo` dentro del contenedor.

De esta forma, todas las instancias del Auto Scaling Group podrán acceder a los mismos archivos, manteniendo la persistencia cuando se sustituyan o añadan servidores.

### 3.12. Amazon RDS for PostgreSQL (Multi-AZ)

Amazon RDS es un servicio gestionado de bases de datos relacionales que permite crear, administrar y mantener bases de datos sin tener que gestionar directamente toda la infraestructura del servidor.

En esta actividad se utilizará PostgreSQL para almacenar la información de Odoo, como usuarios, clientes, productos, pedidos y facturas.

La base de datos se desplegará en las subredes privadas de datos mediante un DB Subnet Group y no tendrá acceso público.

Se utilizará el grupo de seguridad `SG-Postgres`, que permitirá conexiones por el puerto 5432 únicamente desde las instancias de aplicación mediante el grupo `SG-EC2`.

**Configuración Multi-AZ:**

La base de datos contará con una instancia principal en una zona de disponibilidad y una instancia standby en otra zona diferente.

Amazon RDS mantiene la replicación síncrona entre ambas instancias. Si se produce un fallo en la principal, AWS puede realizar automáticamente un proceso de failover y promocionar la instancia standby.

La instancia standby no se utiliza para repartir las consultas de lectura, sino para proporcionar alta disponibilidad.

**Diferencia entre EFS y RDS:**

Amazon EFS almacena los archivos y documentos de Odoo, mientras que Amazon RDS PostgreSQL almacena la información estructurada de la aplicación.

Ambos servicios son necesarios para garantizar que los datos no dependan del disco local o del contenedor de una única instancia EC2.

### 3.13. Grupos de seguridad (Security Groups)

Los Security Groups son cortafuegos virtuales de AWS que permiten controlar el tráfico de red que entra y sale de los recursos de una infraestructura.

En este proyecto se crearán cinco grupos de seguridad para proteger las diferentes capas y controlar las comunicaciones entre sus componentes.

**1. SG-ALB**

Se asociará al Application Load Balancer y permitirá recibir conexiones HTTP por el puerto 80 desde cualquier dirección IP (`0.0.0.0/0`).

Esta regla es necesaria para que los usuarios puedan acceder a Odoo desde Internet.

**2. SG-Bastion**

Se asociará a la instancia Bastion Host y permitirá conexiones SSH por el puerto 22 únicamente desde nuestra dirección IP pública.

De esta forma, se restringe el acceso administrativo al servidor.

**3. SG-EC2**

Se asociará a las instancias EC2 que ejecutan Odoo mediante el Launch Template.

Permitirá dos conexiones de entrada:

- HTTP por el puerto 80 desde `SG-ALB`, para que el balanceador pueda enviar peticiones a Odoo.
- SSH por el puerto 22 desde `SG-Bastion`, para permitir la administración de las instancias privadas.

**4. SG-EFS**

Se asociará a los puntos de montaje de Amazon EFS.

Permitirá conexiones NFS por el puerto 2049 únicamente desde `SG-EC2`, ya que las instancias de aplicación necesitan acceder al almacenamiento compartido.

**5. SG-Postgres**

Se asociará a Amazon RDS PostgreSQL.

Permitirá conexiones por el puerto 5432 únicamente desde `SG-EC2`, para que los servidores Odoo puedan comunicarse con la base de datos.

**Tabla resumen de reglas de entrada:**

| Grupo de seguridad | Recurso | Protocolo / puerto | Origen |
|---|---|---|---|
| SG-ALB | ALB | HTTP 80 | 0.0.0.0/0 |
| SG-Bastion | Bastion Host | SSH 22 | Mi IP pública |
| SG-EC2 | Instancias Odoo | HTTP 80 | SG-ALB |
| SG-EC2 | Instancias Odoo | SSH 22 | SG-Bastion |
| SG-EFS | Puntos de montaje EFS | NFS 2049 | SG-EC2 |
| SG-Postgres | RDS PostgreSQL | PostgreSQL 5432 | SG-EC2 |

**Justificación del diseño de seguridad:**

La configuración se basa en el principio de mínimo privilegio, permitiendo únicamente las conexiones necesarias entre los diferentes componentes.

Se utilizan grupos de seguridad como origen de las reglas siempre que es posible, en lugar de utilizar rangos de direcciones IP. Esto permite encadenar los grupos de seguridad y mantener una configuración más flexible y segura.

Además, las instancias EC2 y la base de datos RDS permanecen en subredes privadas y no tienen acceso público directo.

## 4. Diseño de la infraestructura

### 4.1. Diagrama de arquitectura

![Diagrama de arquitectura AWS - Odoo 19](diagrama/Arquitectura_AWS_Odoo_19.drawio.png)

**Descripción de la arquitectura:**

El diagrama representa la infraestructura desplegada en AWS para alojar Odoo 19 mediante una arquitectura de tres capas con alta disponibilidad.

La infraestructura se distribuye en dos zonas de disponibilidad (us-east-1a y us-east-1b), dentro de una VPC propia, separando los recursos públicos, la capa de aplicación y la capa de datos.

Se incluyen los servicios de conectividad, balanceo de carga, escalado automático, almacenamiento compartido y base de datos con replicación Multi-AZ.

### 4.2. Plan de direccionamiento IP

La infraestructura se desplegará dentro de una VPC denominada `odoo-vpc`, con el rango de direcciones IP `10.100.0.0/16`.

La red estará distribuida entre dos zonas de disponibilidad, AZ A y AZ B, con un total de seis subredes. Cada subred tendrá un rango CIDR `/24` y estará destinada a una función específica.

**Distribución de subredes:**

| Nombre | CIDR | Zona de disponibilidad | Tipo | Recursos |
|---|---|---|---|---|
| odoo-public-a | 10.100.1.0/24 | AZ A | Pública | ALB, NAT Gateway y Bastion Host |
| odoo-public-b | 10.100.2.0/24 | AZ B | Pública | ALB |
| odoo-app-a | 10.100.3.0/24 | AZ A | Privada | Instancias EC2 de Odoo y montaje EFS |
| odoo-app-b | 10.100.4.0/24 | AZ B | Privada | Instancias EC2 de Odoo y montaje EFS |
| odoo-data-a | 10.100.5.0/24 | AZ A | Privada de datos | RDS principal |
| odoo-data-b | 10.100.6.0/24 | AZ B | Privada de datos | RDS standby |

Esta distribución permite separar los recursos según su función y mantenerlos repartidos entre dos zonas de disponibilidad.

Las subredes públicas alojarán los componentes que necesitan conectividad con Internet. Las subredes privadas de aplicación contendrán los servidores que ejecutan Odoo y las subredes de datos estarán reservadas para la base de datos.

### 4.3. Tablas de rutas

Las tablas de rutas permiten determinar hacia dónde se dirige el tráfico de red que sale de las subredes.

En esta infraestructura se utilizarán tres tablas de rutas diferentes, para separar la conectividad de las subredes públicas, las privadas de aplicación y las privadas de datos.

**1. Tabla de rutas pública (RT-PUBLIC)**

Estará asociada a las subredes `odoo-public-a` y `odoo-public-b`.

| Destino | Objetivo |
|---|---|
| 10.100.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

Esta tabla permite que los recursos de las subredes públicas se comuniquen con otros recursos de la VPC y puedan enviar tráfico hacia Internet a través del Internet Gateway.

**2. Tabla de rutas de aplicación (RT-APP)**

Estará asociada a las subredes `odoo-app-a` y `odoo-app-b`.

| Destino | Objetivo |
|---|---|
| 10.100.0.0/16 | Local |
| 0.0.0.0/0 | NAT Gateway |

Esta tabla permite que las instancias EC2 privadas puedan iniciar conexiones hacia Internet a través del NAT Gateway, por ejemplo, para instalar paquetes, descargar Docker y obtener la imagen de Odoo 19.

**3. Tabla de rutas de datos (RT-DATA)**

Estará asociada a las subredes `odoo-data-a` y `odoo-data-b`.

| Destino | Objetivo |
|---|---|
| 10.100.0.0/16 | Local |

Esta tabla no tendrá ninguna ruta hacia Internet. Su finalidad es mantener las subredes de datos aisladas de la conectividad directa con Internet.

**Resumen de las tablas de rutas:**

| Tabla | Subredes asociadas | Salida predeterminada |
|---|---|---|
| RT-PUBLIC | Pública A y B | Internet Gateway |
| RT-APP | Aplicación A y B | NAT Gateway |
| RT-DATA | Datos A y B | Sin salida a Internet |

Las tres tablas mantienen la ruta local de la VPC, que permite la comunicación interna entre sus subredes.

Esta organización permite controlar la conectividad de cada capa y reducir la exposición de los recursos privados.


### 4.4. Persistencia de datos: Amazon EFS y Amazon RDS

En esta arquitectura es fundamental separar los datos de las instancias EC2 que ejecutan Odoo. No sería adecuado almacenar toda la información únicamente dentro de los contenedores Docker o en los discos locales de los servidores.

Las instancias están gestionadas mediante un Auto Scaling Group, por lo que pueden eliminarse, sustituirse o crearse nuevas instancias automáticamente. Si los datos dependieran del almacenamiento local de una instancia, podrían perderse al sustituirla y no estarían disponibles automáticamente en los demás servidores.

Para evitar este problema se utilizarán dos servicios de almacenamiento independientes:

**Amazon EFS:**

Se utilizará para almacenar los archivos adjuntos y las sesiones de Odoo. Al ser un sistema de archivos compartido, todas las instancias EC2 podrán acceder a los mismos archivos.

De esta forma, si una instancia deja de funcionar o es sustituida por el Auto Scaling Group, los archivos seguirán disponibles en EFS para las demás instancias y para las nuevas que se creen.

**Amazon RDS PostgreSQL:**

Se utilizará para almacenar la información estructurada de Odoo, como usuarios, clientes, productos, pedidos y facturas.

Al mantener la base de datos en un servicio independiente de las instancias EC2, la eliminación o sustitución de un servidor de aplicación no implica perder la información almacenada en PostgreSQL.

Además, se utilizará una configuración Multi-AZ para mejorar la disponibilidad de la base de datos mediante una instancia principal y otra standby en una zona de disponibilidad diferente.

**Conclusión:**

La utilización conjunta de Amazon EFS y Amazon RDS permite separar los archivos y la base de datos de los servidores que ejecutan Odoo.

Esto garantiza que la sustitución de instancias EC2 no dependa de la conservación de sus discos locales y permite que las nuevas instancias continúen trabajando con los datos existentes.

### 4.5. Estimación de costes

Se ha realizado una estimación de costes mediante AWS Pricing Calculator,
utilizando la región US East (N. Virginia).

| Servicio | Coste mensual |
|---|---:|
| Amazon EC2 | 124,67 USD |
| Amazon RDS PostgreSQL | 362,30 USD |
| Amazon EFS | 6,00 USD |
| Amazon VPC | 98,59 USD |
| Elastic Load Balancing | 16,49 USD |
| Amazon CloudWatch | 0,00 USD |
| **TOTAL** | **608,05 USD** |

- Coste mensual estimado: 608,05 USD.
- Coste anual estimado: 7.296,60 USD.
- Coste inicial: 0 USD.

Esta estimación es orientativa y puede variar según el uso real
de los servicios y el tráfico de la infraestructura.

## 5. Desarrollo de la actividad

### Fase 1. Análisis, diseño y documentación

En esta primera fase se analizó el proyecto y se definió la arquitectura necesaria para desplegar Odoo en AWS con alta disponibilidad.

Se realizaron las siguientes tareas:

- Análisis de los requisitos del proyecto.
- Diseño de una arquitectura de tres capas.
- Selección de los servicios de AWS necesarios.
- Definición de la región de despliegue (us-east-1).
- Planificación de la VPC y del direccionamiento IP.
- Elaboración del diagrama de arquitectura.
- Estimación de costes mediante AWS Pricing Calculator.
- Organización del repositorio de GitHub y de la documentación.

### Fase 2. Capa de red y seguridad

En esta fase se construyó la infraestructura de red sobre la que se desplegaría la aplicación.

Se realizaron las siguientes tareas:

- Creación de la VPC con direccionamiento 10.100.0.0/16.
- Configuración de DNS Hostnames y DNS Resolution.
- Creación de dos subredes públicas en diferentes zonas de disponibilidad.
- Creación de dos subredes privadas para la aplicación.
- Creación de dos subredes privadas para la capa de datos.
- Configuración del Internet Gateway.
- Creación del NAT Gateway y asignación de una Elastic IP.
- Creación y asociación de las tablas de rutas pública, de aplicación y de datos.
- Creación y configuración de los Security Groups para ALB, aplicación, Bastion Host, EFS y RDS.
- Configuración del acceso SSH mediante un Bastion Host.

### Fase 3. Capa de datos y primera instancia de Odoo

En esta fase se configuraron los servicios de almacenamiento y base de datos, además de desplegar la primera instancia de Odoo.

Se realizaron las siguientes tareas:

- Creación de un sistema de archivos EFS.
- Configuración de los puntos de montaje de EFS en las dos zonas de disponibilidad.
- Creación de una instancia de base de datos RDS PostgreSQL.
- Creación del DB Subnet Group utilizando las subredes privadas de datos.
- Configuración de los permisos de acceso a la base de datos.
- Preparación de la instancia EC2 para ejecutar Odoo.
- Configuración de Docker y despliegue de Odoo mediante contenedores.
- Configuración de la conexión con PostgreSQL y del almacenamiento persistente.
- Comprobación de los registros de inicialización mediante cloud-init.
- Verificación del funcionamiento de Odoo mediante su dirección IP privada.
- Realización de una prueba de persistencia de datos.

### Fase 4. Balanceador, Auto Scaling y pruebas de alta disponibilidad

En esta última fase se configuraron los mecanismos necesarios para distribuir el tráfico y mantener la disponibilidad de Odoo ante posibles fallos o aumentos de demanda.

Se realizaron las siguientes tareas:

- Creación de un Application Load Balancer (ALB).
- Configuración del Target Group y de las comprobaciones de estado (Health Checks).
- Creación de una Launch Template para desplegar las instancias EC2.
- Creación y configuración del Auto Scaling Group.
- Despliegue inicial de dos instancias EC2 en diferentes zonas de disponibilidad.
- Configuración de la capacidad deseada, mínima y máxima del grupo.
- Comprobación del estado saludable de las instancias registradas en el Target Group.
- Acceso a Odoo mediante el DNS público del balanceador.
- Realización de pruebas de funcionamiento, recuperación y escalado.
- Comprobación de que Odoo continúa funcionando cuando una instancia deja de estar disponible.
- Verificación del escalado de dos a tres instancias y posterior reducción.
- Comprobación de las restricciones de acceso público a las instancias y a la base de datos.

## 6. Evidencias

Las evidencias del proyecto se encuentran organizadas en carpetas según las diferentes fases de desarrollo. Se incluyen capturas de la configuración de la infraestructura, los servicios desplegados y las pruebas realizadas para comprobar su funcionamiento y disponibilidad.

### Fase 2. Capa de red y seguridad

| Evidencia | Captura |
|---|---|
| Configuración de la VPC | [odoo-vpc.png](evidencias/fase2/odoo-vpc.png) |
| Tabla de rutas pública | [enrutamiento-public.png](evidencias/fase2/enrutamiento-public.png) |
| Tabla de rutas de aplicación | [enrutamiento-app.png](evidencias/fase2/enrutamiento-app.png) |
| Tabla de rutas de datos | [enrutamiento-data.png](evidencias/fase2/enrutamiento-data.png) |
| Security Group del ALB | [odoo-alb-sg.png](evidencias/fase2/odoo-alb-sg.png) |
| Security Group de aplicación | [odoo-app-sg.png](evidencias/fase2/odoo-app-sg.png) |
| IP pública del Bastion Host | [odoo-bastion-ip-publica.png](evidencias/fase2/odoo-bastion-ip-publica.png) |
| Security Group del Bastion Host | [odoo-bastion-sg.png](evidencias/fase2/odoo-bastion-sg.png) |
| Security Group de EFS | [odoo-efs-sg.png](evidencias/fase2/odoo-efs-sg.png) |
| Security Group de RDS | [odoo-rds-sg.png](evidencias/fase2/odoo-rds-sg.png) |
| Conexión SSH al Bastion Host | [conexion-ssh-bastion.png](evidencias/fase2/conexion-ssh-bastion.png) |
| Reglas del Security Group de aplicación | [reglas de odoo-app-sg.png](evidencias/fase2/reglas%20de%20odoo-app-sg.png) |

### Fase 3. Capa de datos y primera instancia de Odoo

| Evidencia | Captura |
|---|---|
| Puntos de montaje de EFS en las dos AZ | [efs-puntos-montaje-dos-az.png](evidencias/fase3/efs-puntos-montaje-dos-az.png) |
| Logs de Docker | [docker-logs.png](evidencias/fase3/docker-logs.png) |
| Contenedores Docker en ejecución | [docker-ps.png](evidencias/fase3/docker-ps.png) |
| Finalización de cloud-init sin errores | [cloud-init-sin-errores.png](evidencias/fase3/cloud-init-sin-errores.png) |
| Inicialización de Odoo con IP privada | [odoo-init-ip-privada.png](evidencias/fase3/odoo-init-ip-privada.png) |
| DB Subnet Group de RDS | [odoo-db-subnet-group.png](evidencias/fase3/odoo-db-subnet-group.png) |
| Prueba 1: persistencia de datos | [prueba1-persistencia.png](evidencias/fase3/prueba1-persistencia.png) |

### Fase 4. Balanceador, Auto Scaling y pruebas de alta disponibilidad

| Evidencia | Captura |
|---|---|
| Target Group con destinos saludables en las dos AZ | [target-group-healthy-dos-az.png](evidencias/fase4/target-group-healthy-dos-az.png) |
| Balanceador de carga | [balanceador-carga.png](evidencias/fase4/balanceador-carga.png) |
| Creación del Auto Scaling Group | [creacion-autoscaling-group.png](evidencias/fase4/creacion-autoscaling-group.png) |
| Odoo independiente de la primera instancia | [odoo-independiente-primera-instancia.png](evidencias/fase4/odoo-independiente-primera-instancia.png) |
| Durante la recuperación | [durante-recuperacion.png](evidencias/fase4/durante-recuperacion.png) |
| Grupos de destino | [grupos-destino.png](evidencias/fase4/grupos-destino.png) |
| Prueba 2: actividad del ASG | [prueba2-actividad-asg.png](evidencias/fase4/prueba2-actividad-asg.png) |
| Prueba 2: Odoo sigue funcionando | [prueba2-odoo-sigue.png](evidencias/fase4/prueba2-odoo-sigue.png) |
| Prueba 2: instancia recuperada | [prueba2-recuperada.png](evidencias/fase4/prueba2-recuperada.png) |
| Prueba 3: tres destinos saludables | [prueba3-04-tg-3-healthy.png](evidencias/fase4/prueba3-04-tg-3-healthy.png) |
| Prueba 3: vuelta a dos instancias | [prueba3-05-vuelta-a-2.png](evidencias/fase4/prueba3-05-vuelta-a-2.png) |
| Prueba 3: actividad | [prueba3-actividad.png](evidencias/fase4/prueba3-actividad.png) |
| Prueba 3: escalado a tres instancias | [prueba3-escalado-3-instancias.png](evidencias/fase4/prueba3-escalado-3-instancias.png) |
| Prueba 4: estado inicial | [prueba4-01-antes-1b.png](evidencias/fase4/prueba4-01-antes-1b.png) |
| Prueba 4: reiniciando | [prueba4-03-reiniciando.png](evidencias/fase4/prueba4-03-reiniciando.png) |
| Prueba 4: después de la recuperación | [prueba4-04-despues-1a.png](evidencias/fase4/prueba4-04-despues-1a.png) |
| Prueba 4: eventos | [prueba4-05-eventos.png](evidencias/fase4/prueba4-05-eventos.png) |
| Prueba 4: Odoo funciona | [prueba4-odoo-funciona.png](evidencias/fase4/prueba4-odoo-funciona.png) |
| Prueba 5: instancia sin IP pública | [prueba5-01-sin-ip-publica.png](evidencias/fase4/prueba5-01-sin-ip-publica.png) |
| Prueba 5: RDS sin acceso público | [prueba5-02-rds-no-publica.png](evidencias/fase4/prueba5-02-rds-no-publica.png) |
| Prueba 5: conexión bloqueada | [prueba5-03-curl-bloqueado.png](evidencias/fase4/prueba5-03-curl-bloqueado.png) |
| Prueba 5: Security Group de aplicación | [prueba5-04-sg-app.png](evidencias/fase4/prueba5-04-sg-app.png) |
| Prueba 5: Security Group de RDS | [prueba5-05-sg-rds.png](evidencias/fase4/prueba5-05-sg-rds.png) |

## 7. Conclusiones

El desarrollo de este proyecto ha permitido desplegar una infraestructura en Amazon Web Services (AWS) para alojar Odoo 19 mediante una arquitectura de tres capas, separando la aplicación de la base de datos.

Durante el desarrollo se han utilizado diferentes servicios de AWS, como VPC, EC2, EFS, RDS, Application Load Balancer y Auto Scaling, aprendiendo a configurar y conectar los distintos componentes de una infraestructura cloud.

Uno de los aspectos más importantes ha sido la implementación de mecanismos de alta disponibilidad. La distribución de las instancias EC2 en dos zonas de disponibilidad, junto con el balanceador de carga y el grupo de Auto Scaling, permite mantener el servicio operativo ante determinados fallos y adaptar la capacidad de la infraestructura según las necesidades.

También se han realizado diferentes pruebas para comprobar el funcionamiento de la aplicación, la persistencia de los datos, la recuperación de instancias, el escalado y las restricciones de acceso a los recursos privados.

Por último, se ha documentado el proceso mediante capturas de pantalla, diagramas y estimaciones de costes, organizando las evidencias en un repositorio de GitHub.

En conclusión, el proyecto ha permitido poner en práctica los conocimientos adquiridos sobre servicios cloud, redes, seguridad, almacenamiento, bases de datos y alta disponibilidad, comprendiendo cómo diseñar y desplegar una infraestructura preparada para ofrecer un servicio fiable y escalable.

## 8. Referencias y documentación

- [AWS Documentation](https://docs.aws.amazon.com/)
- [Repositorio de referencia Odoo-Aws](https://github.com/santos-pardos/Odoo-Aws/tree/main/07_3Tier_Ec2_Alb_Asg_Rds)
- [Odoo 19 Documentation](https://www.odoo.com/documentation/19.0/)
- [AWS Pricing Calculator](https://calculator.aws/)
