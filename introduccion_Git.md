# [Introducción a Git](#)


## Introducción

El objetivo del nuevo desarrollador es aprender a usar Git de manera efectiva, antes de aplicarlo en su trabajo, y para ello decide crear un sitio web.
En este módulo de introducción al control de versiones y Git, se explican los conceptos básicos de Git y cómo puede resultar un poco confuso al principio, pero si se aprende paso a paso, se descubrirá por qué se ha convertido rápidamente en el sistema de control de versiones más popular del mundo, no solo entre los desarrolladores de software, sino también entre los equipos que escriben documentación y colaboran en otras tareas.
### Objetivos de aprendizaje de este módulo:

* Más información sobre el control de versiones
* Descripción de los sistemas de control de versiones distribuidos, como Git
* Comprensión de las diferencias entre Git y GitHub y los roles que desempeñan en el ciclo de vida de desarrollo de software
***

## Unidad 2 : ¿Qué es el control de versiones?
El control de versiones es un sistema que permite realizar un seguimiento de los cambios en una colección de archivos, con el objetivo de recuperar fácilmente versiones anteriores de archivos individuales o de todo el proyecto y permitir que varios miembros de un equipo trabajen en un proyecto sin afectar al trabajo de los demás. Un VCS se puede usar para proyectos además de software, incluidos libros y tutoriales en línea.

Git es un VCS de código abierto rápido, versátil, muy escalable y gratuito, cuyo autor principal es Linux Torvalds, creador de Linux. A diferencia de instancias anteriores de VCS, como CVS, Subversion y Perforce, Git es un sistema distribuido, lo que significa que el historial completo de un proyecto se almacena en el cliente y en el servidor, permitiendo editar archivos sin conexión de red, protegerlos localmente y sincronizarlos con el servidor cuando una conexión esté disponible.

La terminología de Git es importante para comprender el sistema. Algunos de los términos más comunes incluyen: el árbol de trabajo, el repositorio, el hash, el objeto, la confirmación y la rama. La rama es una serie con nombre de confirmaciones vinculadas, y la confirmación más reciente en una rama se denomina nivel superior. La rama predeterminada, que se crea al inicializar un repositorio, se denomina main, y suele tener el nombre master en Git.

En resumen, el control de versiones es un sistema para realizar un seguimiento de los cambios en una colección de archivos, y Git es un VCS distribuido que utiliza una terminología específica para describir los elementos de un proyecto.
***

## Unidad 3 : Prueba de Git

El módulo de estudio es "Configuración de Git" y aquí se presentan algunos comandos básicos para su configuración y uso. Primero, se verifica si Git está instalado usando el comando "git --version". Luego, se establecen las variables globales "user.name" y "user.email" para realizar confirmaciones utilizando los comandos : 

* **```git config --global user.name "Andres TI"```**
* **```git config --global user.email "practicante.tecnologia@apostar.com"```**

Después de configurar Git, se crea una carpeta llamada "Tutoriales" que será el directorio del proyecto utilizando el comando **```Tutoriales```**. Se inicializa un repositorio de Git en la carpeta del proyecto con el comando : 
* **```git init --initial-branch=main```**

y se verifica el estado del árbol de trabajo con el comando **```git status```**. Además, se muestra cómo obtener ayuda sobre el uso de Git mediante el comando **```git --help```**
***

## Unidad 4 : Comandos básicos de Git
El módulo "Comandos básicos de Git" proporciona una introducción a los comandos esenciales de Git para iniciar el seguimiento de los archivos en un repositorio. El primer comando que se presenta es **```git status```**, que muestra el estado del árbol de trabajo y del área de almacenamiento provisional. Con **```git add```**, se indica a Git que comience a realizar un seguimiento de los cambios en determinados archivos, lo que se conoce como almacenamiento provisional. Todos los cambios en los archivos que se han agregado pero aún no se han confirmado se almacenan en el área de almacenamiento provisional.

El siguiente comando, **```git commit```**, se utiliza para guardar el trabajo en una instantánea después de haber almacenado provisionalmente algunos cambios para su confirmación. Una confirmación es un pequeño fragmento de datos que asigna una identidad única a los cambios que se confirman, incluyendo el nombre del autor, la dirección de correo electrónico, la fecha, los comentarios sobre lo que se ha hecho (y por qué), una firma digital opcional y el identificador único de la confirmación anterior.

Con **```git log```**, se pueden ver las confirmaciones anteriores y obtener información sobre ellas, como su marca de tiempo, el autor y el mensaje de confirmación. Finalmente, se presenta el comando git help, que proporciona información fácilmente sobre todos los comandos de Git conocidos hasta ahora y más. Cada comando también tiene su propia página de ayuda, que se puede encontrar escribiendo **```git <command> --help```** en la terminal. Con estos comandos básicos, es posible comenzar a trabajar con Git y mantener un seguimiento de los cambios realizados en los archivos del repositorio.

### Ejemplos comandos básicos de Git

* **```git status```** : Muestra el estado actual del repositorio.

* **```git add ejemplo.txt```** : Agrega un archivo al área de almacenamiento provisional.

* **```git commit -m "Agregado archivo de ejemplo"```** : Crea una nueva confirmación con los cambios agregados anteriormente.

* **```git help```** : Muestra información sobre cómo usar un comando específico.

* **```git log```** : Muestra un registro de todas las confirmaciones anteriores.
***