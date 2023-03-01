# Descripción de las herramientas de administración de Windows Server

## Introducción

Seleccione la herramienta de administración de Windows Server más adecuada para una determinada situación y aprenda a usar esa herramienta.

### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Describir Windows Admin Center.
- Describir cómo usar Herramientas de administración remota del servidor (RSAT) para administrar servidores.
- Describir el Administrador del servidor.
- Describir cómo usar Windows PowerShell para administrar servidores.
- Explicar cómo usar Windows PowerShell para administrar un servidor de forma remota.

***

## Unidad 2
### Exploración de Windows Admin Center

Windows Admin Center es una aplicación web modular que permite la administración de servidores Windows de forma centralizada y sencilla. Se compone de cuatro módulos: Administrador del servidor, Clústeres de conmutación por error, Clústeres hiperconvergidos y Clientes de Windows 10. Tiene dos componentes principales: la puerta de enlace, que utiliza la comunicación remota de PowerShell y WMI sobre WINRM para administrar los servidores; y el servidor web, que observa las solicitudes HTTPS y suministra la interfaz de usuario al explorador web. Windows Admin Center es fácil de instalar y usar, complementa a las soluciones existentes, se puede publicar de forma segura en Internet, tiene control de acceso basado en roles y ofrece una autenticación de puerta de enlace con compatibilidad con grupos locales, de Active Directory y de Azure Active Directory. 

Además, admite la integración con Azure, es extensible, no tiene dependencias externas y no se admite en controladores de dominio. Se debe habilitar el puerto TCP 6516 en el firewall local después de descargar e instalar Windows Admin Center. Se admite en Windows 10 y Windows Server, pero no en Internet Explorer. Cuando se conecta a un equipo remoto, se utiliza la autenticación Kerberos si el equipo forma parte del mismo bosque de AD DS; de lo contrario, se deben configurar los equipos de destino como hosts de confianza.

***

## Unidad 3
### Uso de Administrador del servidor

El Administrador del servidor es una herramienta de administración integrada que se utiliza para administrar servidores locales y remotos. Puede administrar de forma remota hasta 100 servidores y se utiliza comúnmente para administrar instalaciones básicas de servidores. En la consola del Administrador del servidor, debe agregar manualmente los servidores remotos que desee administrar. Esta herramienta se abre inicialmente en un panel que proporciona acceso rápido a varias opciones, como configurar el servidor local, agregar roles y características, agregar otros servidores para administrar, crear un grupo de servidores y conectar este servidor a los servicios en la nube. 

Desde el nodo del servidor local, se pueden realizar diferentes tipos de configuración, como el nombre de equipo y la pertenencia a dominio, la configuración de Windows Firewall, el Escritorio remoto, la configuración de red, la configuración de Windows Update, la zona horaria y la activación de Windows. 

También hay secciones para consultar registros de eventos específicos, supervisar el estado de los servicios y detener e iniciar servicios, análisis de procedimientos recomendados para determinar si los roles funcionan correctamente en los servidores, pantalla del Monitor de rendimiento que permite establecer umbrales de alerta sobre la CPU y la memoria, enumeración de los roles y las características instalados, con la posibilidad de agregarlos y quitarlos. El panel de navegación proporciona un vínculo a otros roles instalados en el servidor, que ofrecen información sobre roles específicos, como los eventos relacionados con ese rol.

***

## Unidad 4
### Enumeración de Herramientas de administración remota del servidor

El artículo trata sobre las herramientas de administración remota del servidor (RSAT) que permiten a los administradores de TI administrar roles y características en Windows Server desde un equipo con Windows 10. Se explica que RSAT ya no es necesario descargar e instalar en Windows 10, sino que se habilita desde la aplicación de configuración. 

También se menciona que las consolas disponibles en RSAT se pueden instalar en equipos con Windows 10 o en equipos servidor que ejecutan la opción de servidor con Experiencia de escritorio de una instalación de Windows Server. 

El artículo enumera las herramientas de administración disponibles en RSAT para Windows 10, que incluyen herramientas de servicios de certificados de Active Directory, herramientas de Active Directory Domain Services y de Active Directory Lightweight Directory Services, utilidades de administración de cifrado de unidad BitLocker, herramientas del servidor DHCP, herramientas del servidor DNS, herramientas de clústeres de conmutación por error, herramientas de Servicios de archivo, herramientas de administración de directiva de grupo, herramientas de Administración de direcciones IP (IPAM), herramientas de administración de controladora de red, herramientas de equilibrio de carga de red, herramientas de administración de acceso remoto y herramientas de Servicios de Escritorio remoto.
***

## Unidad 5
### Use Windows PowerShell

En este artículo se explica el uso de Windows PowerShell como herramienta de línea de comandos y scripting para administrar todos los aspectos del sistema operativo Windows, con comandos especiales llamados cmdlets. Además, se pueden ejecutar cmdlets de Windows PowerShell en una lista de equipos para realizar acciones en varios equipos mediante una única instrucción de línea de comandos. Los cmdlets se componen de un par de verbo-sustantivo y existen miles de cmdlets de Windows PowerShell disponibles en los sistemas operativos Windows y otros productos de Microsoft. Los verbos comunes que se utilizan son: Obtener, Set, Nuevo, Sumar y Remove. La parte de sustantivo del nombre del cmdlet indica a qué tipos de recursos u objetos afecta el cmdlet. Los parámetros modifican las acciones que realiza un cmdlet. Además, se presentan ejemplos de comandos para listar servicios, usuarios de Active Directory y modificar propiedades de los mismos. También se menciona el entorno gráfico Windows PowerShell ISE, que proporciona un editor de scripts, funcionalidades de depuración, una consola interactiva y varias herramientas para ayudar a los administradores a descubrir y aprender nuevas funcionalidades.

***
## Unidad 6
### Uso de Windows PowerShell para administrar un servidor de forma remota

En este artículo se describe cómo utilizar Windows PowerShell para administrar un servidor de forma remota. Para realizar la administración remota, es necesario tener Windows PowerShell en el equipo local y la Administración remota de Windows habilitada en los equipos remotos a los que se quiere conectarse. También se debe habilitar la comunicación remota de Windows PowerShell.

La Administración remota de Windows se comunica a través de HTTP, y de forma predeterminada, la Administración remota de Windows y la comunicación remota de Windows PowerShell usan el puerto TCP 5985 en las conexiones entrantes no cifradas y el puerto TCP 5986 en las conexiones entrantes cifradas.

Para ejecutar comandos remotos, varios cmdlets tienen un parámetro ComputerName que permite recuperar objetos de equipos remotos. Estos cmdlets no usan la comunicación remota de Windows PowerShell para comunicarse, por lo que se puede usar el parámetro ComputerName en estos cmdlets en cualquier equipo que ejecute Windows PowerShell.

Al conectarse a un equipo remoto y enviar un comando remoto, el comando se transmite a través de la red a una instancia de Windows PowerShell del equipo remoto y ahí se ejecuta. Los resultados del comando se devuelven al equipo local y se muestran en la sesión de Windows PowerShell en el equipo local.

Los cmdlets siguientes admiten la comunicación remota: Invoke-Command, Enter-PSSession, Exit-PSSession, Disconnect-PSSession, Receive-PSSession y Connect-PSSession. También es posible crear pestañas remotas mediante Windows PowerShell ISE.

***