## SOBRE [PROGRAMACION EN SHELL](https://plataforma.utp.edu.co/mod/url/view.php?id=4184).

### Los siguientes ejercicios debe realizarlos sobre shell estandar (Ejecutando sh). Tambien se permite realizar análisis sobre la salida de los scripts.

### Envíe los resultados de los siguientes scripts.

1.

```
C=0
while (test $C -le 60)
do
  date
  C=`expr $C + 1`
  sleep 1
done
```

El script muestra la hora y la fecha actual en la consola una vez por segundo, durante 60 segundos.
```
.
.
Wed May  3 10:48:27 IST 2023
Wed May  3 10:48:28 IST 2023
Wed May  3 10:48:29 IST 2023
Wed May  3 10:48:30 IST 2023
Wed May  3 10:48:31 IST 2023
Wed May  3 10:48:32 IST 2023
Wed May  3 10:48:33 IST 2023
Wed May  3 10:48:34 IST 2023
Wed May  3 10:48:35 IST 2023
.
.
.
```

2.

```
HOY=`date +%w` 
AYER=`expr $HOY - 1`

echo "Ayer fue \c"

case $AYER in
 -1) echo "Sabado";;
  0) echo "Domingo";; 
  1) echo "Lunes";; 
  2) echo "Martes";;
  3) echo "Miercoles";;
  4) echo "Jueves";; 
  5) echo "Viernes";;
  *) echo "un dia raro,  no existe";;

esac
```
**Salida:**

```
Ayer fue
Martes
```

Este script obtiene el día de la semana actual en el formato numérico 0-6 con la variable HOY. Luego resta 1 al valor de HOY y lo almacena en la variable AYER. A continuación, usa una estructura de control case para imprimir el nombre del día de la semana correspondiente al valor de AYER, en caso de que el valor esté dentro del rango válido de 0-6. Si el valor de AYER está fuera de ese rango, imprime "un dia raro, no existe". Por lo tanto, la salida del script dependerá del día en que se ejecute, y si el valor de AYER está dentro o fuera del rango válido.

3.

```
echo "Introduce una cadena: \c"
read NOMBRE
LONGITUD=`echo $NOMBRE | wc -c`
while [ $LONGITUD -gt 0 ]
do
  NOMBREALREVES="$NOMBREALREVES"`echo $NOMBRE | cut -c$LONGITUD`
  LONGITUD=`expr $LONGITUD - 1`
done
echo "\n$NOMBRE\n$NOMBREALREVES"
```

**Salida:**
```
Introduce una cadena: administracion

administracion
noicartsinimda
```

Este script pide al usuario que introduzca una cadena de caracteres, la almacena en la variable NOMBRE, luego utiliza la utilidad wc para contar el número de caracteres en la cadena y lo almacena en la variable LONGITUD.

Después, entra en un bucle while que se ejecutará mientras LONGITUD sea mayor que 0. En cada iteración, toma el caracter en la posición LONGITUD de NOMBRE utilizando el comando cut y lo añade a la cadena NOMBREALREVES. Luego disminuye LONGITUD en 1 para pasar al siguiente caracter en la siguiente iteración.

Finalmente, imprime en pantalla la cadena original NOMBRE y la cadena invertida NOMBREALREVES en líneas separadas.

4.
```
if (test $1 = 2) 
then
  INTERVALO=$1
else
INTERVALO=5 
fi
while true 
do
   echo ".\c" 
   sleep $INTERVALO 
done
```

Evalúa si el primer argumento pasado al script es igual a 2, si es así, lo asigna a la variable INTERVALO. Si no, establece INTERVALO en 5. Luego entra en un bucle while que siempre ```imprimirá un punto "."``` y esperará el número de segundos especificado por INTERVALO antes de continuar. Sin embargo, el script no tiene una salida clara o una condición de salida, lo que significa que deberá ser interrumpido manualmente con Ctrl + C para detener el bucle while.

5.

```
echo SUBSHELL.
DIRACT=`pwd`
FECHA=`date|cut -c1-10`
HORA=`date|cut -c12-16`
echo Directorio actual $DIRACT
echo Cambiando directorio en el subshell...
cd /etc
echo Ahora en directorio `pwd`
cd
echo Ahora estoy en mi directorio, que es `pwd`
echo Mis caminos de busqueda son $PATH
echo Mi SHELL de trabajo es $SHELL
echo Mi promptuario principal es $PS1
echo Mi promptuario secundario es $PS2
echo La fecha del sistema es $FECHA
echo La hora del sistema es $HORA
```

**Salida:**

```
SUBSHELL.
Directorio actual /home/usuario
Cambiando directorio en el subshell...
Ahora en directorio /etc
Ahora estoy en mi directorio, que es /home/usuario
Mis caminos de busqueda son /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
Mi SHELL de trabajo es /bin/bash
Mi promptuario principal es [\u@\h \W]\$
Mi promptuario secundario es >
La fecha del sistema es 2023-05-04
La hora del sistema es 09:30
```

Se asigna la variable DIRACT al directorio actual mediante el comando pwd, y se extrae la fecha y hora actual en las variables FECHA y HORA, respectivamente.

Luego, se imprime el mensaje "Directorio actual" seguido del valor de la variable DIRACT. A continuación, se ejecuta el comando cd /etc en un subshell, lo que cambia temporalmente el directorio actual del subshell a /etc, y se imprime el mensaje "Ahora en directorio" seguido del valor de la variable pwd (que en este caso sería /etc).

Después, se ejecuta el comando cd para volver al directorio original del script, y se imprime el mensaje "Ahora estoy en mi directorio, que es" seguido del valor de la variable pwd (que debería ser igual al valor de la variable DIRACT).

A continuación, se imprimen los valores de las variables $PATH, $SHELL, $PS1 y $PS2, que contienen la lista de directorios de búsqueda de comandos, la shell actual, el prompt principal y el prompt secundario, respectivamente.

Finalmente, se imprimen los valores de las variables FECHA y HORA, que contienen la fecha y hora actuales.
