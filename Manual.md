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
## Inicio de sesión

Una vez instalado en nuestra máquina anfitriona al iniciar nos saldrá la siguiente ventana:
![image](https://github.com/user-attachments/assets/f0136321-52c7-4036-b767-4ca7c682ff4a)

Deberemos pulsar en el botón azul para iniciar sesión.

Nos saldrán los campos para introducir nuestras credenciales de inicio de sesión las cuales deberemos rellenar con nuestros datos y pulsar el botón ubicado en la parte inferior.

![image](https://github.com/user-attachments/assets/791dd495-db94-4ee4-8d96-dc404a504475)

## Modo oscuro
Desde el mismo menú es posible cambiar el tema de la aplicación a modo oscuro desde el botón de editar ubicado en la parte superior izquierda.

![image](https://github.com/user-attachments/assets/b0a8cece-a16a-40be-9234-832f9e340628)

![image](https://github.com/user-attachments/assets/2dfbbeeb-85ce-4d1b-859a-c9fb2b8a3b1a)

## Usuarios
Una vez dentro veremos a los usuarios que tenemos asignados, los ejercicios y el calendario de los workouts.

![image](https://github.com/user-attachments/assets/6c66239e-540d-4b76-b303-d44f7cfeb6e9)

Al seleccionar un usuario podremos ver los workouts que tiene asignados y el calendario de para cuando tiene cada workout.

![image](https://github.com/user-attachments/assets/f052a221-a12a-417f-a660-5963ac70f1fc)

## Crear workout
Para crear un nuevo workout deberemos darle al botón new ubicado en la parte superior debajo del usuario seleccionado.

![image](https://github.com/user-attachments/assets/b11bbb48-6f95-47b4-96c4-691adcfb7151)

## Ver ejercicios
Teniendo seleccionado un workout podemos ver los ejercicios asignados pulsando en el botón con el icono del ojo.

![image](https://github.com/user-attachments/assets/d670d705-5f60-41f8-ba52-6010c3daf8c6)

## Crear ejercicios
También podemos crear ejercicios con el botón indicado

![image](https://github.com/user-attachments/assets/e6ea916d-3cde-420d-97a0-347d871a38b6)

## Eliminar ejercicios
Teniendo un ejercicio seleccionado también podemos eliminarlo de la siguiente manera.

![image](https://github.com/user-attachments/assets/f399dd82-0a64-4258-92b3-b7e9350a0555)

## Editar ejercicios
Y por último podemos editar el ejercicio con el siguiente botón.

![image](https://github.com/user-attachments/assets/0fc962d9-9989-4a03-af54-0b5b8d31e790)

## Calendario
Además si seleccionamos alguno de los workouts marcados en el calendario podemos ver sus detalles.

![image](https://github.com/user-attachments/assets/3a4faad2-0d38-4b33-9574-f934f544c919)

Este sería el manual básico para el uso de la aplicación TrackFit, como se puede ver es una aplicación bastante intuitiva y fácil de utilizar.

