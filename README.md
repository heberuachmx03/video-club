# Video Club

Proyecto de practica para el manejo de repositorios Git.
Sistema para la administracion de peliculas, clientes y prestamos de un videoclub.


## Getting Started

Estas instrucciones te permitiran obtener una copia del proyecto y ejecutarla en tu maquina local para fines de desarrollo y pruebas.

## Prerequisites

Para ejecutar este proyecto necesitas tener instalado:

Git
Java JDK 17 o superior
Apache Maven 3.8 o superior
Un IDE como NetBeans, IntelliJ IDEA o Visual Studio Code

Verifica las instalaciones con los siguientes comandos:

git --version
java --version
mvn --version
Installing
Clona el repositorio en tu computadora:
git clone https://github.com/tu_usuario/video-club.git
Accede a la carpeta del proyecto:
cd video-club
Compila el proyecto utilizando Maven:
mvn clean install
Ejecuta la aplicacion:
mvn exec:java

Si todo funciona correctamente, el sistema iniciara y permitira administrar clientes, peliculas y prestamos del videoclub.

## Running the tests

Las pruebas automatizadas permiten verificar que las funciones principales del sistema trabajen correctamente.

## Break down into end to end tests

Las pruebas de integracion verifican el flujo completo de operaciones, por ejemplo:

Registrar un cliente.
Registrar una pelicula.
Crear un prestamo.
Registrar la devolucion de una pelicula.

Ejecuta las pruebas con:

mvn test
And coding style tests

Las pruebas de estilo ayudan a mantener un codigo limpio y consistente.

Ejemplo de validacion:

mvn checkstyle:check
Deployment

Para desplegar el sistema en un entorno de produccion:

Genera el archivo ejecutable:
mvn package
Copia el archivo .jar generado al servidor.
Ejecuta la aplicacion:
java -jar target/video-club.jar
Built With
Java - Lenguaje principal de desarrollo.
Maven - Gestion de dependencias y compilacion.
Git - Control de versiones.
GitHub, GitLab y BitBucket - Repositorios remotos utilizados para el proyecto.
Contributing

Si deseas contribuir al proyecto:

Realiza un fork del repositorio.
Crea una rama para tu nueva funcionalidad.
Realiza los cambios y crea un commit.
Envia un Pull Request para revision.
Versioning

Este proyecto utiliza Semantic Versioning (SemVer).

Ejemplo:

1.0.0  Version inicial.
1.1.0  Nuevas funcionalidades.
1.1.1  Correccion de errores.
## Authors
Heber Marmolejo Torres - Desarrollo inicial y documentacion del proyecto.
License

Este proyecto se distribuye unicamente con fines academicos y educativos.

## Acknowledgments
Docente: Oscar Daniel Perez Pinon
Comunidad de Git y GitHub.
Documentacion oficial de Java y Maven.