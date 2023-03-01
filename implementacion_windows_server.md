# Implementación de Windows Server

## Introducción

Obtenga información sobre cómo instalar e implementar Windows Server 2019 con aceleradores de implementación, características a petición y Servicios de implementación de Windows (WDS).

### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Explicar la diferencia entre Server Core y la Experiencia de escritorio.
- Enumerar los requisitos de hardware para Windows Server 2019.
- Describir las opciones de implementación disponibles de Windows Server.
- Describir los aceleradores de implementación.
- Habilitar características a petición.
- Implementar Windows Server con WDS.
***

## Unidad 2
### Comparación de Server Core y Experiencia de escritorio

Al instalar Windows Server 2019, debe elegir entre instalar el servidor con o sin la Experiencia de escritorio. Server Core es una instalación de Windows Server sin la Experiencia de escritorio y está disponible para las ediciones Standard y Datacenter. Puede administrar y configurar Server Core en el propio servidor a través de PowerShell, la línea de comandos o a través de la herramienta basada en texto denominada Sconfig. La administración remota es el método normal de administración del servidor mediante el uso de varias herramientas. 

Server Core tiene ventajas sobre Windows Server con Experiencia de escritorio y es la instalación recomendada para la mayoría de los escenarios, pero puede que no sea adecuado en todos los casos. Aunque algunos roles de servidor no están disponibles, en las implementaciones de Server Core están disponibles varios roles de servidor. Después de instalar Windows Server, normalmente debe completar varias acciones, las cuales se pueden realizar mediante Sconfig o herramientas como Windows Admin Center y la comunicación remota de PowerShell.

***

## Unidad 3
### Identificación de los requisitos de hardware para Windows Server 2019

Antes de implementar Windows Server 2019 en una máquina física o virtual, es importante asegurarse de que se cumplan los requisitos mínimos de hardware, que incluyen una arquitectura de procesador de 64 bits, al menos 1.4 GHz de velocidad de procesador, 512 MB de RAM (800 MB para máquinas virtuales durante la instalación), y 32 GB de espacio en disco duro. Además, se necesitarán adaptadores de red y almacenamiento compatibles con PCI Express y un Módulo de plataforma segura (TPM) para implementar algunas características de seguridad. Los requisitos específicos pueden variar dependiendo de los servicios y características del servidor, la carga en el servidor y la capacidad de respuesta deseada.
***

## Unidad 4
### Elección de una opción de implementación

La primera decisión que debe tomar el administrador es si quiere realizar actualizaciones locales para los servidores existentes o migrar las cargas de trabajo a los equipos con servidor Windows Server 2019 recién implementados.

Se describe que una actualización local implica la actualización de un sistema operativo Windows Server en el servidor que ejecuta una versión anterior de Windows Server, manteniendo los archivos, la configuración y las aplicaciones que están instaladas en el servidor original. La decisión de realizar una actualización local depende de varios escenarios, como la compatibilidad de hardware y software, la necesidad de conservar los datos de usuario y permisos de seguridad existentes y la necesidad de mantener roles, características y configuraciones específicos.

Por otro lado, se describe la migración del servidor, que implica implementar servidores con el sistema operativo Windows Server 2019 instalado y no afectará a la infraestructura de TI actual. La migración permite realizar pruebas en un entorno independiente y garantiza que la migración no afecte a la disponibilidad de los servicios actuales que proporciona el software. Además, se instalan las nuevas mejoras del sistema operativo de manera predeterminada.

En general, se concluye que la elección entre una actualización local y una migración dependerá de las necesidades y características específicas de la organización.
***

## Unidad 5
### Exploración de los aceleradores de implementación

El artículo habla sobre el uso de aceleradores de soluciones para ayudar en la planificación y migración a Windows Server 2019. Uno de estos aceleradores es Microsoft Deployment Toolkit (MDT), que permite automatizar la implementación de sistemas operativos y aplicaciones en equipos de escritorio, portátiles, tabletas y servidores de la empresa. 

MDT también permite crear y personalizar imágenes de arranque e instalación. Otro acelerador es Microsoft Assessment and Planning Toolkit (MAP), que analiza el inventario de la infraestructura de servidores de una organización y crea informes que se pueden usar para planes de actualización y migración. MAP está disponible para Windows Server 2019, Windows 10 y otros escenarios, como la evaluación del entorno para Microsoft 365 y Office 2019, ajuste de tamaño de las necesidades de virtualización de escritorio para la Infraestructura de escritorio virtual (VDI) y migración a una máquina virtual de Microsoft Azure, entre otros.

***

## Unidad 6
### Instalación de características a petición

En este tutorial se explica qué son las características a petición en Windows Server, las cuales permiten instalar aplicaciones que dependen de archivos binarios y paquetes de la Experiencia de escritorio que no están presentes en Server Core. Estas características no se instalan previamente y se pueden obtener a través de Windows Update o descargando el archivo de imagen ISO del centro de servicios de licencias por volumen de Microsoft.

Para instalar las características a petición, se pueden seguir dos métodos: a través de Windows Update mediante PowerShell, o descargando el archivo ISO y montándolo en una sesión de PowerShell con privilegios elevados. En ambos casos, se debe reiniciar el servidor después de la instalación. Las características disponibles después de la instalación incluyen el Visor de eventos, Monitor de rendimiento, Monitor de recursos, Administrador de dispositivos, Microsoft Management Console, Explorador de archivos, Windows PowerShell ISE, Administrador de clústeres de conmutación por error, Administrador de Hyper-V, Programador de tareas, entre otros.

***

## Unidad 7
### Uso de WDS para implementar Windows Server

WDS (Windows Deployment Services) es un rol de servidor de Windows Server que permite implementar actualizaciones o instalaciones del sistema operativo Windows. WDS se basa en una instalación basada en red que admite la implementación en equipos que no tienen ningún sistema operativo instalado y proporciona soluciones de implementación de un extremo a otro para equipos cliente y servidor. El uso de WDS permite reducir el esfuerzo de administración durante la implementación del sistema operativo, ya que las organizaciones que lo usan requieren poca interacción de los usuarios al implementar los sistemas operativos. 

El rol de WDS consta de dos componentes: el servidor de transporte y el servidor de implementación. El componente del servidor de transporte proporciona la funcionalidad de red principal de WDS para la transmisión por multidifusión. El servidor de implementación utiliza el motor de multidifusión que proporciona el componente del servidor de transporte para insertar imágenes de sistema operativo a través de la red. Además, el servidor de implementación proporciona un servidor basado en el entorno de ejecución previo al arranque (PXE), un almacén de imágenes, un cliente WDS y un servidor TFT.
***




