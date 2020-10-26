# Lista de contenidos
* [Introducción](#Header1)
* Tecnologías utilizadas
* Requerimientos
* Ejecutando la aplicación
* [Funcionamiento de la aplicación](#Header1)
# Introducción
Smart Home es una aplicación que corre sobre el template daw-project. La misma simula el manejo básico de una casa a través de una aplicación web.
Antes de introducirse en el manejo y funcionamiento de ésta aplicación es recomendable leer la documentación del template daw-project ([documentación](https://github.com/ce-iot/daw-project-template/wiki)) anteriormente mencionado y realizar las descargas y configuraciones pertinentes. 

# Tecnologías utilizadas
* Docker
* Docker-compose
* NodeJs
* Typescript
* MySQL
* PHPMyAdmin
* Materializecss

# Requerimientos
Para correr la aplicación, es necesario realizar las instalaciones mencionadas en el template daw-project.

# Ejecutando la aplicación
Una vez realizadas todas las instalaciones y configuraciones necesarias. Descargar el contenido de este repositorio en una carpeta de su elección ejecutando el siguiente comando en una ventana de comandos:`git clone http://github.com/PedroRosito/daw-project.git`.
Una vez hecho esto entrar a la carpeta daw-project con `cd daw-project` y luego levantar el docker-compose con el siguiente comando: `docker-compose up`. <br> 
Para verificar que todo haya funcionado correctamente, abra un navegador y diríjase a http://localhost:8000, debería ver una página como la siguiente.
[[https://github.com/PedroRosito/daw-project/doc/mainpage.png|alt=mainpage]]

# Funcionamiento de la aplicación
## Página principal
En la página principal puede identificar la lista de dispositivos asociados a la base de datos del smart home. Desde ésta página es posible modificar la información de cada dispositivo o su estado (apagado o prendido).




## Menú de configuración
Al clickear en el menú configuración veremos una página como la siguiente:
<br>
Desde ésta página es posible apagar todos los dispositivos, agregar un dispositivo nuevo o quitar un dispositivo.








