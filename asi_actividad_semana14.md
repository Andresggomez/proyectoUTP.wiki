## Actividad Semana 14. Sobre caso de estudio: **"Fraude en predial"** 

## Explique este caso tratado e investigue en internet sobre la técnica de salami y complementela describiendo otras formas de aplicar esta técnica.

### **Fraude en predial** : 
En este caso de estudio se describe como en la alcaldía de la ciudad de Pereira algunos funcionarios estaban realizando la técnica de fraude conocida como _**Salami**_ con las facturas del impuesto predial de los predios del municipio. El modo de operación era sencillo pues cuando un usuario pagaba por el impuesto predial, solo en el sistema pagaban una parte del dinero y con el resto del dinero abonaban a otras cuentas para bajar recibos de otros usuarios a quienes le cobraban por aparte un dinero y le hacían el proseo de quitarle la deuda de su impuesto pagando la mitad del dinero, así el funcionario se quedaba con ese dinero. 

Existen diferentes variantes de la técnica de Salami Slicing, todas ellas se basan en el mismo principio: la manipulación sistemática y gradual de pequeñas cantidades de dinero o recursos. A continuación, se describen algunos de los tipos más comunes de esta técnica y cómo operan:

* **Fraude bancario:** En este caso, el delincuente utiliza la técnica de Salami Slicing para desviar pequeñas cantidades de dinero de una cuenta bancaria hacia otra cuenta de su propiedad. Para no ser detectado, el delincuente divide el monto total en pequeñas sumas y las transfiere en diferentes momentos.

* **Fraude de seguros:** Esta variante de Salami Slicing se utiliza en el ámbito de los seguros. El delincuente realiza pequeñas reclamaciones fraudulentas para obtener pequeñas sumas de dinero. Aunque cada reclamación es pequeña, la suma total obtenida puede ser significativa.

* **Fraude en el sector público:** En este caso, el delincuente utiliza la técnica de Salami Slicing para desviar pequeñas sumas de dinero de los fondos públicos. El delincuente divide el monto total en pequeñas sumas y las transfiere a cuentas personales de forma sistemática, evitando llamar la atención.

* **Fraude en línea:** Esta variante se utiliza en el ámbito de las transacciones en línea, como las compras en línea o las suscripciones de servicios. El delincuente realiza pequeños cargos fraudulentos a la tarjeta de crédito del usuario, con la esperanza de que el usuario no se dé cuenta y siga pagando.

La detección de esta técnica de fraude de **"Salami slicing"** se puede realizar mediante el análisis de los registros financieros y de transacciones. En general, esta técnica implica la manipulación de pequeñas cantidades de dinero o recursos de manera sistemática, de tal manera que la detección resulta difícil para los sistemas de control. Para detectar la técnica de Salami Slicing, es necesario realizar un análisis detallado de las transacciones financieras, para identificar cualquier anomalía o discrepancia en los registros. Algunas de las herramientas utilizadas para este fin incluyen el análisis de tendencias, el análisis de patrones y la revisión de los registros de transacciones para detectar patrones inusuales.

### SOBRE VIDEO DE [CASO DE ESTUDIO UNIX](https://plataforma.utp.edu.co/mod/url/view.php?id=66480) PUBLICADO. 

## 1. Como son reconocidos externamente los usuarios en unix. El acceso inicial.
En Unix, los usuarios son reconocidos externamente por su nombre de usuario (username) y contraseña (password). Para acceder al sistema, el usuario debe proporcionar su nombre de usuario y su contraseña al momento del inicio de sesión. Por ejemplo, si el nombre de usuario es "userdan" y la contraseña es "passworstrong", el usuario deberá escribir "userdan" y "passwordstrong" para ingresar al sistema.

## 2. Como son reconocidos internamente los usuarios en unix. Usuarios que ingresaron al sistema.
Internamente, los usuarios en Unix son reconocidos por su UID (User ID) y GID (Group ID). El UID es un número único asignado a cada usuario del sistema y el GID es el número de identificación de grupo al que pertenece el usuario. Los UID y GID son importantes para establecer permisos y restricciones de acceso a los archivos y directorios en el sistema.

## 3. Como es reconocido el usuario administrador. Externamente / Internamente
El usuario administrador en Unix se llama "root" y se reconoce tanto externa como internamente. Externamente, el usuario root se identifica por su nombre de usuario y contraseña al igual que cualquier otro usuario del sistema. Internamente, el usuario root tiene un UID de 0, lo que le otorga acceso total al sistema y a todos los archivos y directorios.

## 4. Referente a la información en unix, como se definen: propietario, grupo y  otros.
En Unix, cada archivo y directorio tiene un propietario y un grupo asignado, y también tiene permisos establecidos para el propietario, el grupo y otros usuarios. El propietario es el usuario que creó el archivo o directorio, y el grupo es el grupo al que pertenece el propietario. Los permisos se utilizan para establecer qué usuarios tienen acceso y qué acciones pueden realizar sobre el archivo o directorio.

## 5. Tipos de archivos manejados en unix y como se identifican con ejemplos.
Unix maneja diferentes tipos de archivos, incluyendo archivos ordinarios, directorios, archivos de dispositivo, enlaces simbólicos, sockets, FIFOs, entre otros. Los archivos ordinarios son los archivos normales que se utilizan para almacenar información, y se identifican por el primer carácter en la salida del comando "ls -l", que es un guion "-". 

Por ejemplo, un archivo de texto llamado ```ejemplo.txt``` se identifica como ```-rw-r--r--```

## 6. Como son interpretados los permisos (rwx) sobre un archivo en unix. Archivo ordinario, directorio.
En Unix, los permisos de archivo se interpretan de la siguiente manera:

* **r (read)** permite leer el archivo.
* **w (write)** permite escribir en el archivo.
* **x (execute)** permite ejecutar el archivo como un programa.

Para los archivos ordinarios, los permisos ```rwx``` se interpretan como sigue:

* ```rwx``` significa que el propietario puede leer, escribir y ejecutar el archivo.
* ```rw-``` significa que el propietario puede leer y escribir el archivo, pero no ejecutarlo.
* ```r-x``` significa que el propietario puede leer y ejecutar el archivo, pero no escribirlo.
* ```r--``` significa que el propietario solo puede leer el archivo, pero no escribirlo ni ejecutarlo.

Para los directorios, los permisos ```rwx``` se interpretan de manera similar pero con algunas diferencias. 

El permiso ```r``` permite al usuario listar el contenido del directorio. 
El permiso ```w``` permite al usuario crear y eliminar archivos en el directorio.
El permiso ```x``` permite al usuario acceder al directorio y ver el contenido de los archivos en él.

## 7. Escriba la tabla equivalente octal / binaria asociada a permisos rwx
Los permisos en Unix se expresan en rwx para cada uno de los tres tipos de usuarios: propietario, grupo y otros. La tabla de equivalencia octal / binaria es la siguiente:

Permiso | Valor Octal | Valor Binario
-- | -- | --
--- | 0 | 000
--x | 1 | 001
-w- | 2 | 010
-wx | 3 | 011
r-- | 4 | 100
r-x | 5 | 101
rw- | 6 | 110
rwx | 7 | 111


## 8. Cual es la mascara de creación de archivos en unix y como es interpretada.
La máscara de creación de archivos en Unix se refiere a los permisos por defecto que se aplican a los archivos recién creados en un sistema. Se define por medio del comando umask, que establece una máscara en octal que indica los permisos que se deben desactivar.

Por ejemplo, si se establece una máscara umask de ```022```, se desactivan los permisos de escritura y ejecución para el grupo y otros usuarios. El propietario del archivo tendrá todos los permisos. La máscara de creación de archivos se interpreta como una combinación de permisos en octal, que se restan de ```777``` para obtener la máscara final.

## 9. Escriba ejemplos de archivos públicos, privados con sus permisos y tipos.
En Unix, los permisos se aplican a los archivos para determinar quién puede acceder y qué acciones pueden realizar, ademas los tipos de archivos se determinan por su contenido y su propósito. 

Algunos ejemplos de archivos públicos y privados con sus permisos y tipos son los siguientes:
* **Archivo público:** archivo de texto con permisos ```rw-r--r--``` y tipo archivo de texto plano
* **Archivo privado:** archivo de configuración con permisos ```rw-------``` y tipo archivo de configuración


## 10. Como se puede cambiar el esquema de seguridad base y quien puede hacerlo. 
El esquema de seguridad base en Unix se refiere a la forma en que se aplican los permisos y la administración de usuarios en el sistema, por esto solo los usuarios con privilegios de administrador, como root, pueden cambiar la política de seguridad en Unix. Este esquema se puede cambiar mediante la configuración de la política de seguridad, que establece las reglas de acceso y las restricciones de uso. 

La política de seguridad se configura a través de herramientas como SELinux o AppArmor, que establecen perfiles de seguridad para los procesos y usuarios del sistema. 

## 11. Como se puede proteger un archivo publico para que solo sea borrado por su propietario.
En Unix, los permisos de archivo se pueden configurar para restringir el acceso y las acciones de los usuarios. Para proteger un archivo público para que solo pueda ser borrado por su propietario, se deben establecer los permisos adecuados.
Por ejemplo, para proteger un archivo llamado "archivo.txt", se pueden establecer los permisos con el comando chmod de la siguiente manera:

```chmod 644 archivo.txt```

## 12. Cual es la diferencia entre copiar, mover o enlazar un archivo.
* **Copiar:** crea una copia del archivo original en un nuevo lugar con un nuevo nombre. Los cambios realizados en la copia no afectan al archivo original. Se puede copiar un archivo utilizando el comando ```cp```. 

Ejemplo: ```cp archivo_original.txt /ruta/nuevo_lugar/archivo_copia.txt```

* **Mover:** cambia la ubicación del archivo original a un nuevo lugar con un nuevo nombre. El archivo original ya no existe en su ubicación anterior y los cambios realizados en el archivo mover no afectan al original. Se puede mover un archivo utilizando el comando ```mv```. 

Ejemplo: ```mv archivo_original.txt /ruta/nuevo_lugar/archivo_nuevo_nombre.txt```

* **Enlazar:** crea un enlace al archivo original en un nuevo lugar con un nuevo nombre. Los cambios realizados en el enlace se reflejan en el archivo original y viceversa, ya que ambos comparten el mismo contenido. Se puede crear un enlace utilizando el comando ```ln```. 

Ejemplo: ```ln archivo_original.txt /ruta/nuevo_lugar/enlace_al_archivo.txt```


## 13. Escriba por lo menos 5 ejemplos de combinación y redireccionamiento en comandos básicos.
Algunos ejemplos de combinaciones y redireccionamientos en comandos básicos de Unix son:

1. Combinación de comandos utilizando "&&": ejecuta el segundo comando solo si el primero se ejecuta correctamente. 

  - Ejemplo: ```cd carpeta && ls```

2. Combinación de comandos utilizando "|": redirecciona la salida del primer comando como entrada del segundo. 

  - Ejemplo: ```ls -la | grep archivo```

3. Redireccionamiento de la salida estándar utilizando ">": redirecciona la salida estándar de un comando a un archivo, sobrescribiendo el contenido previo del archivo. 

  - Ejemplo: ````ls > lista_de_archivos.txt````

4. Redireccionamiento de la salida estándar utilizando ">>": redirecciona la salida estándar de un comando a un archivo, agregando el contenido al final del archivo. 

   - Ejemplo: ```ls >> lista_de_archivos.txt```

5. Redireccionamiento de la entrada estándar utilizando "<": redirecciona la entrada estándar de un comando desde un archivo. 

  - Ejemplo: ```sort < lista_de_numeros.txt```

## 14. Por que el shell es considerado un lenguaje interpretado. 
El shell de Unix es considerado un lenguaje interpretado porque ejecuta los comandos en tiempo real, a medida que el usuario los ingresa, el intérprete de comandos del shell lee los comandos ingresados por el usuario y los ejecuta directamente, sin necesidad de compilar previamente el código.  

## 15. Explique la forma de enviar un correo a una lista de usuarios desde el shell de unix.
Para enviar un correo electrónico a una lista de usuarios desde el shell de Unix, se puede utilizar el comando mailx o sendmail.

El comando ```mailx``` es un cliente de correo electrónico que se puede utilizar desde la línea de comandos de Unix. Para enviar un correo a una lista de usuarios, se puede usar el siguiente comando:

```echo "Mensaje de ejemplo" | mailx -s "Asunto del correo" usuario1@dominio.com usuario2@dominio.com usuario3@dominio.com```

En este ejemplo, el mensaje "Mensaje de ejemplo" se enviará como correo electrónico a los usuarios usuario1@dominio.com, usuario2@dominio.com y usuario3@dominio.com. El asunto del correo se establece con la opción ```-s```.

El comando ```sendmail``` es un agente de transferencia de correo (MTA) que se puede utilizar para enviar correo desde la línea de comandos de Unix. Para enviar un correo a una lista de usuarios, se puede usar el siguiente comando:

```echo "Subject: Asunto del correo"; echo "Mensaje de ejemplo") | sendmail -t usuario1@dominio.com usuario2@dominio.com usuario3@dominio.com```

En este ejemplo, el mensaje "Mensaje de ejemplo" se enviará como correo electrónico a los usuarios usuario1@dominio.com, usuario2@dominio.com y usuario3@dominio.com. 

El asunto del correo se establece en la primera línea del comando mediante el uso de echo "Subject: Asunto del correo". La opción ```-t``` especifica que los destinatarios se especificarán en la línea de comandos después del comando sendmail.