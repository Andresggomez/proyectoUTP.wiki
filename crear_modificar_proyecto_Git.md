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
2. Crear un archivo index.html vacío con el comando touch index.html.
3. Verificar el estado del árbol de trabajo con git status. Debería aparecer el archivo index.html como "Untracked".
4. Agregar el archivo index.html al índice de Git con el comando git add ..
5. Verificar el estado del árbol de trabajo con git status. Debería aparecer el archivo index.html como "Changes to be committed".
6. Hacer la primera confirmación del archivo index.html con el comando git commit index.html -m "Create an empty index.html file".
7. Verificar que el árbol de trabajo está limpio con git status.
8. Ver el historial de confirmaciones con el comando git log.
9. Modificar el archivo index.html con algún código HTML.
10. Verificar el estado del árbol de trabajo con git status. Debería aparecer el archivo index.html como "Changes not staged for commit".
11. Agregar el archivo index.html modificado al índice de Git con el comando git add index.html.
12. Verificar el estado del árbol de trabajo con git status. Debería aparecer el archivo index.html como "Changes to be committed".
13. Hacer una segunda confirmación del archivo index.html con el comando git commit index.html -m "Add HTML code to index.html file".
14. Verificar que el árbol de trabajo está limpio con git status.
15. Ver el historial de confirmaciones con el comando git log.