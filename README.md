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

Pendiente de desarrollar.

### 2.3. Arquitectura de tres capas

Pendiente de desarrollar.

### 2.4. Comparación de arquitecturas

Pendiente de desarrollar.

## 3. Componentes de AWS

Pendiente de desarrollar.

## 4. Diseño de la infraestructura

### 4.1. Diagrama de arquitectura

Pendiente de desarrollar.

### 4.2. Plan de direccionamiento IP

Pendiente de desarrollar.

### 4.3. Tablas de rutas

Pendiente de desarrollar.

### 4.4. Grupos de seguridad

Pendiente de desarrollar.

### 4.5. Persistencia de datos: Amazon EFS y Amazon RDS

Pendiente de desarrollar.

### 4.6. Estimación de costes

Pendiente de desarrollar.

## 5. Desarrollo de la actividad

### Fase 1. Análisis, diseño y documentación

Pendiente de desarrollar.

### Fase 2. Capa de red y seguridad

Pendiente de desarrollar.

### Fase 3. Capa de datos y primera instancia de Odoo

Pendiente de desarrollar.

### Fase 4. Presentación, Auto Scaling y pruebas de alta disponibilidad

Pendiente de desarrollar.

## 6. Evidencias

Se incorporarán las capturas de pantalla correspondientes a cada fase del proyecto.

## 7. Conclusiones

Pendiente de desarrollar.

## 8. Referencias y documentación

- [AWS Documentation](https://docs.aws.amazon.com/)
- [Repositorio de referencia Odoo-Aws](https://github.com/santos-pardos/Odoo-Aws/tree/main/07_3Tier_Ec2_Alb_Asg_Rds)
- [Odoo 19 Documentation](https://www.odoo.com/documentation/19.0/)
- [AWS Pricing Calculator](https://calculator.aws/)
