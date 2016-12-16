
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

Antes de la instalación del sistema proceder con la ejecución de la instalación de base de datos PostgresSQL .

## Requerimientos previos de Instalación

La siguiente lista muestra los requerimientos mínimos para el correcto funcionamiento del sistema.

*       4 Gb. de espacio en disco.
* 	4 Gb. De Memoria RAM.
* 	Sistema Operativo: Windows 2007.
* 	Navegador: Google Chrome.
*       Servidor Web: JBoss 6.2 EAP.
* 	Base de Datos: PostgreSQL 9.0 en adelante.
*       java 1.6 o java 1.7

## Instalación del Sistema	
### Instalación de PostgreSQL 
* Si no cuenta con este Gestor de Base de Datos puede ingresar al siguiente 
enlace para descargarlo: [PostgreSQL ](http://www.enterprisedb.com/products-services-training/pgdownload#windows)

### Pasos previos a la instalación

*       Crear la BD en PostgreSQL con el nombre "heladeria_bambi"
*       Instalar la base de datos, puede descargar la base de datos del siguiente enlace: [SCRIPT](https://www.dropbox.com/sh/bs9l5yqz788vgo9/AAChBvO0iIVV3rXl_VTDgSLGa?dl=0)
*       Realizar la instalación de JBoss 6.0 EAP en la máquina donde se instalara el sistema.


### Instalación del JBoss

* Instalar JBoss 6.2, puede descargar JBoss 6.2 del siguiente enlace: https://goo.gl/Re2BRB
* Ingrese a la consola de Windows al directorio de JBoss/bin/ 
* Ejecutar standalone.bat
<img src="https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/7.jpg">
* En un navegador ingresar a: http://localhost:8080 la cual tiene que cargar una pagina básica 
(por defecto el JBoss usara el puerto 8080 si dicho puerto esta ocupado, configurarlo manualmente)
<img src="https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/8.jpg">

## Agregar un usuario 

* Detener el standalone presionando Ctrl+c confirmando con la 's'
* Ejecutar add-user.bat
* Seleccionar la opción (a)
* Ingresar usuario y contraseña
![](https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/usuario.JPG)
* Presionar enter
* Confirmar la creación del usuario presionando 'y' y luego confirmar los roles presionado nuevamente'y'
* Para finalizar la creación de usuario presione cualquier letra
* Se inicia el JBoss ejecutando standalone.bat
* Ingresar http://localhost:9990/console
pedira usuario y contraseña
ingresar al usuario que crearon
<img src="https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/9.jpg">

## Creación de datasources en JBoss 6.2 EAP
Esta conexión es necesario para acceso a la base de datos propia del sistema

Iniciamos el servidor de JBoss 6.2 EAP por medio de la consola de comandos y ejecutando el archivo standalone.sh del directorio ..../bin. Una vez iniciado, ingresamos a la consola administrativa por medio del browser que tengamos instalado.
Abriendo la consola de administración de Jboss https://IP_SERVER:PUERTO_SERVER/console. Donde la dirección de IP usada, es la IP del servidor donde está instalado  JBoss 6.2 EAP el puerto es el designado al protocolo http, que por defecto es 8080 si no se ha modificado la configuración del servidor web. 

<img src="https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/jboss.JPG">

Seleccionar **Administration Console**

<img src=https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/InicioSesion.JPG>

Ingresar la cuenta para administrar JBoss.
<img src=https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/WhatsApp%20Image%202016-12-15%20at%2016.24.47.jpeg>

Seleccionar “Profile” en la pantalla superior derecha y luego en el submenú izquierdo de la pantalla seleccionar “Datasources” y para adicionar un nuevo datasource seleccionar “Add”.

<img src=https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/datasource1.jpg>

*  Name: nombre del Datasource, para este caso será “bambi”.
*  JNDI Name: nombre del JNDI, inicia con “java:/” seguido del nombre del Datasource, para este caso sería: “java:/bambi”.

<img src=https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/datasource2.jpg>

Seleccionar el driver JDBC que luego de haber sido instalado debe ser como el de la imagen.

<img src=https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/datasouce3.jpg>

Connection URL: La url de conexión que debería ser la ip del servidor donde se encuentra la Base de datos, el puerto de conexión a la BD y el nombre de la BD.**Ejemplo: jdbc:postgresql://127.0.0.1:5432/heladeria_bambi**

Username: Nombre del usuario para la conexión a PostgreSQL.
Password: Contraseña de la cuenta para la conexión a la base de datos
  Para terminar click en “Done”.

<img src=https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/datasource4.jpg>

Seleccionar de la lista de Datasources el nuevo Datasource creado y lo habilitamos con el botón “Enable” de la parte superior derecha de la pantalla.

<img src="https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/confirm.jpg">

Confirmar la ventana de confirmación.

**Probando conexión a la base de datos **
Seleccionar el datasource creado,click en la pestaña conection y click en el boton test conection, se desplegara un mensaje de conexión exitosa
 
Descargar HeladeriaBambiweb.war de github [Proyecto]( https://github.com/TeamCloudSolution/QuickOrder/tree/master)

<img src="https://github.com/TeamCloudSolution/QuickOrder/blob/master/imagenes/3.jpg">

Copiar el archivo war al directorio de JBoss /standalone/deployments

Aparecera automaticamente otro archivo con el mismo nombre y un subfijo".deployed" para probar que el sistema funciona correctamente ingresar a la URL **http://localhost:8080/HeladeriaBambiWeb/**














