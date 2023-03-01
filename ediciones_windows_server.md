# Seleccionar las ediciones de Windows Server, las opciones de mantenimiento y la activación


## Introducción

Seleccione una edición adecuada de Windows Server 2019 y, a continuación, aprenda a elegir la opción de mantenimiento y el método de activación adecuados.

### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Seleccione ediciones de Windows Server 2019.
- Elija un canal de servicio de Windows Server.
- Describir las licencias y la activación.
- Implementar la activación automática de máquina virtual (AVMA)

## Unidad 2
### Elegir una edición de Windows Server

La edición Windows Server 2019 Essentials está diseñada para pequeñas empresas y admite hasta 25 usuarios y 50 dispositivos. Los usuarios no necesitan licencias de acceso de cliente para conectarse al servidor, pero no se puede aumentar el límite de 25 usuarios. Esta edición admite dos núcleos de procesador y hasta 64 GB de RAM. También incluye compatibilidad con Azure AD y es recomendable que las pequeñas empresas pasen a Microsoft 365 en lugar de implementar Windows Server 2019 Essentials.

La edición Windows Server 2019 Standard es para entornos de servidor físicos con poca o ninguna virtualización. Admite hasta 64 sockets y hasta 4 TB de RAM y proporciona la mayoría de los roles y características disponibles en Windows Server. Incluye licencias para hasta dos máquinas virtuales que ejecutan Windows Server.

La edición Windows Server 2019 Datacenter es para infraestructuras altamente virtualizadas, incluidos los entornos de nube privada e híbridos. Admite hasta 64 sockets, hasta 640 núcleos de procesador y hasta 4 TB de RAM. Incluye licencias de máquina virtual ilimitadas basadas en Windows Server para las máquinas virtuales que se ejecutan en el mismo hardware. También incluye características como Espacios de almacenamiento directo y réplica de almacenamiento, junto con características y máquinas virtuales blindadas para escenarios de centros de datos definidos por software.

La edición Hyper-V Server 2019 actúa como un servidor de virtualización independiente para las máquinas virtuales y no tiene ningún costo de licencia. Admite hasta 64 sockets y hasta 4 TB de RAM. Admite la unión a un dominio, pero no admite roles de Windows Server que no sean características limitadas de servicio de archivos. Esta edición no tiene ninguna GUI, pero sí tiene una interfaz de usuario que muestra un menú de tareas de configuración y puede ser administrada de forma remota mediante herramientas de administración remota.

Al elegir una edición de Windows Server 2019, el equipo de planeación de Contoso debe considerar las necesidades de sus entornos de servidor, como la cantidad de usuarios y dispositivos, la virtualización y los roles de Windows Server necesarios.

## Unidad 3
### Seleccionar un canal de servicio

En resumen, al seleccionar un canal de servicio en Windows Server, se puede elegir entre el canal de mantenimiento a largo plazo (LTSC) y el canal semestral (SAC). LTSC ofrece nuevas funcionalidades de características durante la vida útil del servidor y se publica cada dos o tres años, con cinco años de soporte estándar y cinco años de soporte extendido. 

SAC, por otro lado, solo está disponible como imágenes de contenedor Server Core o Nano Server y se limita a los clientes de software Assurance y en la nube. Se publica dos veces al año, con una duración de soporte de 18 meses. Las características se acumulan y se entregan a LTSC en la siguiente versión principal. 

Se recomienda LTSC para cargas de trabajo tradicionales y roles de infraestructura, mientras que SAC es adecuado para aplicaciones contenedorizadas y hosts de contenedor que se benefician de la adaptación de nuevas características. No se puede realizar una actualización local desde una versión de LTSC a una versión de SAC.

***

## Unidad 4
### Licencia y activación de Windows Server

En resumen, la elección del modelo de licencias y activación de Windows Server dependerá de las características del entorno de la organización. Existen diferentes características de licencia basadas en la edición de Windows Server que se decida implementar. La edición Essentials se licencia por servidor e incluye licencias de acceso de cliente para 25 usuarios y está limitada a 2 sockets. La edición Standard y Datacenter se licencian por núcleo. Además, cada usuario o dispositivo autenticado que se conecta al servidor para cualquier propósito debe tener una licencia de acceso de cliente (CAL).

Es importante tener en cuenta que Windows Server requiere activación después de la instalación para asegurarse de que la organización tiene las licencias adecuadas y recibir notificaciones de actualizaciones de productos. Hay dos estrategias de activación: manual y automática. La activación manual se realiza mediante la clave de producto comercial o la clave de activación múltiple (MAK). Las claves OEM son un tipo especial de clave de activación que se usa con equipos que ejecutan sistemas operativos cliente de Windows, pero rara vez se usan con equipos que ejecutan sistemas operativos Windows Server.

***

## Unidad 5
### Implementar la activación automática de máquina virtual

La activación automática de máquinas virtuales (AVMA) es un método para administrar las licencias y la activación de nuevas máquinas virtuales en un entorno virtualizado. AVMA enlaza la activación de la máquina virtual al servidor de Hyper-V con licencia, lo que permite la activación automática de la máquina virtual al iniciarse. Además, AVMA ofrece informes en tiempo real sobre el uso y datos históricos sobre el estado de licencia de la máquina virtual.

Para implementar AVMA, se debe usar un host de virtualización que ejecute Windows Server Datacenter, Windows Server 2016 Datacenter o Windows Server 2012 Datacenter R2. Luego, se debe instalar el rol de servidor de Hyper-V en el host y crear una máquina virtual. Para activar la máquina virtual, se debe instalar la clave de AVMA correspondiente a la edición del sistema operativo en la máquina virtual utilizando el comando de Windows PowerShell "slmgr /ipk <AVMA_key>".

Las claves de AVMA disponibles varían según la versión del sistema operativo y la edición, y se pueden encontrar en la documentación de Microsoft. Es importante tener en cuenta que este método de activación no funciona con otras tecnologías de servidor de virtualización.
***