# Manual de Usuario - TrackFit

## Requisitos
- Java 17 o superior.
- Un IDE para ejecutar el proyecto.

## Introducción
Con este manual se pretende ayudar a inicializar la aplicación **TrackFit** en su máquina anfitriona. 

## Instalación
1. **Descargar el repositorio**
Para inicializar necesitaremos descargar el repositorio. Para ello lo haremos a través del medio oficial: [Repositorio GitHub](https://github.com/RominaRodriguez5/TrackFit).
2. **Configurar base de datos**
La aplicación está preparada para funcionar con una base de datos **Microsoft SQL Server** hay que tenerlo en cuenta al desplegar la aplicación ya que si usamos otra podría provocar errores en la aplicación. 

	Para configurar nuestra base de datos para trabajar con la aplicación necesitamos configurar el string de conexión en las propiedades de la aplicación, para ello debemos editar el archivo de propiedades ubicado en: **/src/main/resources/properties/application.properties**

	El string debe estar configurado de la siguiente manera:
	"connectionUrl=jdbc:sqlserver://**«host:port»**;
	database=**«database»**;
	user=**«user»**;
	password=**«password»**;
	encrypt=true;
	trustServerCertificate=false;
	hostNameInCertificate=**«host name in certificate»**;
	loginTimeout=30;"



# Manual de uso - TrackFit
Una vez instalado en nuestra máquina anfitriona al iniciar nos saldrá la siguiente ventana:
![image](https://github.com/user-attachments/assets/f0136321-52c7-4036-b767-4ca7c682ff4a)
Deberemos pulsar en el botón azul para iniciar sesión
