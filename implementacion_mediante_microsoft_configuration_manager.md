# Implementación mediante Microsoft Configuration Manager

## Introducción

En resumen, tanto Microsoft Deployment Toolkit (MDT) como Configuration Manager comparten una interfaz de implementación del sistema operativo similar. Sin embargo, MDT se enfoca principalmente en la implementación del sistema operativo, mientras que Configuration Manager ofrece una solución más completa para administrar clientes. En este módulo se describen las tareas rutinarias que los administradores suelen realizar mediante Configuration Manager.

### Objetivos: Después de completar este módulo, podrá

* Descripción de las funcionalidades de Configuration Manager
* Descripción de los componentes clave de Configuration Manager
* Descripción de la solución de problemas con implementaciones de Configuration Manager

## Unidad 2: Exploración de la implementación de clientes mediante Configuration Manager
En esta unidad se explora la implementación de clientes mediante Configuration Manager en el contexto de Microsoft Endpoint Manager, que es un conjunto de herramientas que ayudan a desbloquear muchos de los escenarios y desafíos a los que se enfrentan las empresas en la actualidad. Configuration Manager se usa tradicionalmente para la administración de equipos de escritorio, servidores y portátiles en la red o en Internet a través de una red perimetral, pero su integración con Azure Active Directory, la pila de seguridad de Microsoft Defender y la consola de administración de Endpoint Manager lo hace un único panel de cristal que nunca ha sido tan relevante como ahora. 

Microsoft Deployment Toolkit se usa comúnmente junto con Configuration Manager por el valor adicional y la flexibilidad que aporta, pero con los avances en Configuration Manager, muchas de las opciones de MDT que antes eran innovadoras ahora se pueden realizar de otra manera. La implementación de clientes mediante Configuration Manager puede ser útil para la entrega del sistema operativo y las aplicaciones, así como para el mantenimiento y la administración del dispositivo.

## Unidad 3: Examen de los componentes de implementación de Configuration Manager
El examen de los componentes de implementación de Configuration Manager incluye varias partes importantes. En primer lugar, las imágenes de arranque, que son imágenes de Windows PE que permiten iniciar una implementación de Windows a través de varios medios, como CD, ISO, USB o la red. Configuration Manager proporciona dos imágenes de arranque predeterminadas para plataformas x86 y x64 que se almacenan en carpetas específicas en el servidor de sitio. Es importante tener en cuenta la arquitectura adecuada para el equipo de destino, asegurarse de incluir los controladores necesarios y las aplicaciones necesarias.

Las imágenes del sistema operativo son otra parte importante de la implementación de Configuration Manager. Estas se almacenan en archivos WIM y representan una recopilación comprimida de carpetas y archivos de referencia que se necesitan para instalar y configurar correctamente un sistema operativo en un equipo. También existen paquetes de actualización del sistema operativo que sirven como archivos de origen para una actualización del sistema operativo o para entregar una imagen original.

Otro componente importante son los controladores de dispositivos. Configuration Manager proporciona un catálogo de controladores con referencias a todos los controladores de dispositivos que se importan a Configuration Manager. Los controladores pueden ser instalados en equipos de destino sin incluirlos en la imagen del sistema operativo que se va a implementar. La administración de unidades es un tema de la comunidad de implementación con muchas estrategias y técnicas diferentes para lograr objetivos similares. Configuration Manager permite tener la seguridad de que solo se aplican los controladores correctos a un elemento de hardware, aunque de forma estática.

## Unidad 4: Administración de la implementación de cliente mediante Configuration Manager
La administración de la implementación de cliente mediante Configuration Manager implica el uso de secuencias de tareas y colecciones de implementaciones. Las secuencias de tareas funcionan de manera similar a las de MDT y permiten la flexibilidad de recurrir a otros elementos dentro de ella, como paquetes y scripts creados por la aplicación. Después de crear la secuencia de tareas, se puede dirigir a ella en una colección de implementaciones para permitir la entrega correcta. Configuration Manager cuenta con colecciones integradas para operaciones comunes, y también puede crear colecciones personalizadas para satisfacer las necesidades de administración de cliente y para realizar operaciones en varios recursos a la vez.

La implementación se controla mediante una combinación de secuencias de tareas y colecciones de destino en las que residen los objetos. La colección de equipos desconocidos ofrece la flexibilidad de presentar cualquier dispositivo nuevo adquirido con la capacidad de iniciar una secuencia de tareas creada. Configuration Manager también proporciona opciones para solucionar problemas en caso de que algo salga mal durante el proceso de entrega de Windows.

## Unidad 5: Planeamiento de actualizaciones locales mediante Configuration Manager
El proceso de actualización local de Windows consiste en usar el programa de instalación de Windows, que realiza comprobaciones de compatibilidad antes de la instalación y conserva las aplicaciones y el estado del usuario. Sin embargo, la ejecución manual de la instalación no es escalable, por lo que se recomienda una secuencia de tareas utilizando herramientas como MDT y Configuration Manager. 

Es importante evaluar el entorno y los clientes antes de hacer la actualización y considerar factores como el sistema operativo y edición, recursos de hardware adecuados, compatibilidad de hardware y aplicaciones con Windows 11, sistema operativo de 32 bits, idioma del SO, arranque dual/arranque múltiple y Windows To Go/VHD. Si se produce un error durante la actualización, se puede reiniciar el dispositivo y ejecutar la herramienta de reparación de inicio del sistema operativo original para restaurar el sistema operativo original. Si no se admite la ruta de actualización, se debe realizar una instalación nueva del sistema operativo.

