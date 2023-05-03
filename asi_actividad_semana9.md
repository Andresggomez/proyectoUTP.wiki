## Prepare un archivo word y envie aqui:

### 1. Resuelva el cuestionario Básicas de Unix publicado (envíe mínimo 30 respuestas, pares o impares según su código.

2 ¿Cómo hago para ver los archivos del directorio anterior?: ```ls ..```

4 ¿Cómo puedo ver los archivos en un directorio?: ```ls```

6 ¿Cómo puedo crear uno o varios directorios?: ```mkdir directorio1 directorio2```

8 ¿Cómo son reconocidos en Unix los discos duros IDE?: Los discos duros IDE son reconocidos como dispositivos ```/dev/hd[a-d][1-8]```

10 ¿De qué forma puedo averiguar el uso de memoria que consume mi ordenador?: ```free -h```

12 ¿Cómo puedo cambiar al propietario de un fichero?: ```chown nuevo_propietario archivo```

14 ¿Cómo puedo ver el contenido de un archivo sin abrirlo desde un editor?: ```cat archivo```

16 ¿Puedo tener más de una consola abierta?: Puedes abrir una nueva consola usando ```Ctrl+Alt+F2```

18 ¿Qué comando reinicia el equipo?: ```reboot```

20 ¿Cómo borro la pantalla?: ```clear```

22 ¿Con qué comando genérico de UNIX puedo comprimir y descomprimir archivos y directorios? 

24 ¿Cómo puedo obtener información detallada de un comando?: ```tar -czvf nombre_archivo_comprimido.tar.gz archivo_o_directorio_a_comprimir```

26 ¿Cómo borrar directorios con todos sus archivos dentro?: ```rm -r mi_directorio```

28 ¿Cómo se puede autocompletar comandos?. Con la tecla ```Tab```

30 ¿Qué es el kernel?: El kernel es el núcleo del sistema operativo, que se encarga de administrar los recursos del hardware (como la memoria, la CPU, los dispositivos de entrada/salida, etc.) y proporcionar servicios básicos para los programas que se ejecutan en el sistema. 

32 ¿Cómo se le llama al intérprete de comandos?: Se le llama "shell".

34 ¿Cómo diferencio entre ruta absoluta y ruta relativa?: a ruta absoluta es la ruta completa desde la raíz del sistema de archivos, que comienza con una barra (/), la ruta relativa es una ruta que se especifica en relación con el directorio actual. Por ejemplo, la ruta absoluta al directorio ```home``` es ```/home```, mientras que la ruta relativa al directorio ```home``` desde el directorio actual sería simplemente ```home```.

36 ¿Cómo puedo ver los detalles de un archivo?: ```ls -l archivo.txt```

38 ¿Cómo borrar un directorio?: ```rm -r directorio```

40 ¿Qué letra significa permiso de ejecución?: La letra que significa permiso de ejecución es "x".

42 ¿Qué significa "./"?: "./" representa el directorio actual.

44 ¿Qué significan las letras FHS?: Las letras FHS significan "Filesystem Hierarchy Standard".

46 ¿Qué hace el comando echo?: El comando ```echo``` muestra texto en la pantalla.

48 ¿Cómo sé cuál es el nombre de la máquina en la que estoy conectado?: ```hostname```

50 ¿Cómo hago para escribir en consola, sin parar, "Hola, soy yo"?: ```while true; do echo "Hola, soy yo"; done```

52 ¿Cómo sé cuántas líneas tiene un archivo?: ```wc -l archivo.txt```

54 ¿Puedo descomprimir un archivo ZIP Windows en Linux?: ```unzip archivo.zip```
 
56 ¿Cómo mostrar líneas de un archivo de texto que NO contengan la palabra hola?: ```grep -v hola archivo.txt```

58 ¿Cómo encuentro los archivos terminados en .txt en mi directorio actual?: ```find . -name "*.txt"```

60 Quiero ver cuanto espacio ocupa mi home, ¿cómo hago?: ```du -sh ~```


