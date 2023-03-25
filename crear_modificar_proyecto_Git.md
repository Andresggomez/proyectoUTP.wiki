# [Procedimientos para crear y modificar un proyecto de Git](#)


## Introducción
El texto trata sobre la importancia de Git en el control de versiones de proyectos, especialmente cuando se trabaja en equipos grandes y complejos. Se menciona el ejemplo de una empresa de software que desea comenzar un proyecto nuevo y se decide utilizar Git para hacer un seguimiento de los cambios. 

### Objetivos de aprendizaje. Al final de este módulo, podrá hacer lo siguiente:

* Descubrir cómo crear un proyecto de Git
* Entender cómo realizar un seguimiento de los cambios en Git
* Saber cómo corregir errores sencillos en Git
* Recuperar archivos eliminados en Git

## Unidad 2 :  Inicio de un proyecto

**Guía de comandos para el ejercicio "Inicio de un proyecto"**

1. Abrir la terminal de Cloud Shell y asegurarse de estar en la carpeta del repositorio.
2. Crear un archivo index.html vacío
3. Verificar el estado del árbol de trabajo con **```git status```**
4. Agregar el archivo index.html al índice de Git con el comando **```git add```**
5. Verificar el estado del árbol de trabajo con **```git status```**
6. Hacer la primera confirmación del archivo index.html con el comando **```git commit index.html -m "New changes in code"```**
7. Verificar que el árbol de trabajo está limpio con **```git status```**.
8. Ver el historial de confirmaciones con el comando **```git log```**
9. Modificar el archivo index.html con algún código HTML.
10. Verificar el estado del árbol de trabajo con **```git status```**
11. Agregar el archivo index.html modificado al índice de Git con el comando **```git add index.html```**
12. Verificar el estado del árbol de trabajo con **```git status```**
13. Hacer una segunda confirmación del archivo index.html con el comando **```git commit index.html -m "Add HTML code to index.html file"```**
14. Verificar que el árbol de trabajo está limpio con **```git status```**
15. Ver el historial de confirmaciones con el comando **```git log```** ; **```git log --oneline```** ; **```git log -nX```**
***

## Unidad 3 : Realización de cambios y seguimiento de estos con Git

**Guía de pasos para realizar cambios y seguimiento con Git:**

1. Abra el archivo que desea modificar en el editor
2. Realice las modificaciones necesarias en el archivo y guárdelo.
3. Utilice el comando **```git diff```** para ver los cambios realizados en el archivo.
4. Confirme los cambios utilizando el comando **```git commit -m "mensaje de confirmación" nonbre_archivo.txt```** seguido del nombre del archivo modificado.
5. En caso de haber creado un archivo no deseado, cree y edite un archivo _**.gitignore**_ y agregue los nombres de los archivos no deseados para evitar que sean confirmados en el repositorio **_```*.bak```_** **_```*~.```_**
6. Use el comando **```git add -A```** para agregar todos los archivos modificados, incluyendo los nuevos y los eliminados, al índice de Git.
7. Confirme los cambios utilizando el comando **```git commit -m "mensaje de confirmación"```**
8. Para crear un subdirectorio, use el comando **mkdir** seguido del nombre del subdirectorio que desea crear.
9. Agregue el subdirectorio al repositorio utilizando el comando **```git add nombre_del_subdirectorio/```**
10. Confirme los cambios utilizando el comando **```git commit -m "mensaje de confirmación"```**
11. Recuerde que siempre puede usar el comando **```git status```** para ver el estado actual del repositorio y asegurarse de que todos los cambios se hayan confirmado correctamente. 

**Nota :** También puede utilizar otros comandos como **```git log```** para ver la historia de confirmaciones del repositorio y ```git checkout``` para deshacer cambios no confirmados.
***

## Unidad 4 : Corrección de errores simples

**Guía para la corrección de errores simples en Git**

Para corregir errores simples en Git, se pueden seguir los siguientes pasos:

1. Rectificación de una confirmación con la opción **--amend:**

2. Actualice los archivos necesarios con las correcciones necesarias.

3. Ejecute el comando **```git commit --amend --no-edit```** para incluir los cambios en la última confirmación realizada sin modificar el mensaje de confirmación.

**Nota:** Es importante tener cuidado al cambiar el historial de confirmaciones de Git, ya que podría afectar a otras personas que trabajan en el mismo repositorio.

**Recuperación de un archivo eliminado con git checkout:**

* Ejecute el comando **```git checkout -- <file_name>```** para recuperar el archivo eliminado. 
Este comando actualiza los archivos del árbol de trabajo para que coincidan con la versión del índice o la del árbol especificado.

**Recuperación de archivos eliminados con git reset:**

También puede eliminar un archivo con **git rm**. Este comando elimina el archivo en el disco, pero también hace que Git registre su eliminación en el índice. Por lo tanto, si ha ejecutado este comando:

* ```git rm index.html```
* ```git checkout -- index.html```

* Ejecute el comando **```git reset HEAD <file_name>```** para anular el almacenamiento provisional de los cambios y devolver el archivo al índice.
Luego, use **```git checkout -- <file_name>```** para restaurar el archivo en el disco desde el índice.

Es importante tener cuidado al realizar cambios en el historial de confirmaciones de Git, especialmente si ya se han compartido con otros desarrolladores o se han publicado en un repositorio compartido. Además, se recomienda hacer copias de seguridad de los archivos importantes antes de realizar cualquier cambio para evitar pérdidas de datos no deseadas.

**Para revertir una confirmación en Git consiste en los siguientes pasos:**

* Para revertir los cambios confirmados, utilice el comando **```git revert --no-edit HEAD```** La marca **```--no-edit```** indica que no se agregará ningún mensaje de confirmación.

* Verifique los resultados utilizando el comando **```git log -n1```** La salida debería mostrar que se ha revertido la confirmación anterior.
***

