# Realizar la configuración posterior a la instalación de Windows Server

## Introducción

Obtenga información acerca de cómo realizar la configuración posterior a la instalación de Windows Server mediante varios métodos y herramientas.

### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Explique la configuración posterior a la instalación y describa las herramientas de configuración posteriores a la instalación disponibles.
- Use Sconfig para configurar Windows Server.
- Describe Desired State Configuration (DSC) y explica cómo usarla para configurar Windows Server.
- Utilice Windows Admin Center para realizar la configuración posterior a la instalación.
- Implemente los archivos de respuesta para completar la configuración.
***

## Unidad 2
### Enlistar las herramientas de configuración posteriores a la instalación disponibles

Las herramientas de configuración posteriores a la instalación disponibles para la configuración de Windows Server son el Administrador del servidor y Windows Admin Center. El Administrador del servidor es útil para la configuración de opciones en la experiencia de escritorio de Windows Server, mientras que Windows Admin Center es útil tanto para la experiencia de escritorio como para las instalaciones Server Core. 

Es importante tener en cuenta que si se cambia el nombre del equipo o se agrega a un dominio, se debe reiniciar el servidor para que la configuración surta efecto. Además, para conectarse a un servidor con Windows Admin Center, es necesario conocer su nombre y las credenciales de la cuenta de administrador local.
***

## Unidad 3
### Configurar Server Core mediante Sconfig

Sconfig es una herramienta basada en texto que permite configurar la versión Server Core de Windows Server para su uso en un entorno de producción. Se utiliza para realizar la configuración inicial después de la instalación, pero también se puede ejecutar en cualquier momento para cambiar la configuración según sea necesario.

Las opciones disponibles en Sconfig incluyen unir el equipo al dominio o grupo de trabajo elegido, establecer el nombre del equipo, agregar usuarios al grupo de administradores locales, habilitar o deshabilitar la administración remota, configurar la actualización de Windows, buscar e instalar actualizaciones, configurar la dirección IP, cambiar la fecha y hora, permitir que Windows recopile y cargue información estadística sobre el servidor, activar Windows, cerrar sesión del usuario actual, reiniciar o apagar el servidor y salir a la línea de comandos.

En un video demostrativo, se muestra cómo implementar una configuración completa posterior a la instalación mediante Sconfig. Los pasos principales del proceso incluyen ejecutar el comando Sconfig.exe, revisar las opciones disponibles, reconfigurar la fecha y hora y revisar la configuración de red.
***

## Unidad 4
### Uso de DSC para configurar Windows Server

DSC, o Configuración del estado deseado, es una plataforma de administración basada en PowerShell que se utiliza para administrar los servidores y la infraestructura relacionada en un entorno de TI. DSC se compone de tres componentes principales: Configuraciones, Recursos y LCM. Las Configuraciones son scripts declarativos de PowerShell que definen y configuran los recursos. Los Recursos contienen el código que define y aplica el estado deseado de configuración del recurso. El LCM es el motor que DSC utiliza para aplicar las configuraciones. LCM se encarga de coordinar la implementación de la configuración, supervisar el estado actual de la configuración, y actualizar el estado de un equipo para que coincida con un estado deseado.

DSC se puede implementar en modo de inserción o en modo de extracción. En el modo de inserción, las configuraciones deseadas se envían o se insertan manualmente en uno o varios equipos administrados. En el modo de extracción, un servidor de extracción contiene la información de configuración y el componente LCM de cada equipo administrado sondea el servidor de extracción periódicamente para obtener los detalles de la configuración más reciente.

Para usar DSC con Windows, los equipos administrados deben ejecutar Windows 8.1 o posterior, o bien Windows Server 2012 R2 o posterior, y la administración remota de Windows (WinRM) debe estar habilitada en los equipos administrados.

La implementación de DSC suele comenzar con la creación de un script de configuración (.ps1) que describe el estado deseado. Después de crear el script, debe compilarlo, lo que genera uno o varios archivos .mof que contienen las configuraciones aplicables a los nodos de destino. Finalmente, la configuración se aplica al nodo de destino para configurar el equipo según lo deseado.
***

## Unidad 5
### Realice la configuración posterior a la instalación con Windows Admin Center
Windows Admin Center es una herramienta que combina diferentes herramientas en una sola consola que se puede acceder a través de una interfaz web. Además, se puede utilizar para realizar la configuración posterior a la instalación de un servidor recién implementado. Para autenticarse en un equipo remoto, es necesario configurar los equipos de destino como hosts de confianza y agregar el servidor a Windows Admin Center.

Para realizar la configuración posterior a la instalación, primero se debe actualizar el nombre del equipo y la pertenencia al dominio. En la pestaña Introducción de Windows Admin Center, se puede seleccionar el botón Editar id. de equipo y, a continuación, escribir el nuevo nombre de equipo y el nombre de dominio. Después de escribir las credenciales de una cuenta en el dominio que tenga derechos para agregar equipos al dominio, se puede seleccionar la casilla Reiniciar inmediatamente y Guardar para que se reinicie el equipo.

Además, se pueden realizar otras tareas administrativas, como agregar roles o características, utilizando Windows Admin Center o PowerShell. También es posible usar la comunicación remota de PowerShell sin abrir primero Windows Admin Center.

***

## Unidad 6
### Configurar un servidor con archivos de respuesta

Los archivos de respuesta son archivos de texto .xml que contienen valores que permiten personalizar y automatizar el proceso de implementación de Windows. Los archivos de respuesta se organizan en dos secciones: Componentes y Paquetes. La mayoría de las opciones de configuración relevantes para la configuración posterior a la instalación residen en la fase de instalación de specialize. Para crear archivos de respuesta, se debe descargar Windows ADK y realizar una instalación personalizada. 

El proceso básico para configurar el archivo de respuesta es agregar los elementos necesarios al panel de la imagen de Windows, configurar los valores deseados y comprobar el archivo de respuesta. Además, existen varias opciones de configuración que se pueden configurar en un archivo de respuesta, pero solo un subconjunto de estas trata con la configuración posterior a la instalación.

***