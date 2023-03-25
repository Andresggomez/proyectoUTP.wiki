# [Colaboración con Git](#)


## Introducción
En este escenario, se presenta a un nuevo desarrollador de software en una empresa de aviónica que usa Git para el control de versiones. El objetivo es usar Git para colaborar, realizar un seguimiento de los cambios y las copias de seguridad de los archivos de código fuente. Se destaca la importancia de controlar los errores al modificar archivos compartidos por varios usuarios y cómo Git ayuda a evitarlos.

### Objetivos de aprendizaje de este módulo:

* Clonación de un repositorio
* Insertar cambios en un repositorio remoto
* Guardado provisional de cambios
* Incorporar los cambios de otros usuarios para actualizar un repositorio
***

## Unidad 2 : Colaboración mediante un comando de incorporación de cambios
**Comandos para la colaboración en Git mediante solicitudes de incorporación de cambios:**

1. Clonar un repositorio: **```git clone [ruta_del_repositorio]```** - Clona un repositorio Git en una nueva carpeta. La ruta del repositorio puede ser una ruta de archivo local o una URL remota.

2. Actualizar el repositorio local con los cambios remotos: **```git pull```** - Descarga y fusiona los cambios remotos en el repositorio local. Utilice este comando antes de enviar cambios para asegurarse de que está trabajando en la versión más reciente del código.

3. Crear una nueva rama para trabajar: **```git branch [nombre_de_la_rama]```** - Crea una nueva rama de trabajo con el nombre especificado.

4. Cambiar a una rama existente: **```git checkout [nombre_de_la_rama]```** - Cambia a la rama especificada.

5. Hacer cambios y confirmarlos: **```git add [nombre_del_archivo]```** y **```git commit -m "Mensaje del commit"```** - Agrega los cambios realizados en el archivo especificado y los confirma en el repositorio local.

6. Enviar cambios a una rama remota: **```git push [nombre_del_repositorio] [nombre_de_la_rama]```** - Envía los cambios realizados en la rama especificada al repositorio remoto con el nombre especificado.

7. Crear una solicitud de incorporación de cambios: **```git request-pull [rama_remota] [repositorio_original]```** - Crea una solicitud de incorporación de cambios para la rama remota especificada y la envía al repositorio original especificado. La solicitud incluirá una lista de cambios realizados y se puede revisar antes de incorporarlos al código principal.

Nota: Es importante tener en cuenta que los cambios deben ser confirmados antes de enviarlos. Además, siempre debe asegurarse de trabajar en la versión más reciente del código antes de enviar cambios.
***