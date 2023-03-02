# Capitulo 2 Configuración básica del Switch y dispositivo final


## 2.1 Acceso a Cisco IOS

El acceso al sistema operativo de los dispositivos de red de Cisco se puede realizar a través de una interfaz de línea de comandos (CLI) o una interfaz gráfica de usuario (GUI). La CLI permite una interacción directa con el sistema mediante comandos de texto, mientras que la GUI utiliza un entorno gráfico de iconos y ventanas. 

El sistema operativo utilizado en los dispositivos de red de Cisco se llama Cisco Internetwork Operating System (IOS) y existen diferentes versiones para diferentes tipos de dispositivos. El propósito del sistema operativo es permitir a los usuarios interactuar con el dispositivo y realizar tareas específicas. Los métodos de acceso a los dispositivos de red deben estar configurados y protegidos adecuadamente.
***

## 2.2 Navegación del IOS

En este tema se describen los modos de comando principales que se utilizan en Cisco IOS. La CLI permite una mayor precisión y control que la GUI al configurar los dispositivos de red. 

Los modos de comando principales incluyen el modo de ejecución de usuario y el modo de ejecución privilegiado, cada uno con diferentes capacidades y solicitudes CLI predeterminadas. Además, se describen los modos de configuración global y los modos de subconfiguración, como el modo de configuración de línea y el modo de configuración de interfaz, que permiten la configuración de una parte específica del dispositivo. 

Se utilizan varios comandos para navegar entre los diferentes modos de la CLI, como el comando enable para pasar del modo EXEC del usuario al modo EXEC con privilegios, el comando configure terminal para acceder al modo de configuración global, y el comando end o la combinación de teclas Ctrl+Z para regresar al modo EXEC privilegiado.
***

## 2.3 Estructura de los comandos

Este texto explica la estructura básica de los comandos en Cisco IOS y la sintaxis general para un comando, que incluye el comando, la palabra clave y el argumento. 

También describe la sintaxis del comando, que proporciona el patrón o formato que se debe utilizar cuando se introduce un comando, y cómo verificar la sintaxis del comando de IOS utilizando la ayuda contextual y el verificador de sintaxis de comandos. Además, se proporcionan algunos ejemplos de convenciones utilizadas para registrar y utilizar comandos de IOS. 

Se indica que la referencia de comando de Cisco IOS es la última fuente de información para un comando de IOS en particular. El texto también incluye un enlace a un video que muestra una demostración de la ayuda sensible al contexto y la verificación de sintaxis de comandos.
***

## 2.4 Configuración básica de dispositivos

El texto proporciona información sobre la configuración básica de dispositivos de red, incluyendo cómo nombrar dispositivos, crear contraseñas seguras y encriptarlas, asegurar el acceso a diferentes modos y líneas, y configurar mensajes de banner.

El primer comando que debe ejecutarse en cualquier dispositivo es asignarle un nombre de host único. Los nombres deben comenzar con una letra, no contener espacios, tener menos de 64 caracteres y utilizar solo letras, dígitos y guiones.

Para crear contraseñas seguras, se recomienda utilizar más de ocho caracteres, una combinación de letras mayúsculas y minúsculas, números, caracteres especiales o secuencias numéricas, y evitar el uso de palabras comunes. Es importante proteger el acceso a diferentes modos y líneas con contraseñas y encriptarlas.

Los mensajes de banner son importantes para advertir al personal no autorizado de intentar acceder al dispositivo. Para crear un mensaje de aviso del día, se utiliza el comando de configuración global banner motd #el mensaje del día #.
***

## 2.5 Guardar las configuraciones

El artículo trata sobre la importancia de guardar la configuración de dispositivos en redes informáticas. Se mencionan dos archivos de configuración: startup-config, que se almacena en NVRAM y contiene todos los comandos que se utilizan al iniciar o reiniciar el dispositivo, y running-config, que se almacena en RAM y refleja la configuración actual. Para guardar los cambios realizados en la configuración en ejecución en el archivo de configuración de inicio, se utiliza el comando copy running-config startup-config en el modo EXEC privilegiado.

También se discuten los métodos para modificar la configuración en ejecución y cómo capturar la configuración en un archivo de texto para su archivado. Si los cambios realizados en la configuración en ejecución no tienen el efecto deseado, se pueden eliminar los comandos modificados individualmente o reiniciar el dispositivo con el comando reload en el modo EXEC con privilegios. Si los cambios no deseados se guardaron en la configuración de inicio, puede ser necesario borrar todas las configuraciones usando el comando erase startup-config en el modo EXEC privilegiado.

Para capturar la configuración en un archivo de texto, se debe abrir un software de emulación de terminal como PuTTY o Tera Term conectado a un switch y ejecutar el comando show running-config o show startup-config ante la petición de entrada de EXEC con privilegios. El texto que aparece en la ventana de la terminal se coloca en el archivo elegido.
***

## 2.6 Puertos y direcciones

El artículo trata sobre la importancia de guardar la configuración de dispositivos en redes informáticas. Se mencionan dos archivos de configuración: startup-config, que se almacena en NVRAM y contiene todos los comandos que se utilizan al iniciar o reiniciar el dispositivo, y running-config, que se almacena en RAM y refleja la configuración actual. Para guardar los cambios realizados en la configuración en ejecución en el archivo de configuración de inicio, se utiliza el comando copy running-config startup-config en el modo EXEC privilegiado.

También se discuten los métodos para modificar la configuración en ejecución y cómo capturar la configuración en un archivo de texto para su archivado. Si los cambios realizados en la configuración en ejecución no tienen el efecto deseado, se pueden eliminar los comandos modificados individualmente o reiniciar el dispositivo con el comando reload en el modo EXEC con privilegios. Si los cambios no deseados se guardaron en la configuración de inicio, puede ser necesario borrar todas las configuraciones usando el comando erase startup-config en el modo EXEC privilegiado.

Para capturar la configuración en un archivo de texto, se debe abrir un software de emulación de terminal como PuTTY o Tera Term conectado a un switch y ejecutar el comando show running-config o show startup-config ante la petición de entrada de EXEC con privilegios. El texto que aparece en la ventana de la terminal se coloca en el archivo elegido.
***


## 2.7 Configuración de direcciones de IP

En este tema se trata sobre la configuración manual y automática de direcciones IP para dispositivos finales en una red. Para configurar manualmente una dirección IPv4 en un host de Windows, se debe acceder a Control Panel > Network Sharing Center > Change adapter settings y seleccionar el adaptador. Luego, se debe resaltar Protocolo de Internet versión 4 (TCP/IPv4) y hacer clic en Properties para configurar la información de la dirección IPv4, la máscara de subred y el gateway predeterminado.

La configuración automática de direcciones IP para dispositivos finales se hace comúnmente mediante el uso del Protocolo de configuración dinámica de host (DHCP). DHCP habilita la configuración automática de direcciones IPv4 para cada dispositivo final habilitado para DHCP. Para configurar DHCP en una PC con Windows, solo es necesario seleccionar Obtain an IP address automatically y Obtain DNS server address automatically. IPv6 utiliza DHCPv6 y SLAAC para la asignación dinámica de direcciones. Es posible mostrar los ajustes de configuración IP en una PC con Windows usando el comando ipconfig. 

Para acceder al switch de manera remota, se deben configurar una dirección IP y una máscara de subred en la SVI (Interfaz de Vlan de Switch) mediante los comandos de interface vlan 1 y ip address ip-address subnet-mask en la configuración de interfaz.

***

## 2.8 Verificar la conectividad

En este tema, se continúa con la verificación de la conectividad de la red configurada en el tema anterior. Se utiliza la CLI para verificar las interfaces y direcciones de los switches y routers de la red. El comando "show ip interface brief" es útil para verificar la condición de las interfaces de switch. También se utiliza el comando "ping" para probar la conectividad de extremo a extremo a otros dispositivos en la red o sitios web en Internet. En Packet Tracer, se puede practicar utilizando estos comandos para verificar la configuración y la conectividad de la red.


***






