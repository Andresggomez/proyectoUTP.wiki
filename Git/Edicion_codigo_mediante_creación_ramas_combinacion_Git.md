# [Edición de código mediante creación de ramas y combinación en Git](#)


## Introduccíon
Este módulo se enfoca en un nuevo desarrollador de software que trabaja en una empresa que escribe software de aviónica para líneas aéreas comerciales. El control de calidad es crítico y los desarrolladores trabajan en equipos pequeños que usan Git para el control de versiones. El desarrollador ya tiene conocimientos previos sobre Git, pero desea aprender más. Ha creado un sitio web para practicar con Git. En este módulo, el desarrollador aprenderá sobre las ramas en Git, cómo usarlas para el desarrollo y cómo combinarlas, incluida la resolución de conflictos.


### Objetivos de aprendizaje. En este módulo, aprenderá lo siguiente:

* Trabajar con las ramas en Git
* Crear ramas y cambiar de una a otra
* Combinar ramas
* Más información sobre técnicas básicas para resolver conflictos de combinación
***

## Unidad 2 : Ramas en Git

En Git, las ramas permiten a los desarrolladores trabajar en tareas separadas sin interferir en el trabajo de otros y mantener las confirmaciones relacionadas con cada tarea juntas y aisladas. Una rama es simplemente una cadena de confirmaciones que se ramifica desde la línea principal de desarrollo. La rama predeterminada en Git se llama "master", pero se puede cambiar su nombre. En este módulo, la rama predeterminada se llama "main".

Para crear una rama, se utiliza el comando **```git branch```**, y para cambiar entre las ramas, se utiliza **```git checkout```**. Una razón común para crear una rama es realizar cambios en una característica existente. Una rama con este fin se llama habitualmente rama puntual o rama de características.

Una vez que se ha terminado de trabajar en una rama, se puede combinar con la rama principal utilizando el comando **```git merge```**. Después de usar estos comandos y resolver los conflictos de combinación, todos los cambios de la rama se encuentran en la rama principal.

El objetivo final es permitir que los desarrolladores trabajen sin interferir unos con otros y terminar con una rama principal que represente los mejores esfuerzos de todos los implicados. Git permite la creación de una rama muy rápida y la conmutación de ramas también es rápida. La combinación en Git no es tan simple, pero es sencilla y a menudo totalmente automática.
*** 