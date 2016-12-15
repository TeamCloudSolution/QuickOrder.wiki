#  **Sobre este manual**
## Introducción
Este manual describe como hacer la instalación del sistema.

## Alcance y público
Orientado al personal que realiza la instalación de sistemas y deployment. 
Abarca los pasos de instalación, condiciones previas y herramientas necesarias.

## Historia de cambios
Rev.|	Fecha	     |   Autor	              |  Descripción   
----|   ------------ |   ------------         |  ------------ 
1.0 |	15/12/2016   |	Andrea Carranza Daza  |	Manual de instalación
1.0 |	15/12/2016   |	Ely Condori Guevara   |	Manual de instalación

# Overview del Sistema
## Introducción
Este sistema tiene como objetivo realizar pedidos mediante una carta digital.

## Condiciones previas

Antes de la instalación del sistema proceder con la ejecución de la instalación de base de datos Postgres.

## Requerimientos previos de Instalación

La siguiente lista muestra los requerimientos mínimos para el correcto funcionamiento del sistema.

*       4 Gb. de espacio en disco.
* 	4 Gb. De Memoria RAM.
* 	Sistema Operativo: Windows 2007.
* 	Navegador: Google Chrome.
*       Servidor Web: JBoss 6.0 EAP.
* 	Base de Datos: Postgres 9.0 en adelante.

## Instalación del Sistema	
### Pasos previos a la instalación
**hace referencia para el scrpit**

*       Instalar la base de datos 
*       Realizar la instalación de JBoss 6.0 EAP en la máquina donde se instalara el sistema.

### Instalación de Postgres 
* Descargar Postgres [Postgres](http://www.enterprisedb.com/products-services-training/pgdownload#windows)
* Instalar

### Instalación del JBoss

* Descargar el JBoss 6.0 [JBoss](http://blog.arungupta.me/jboss-eap-6-2-is-now-available-rbac-patching-administrative-audit-logging/)
* Ingrese a la consola de Windows al directorio de JBoss ![](data:image/png;base64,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)
* Directorio bin
* Ejecutar standalone.bat
* En un navegador ingresar a: http://localhost:8080 la cual tiene que cargar una pagina básica 
(por defecto el JBoss usara el puerto 8080 si dicho puerto esta ocupado, configurarlo manualmente)
* Agregar un usuario 
* Ejecutar add-user.bat
* Seleccionar a
* Ingresar usuario y contraseña
* Presionar enter
* Confirmación presionar 'y'
* Se detiene e reinicia el JBoss con standalone.bat
* Ingresar http://localhost:9990/console
pedira usuario y contraseña
ingresar al usuario que crearon
* 

## Creación de datasources DFP en JBoss 6 EAP
Esta conexión es necesario para acceso a la base de datos propia del sistema

Iniciamos el servidor de JBoss 6EAP por medio de la consola de comandos y ejecutando el archivo standalone.sh del directorio ..../bin. Una vez iniciado, ingresamos a la consola administrativa por medio del browser que tengamos instalado.

Abriendo la consola de administración de Jboss https://IP_SERVER:PUERTO_SERVER/console. Donde la dirección de IP usada, es la IP del servidor donde está instalado  JBoss 6 EAP el puerto es el designado al protocolo http, que por defecto es 8080 si no se ha modificado la configuración del servidor web. 









