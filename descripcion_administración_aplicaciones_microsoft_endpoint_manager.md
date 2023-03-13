# Descripción de la administración de aplicaciones con Microsoft Endpoint Manager


## Introducción

Microsoft Intune puede servir para administrar las aplicaciones que el personal de una compañía usa en sus dispositivos. Esta funcionalidad se conoce como administración de aplicaciones móviles (MAM). MAM de Intune se ha concebido para proteger los datos de la organización en el nivel de aplicación, incluidas las aplicaciones personalizadas y las aplicaciones de la tienda. La administración de aplicaciones se puede usar en dispositivos tanto propiedad de la organización como personales. Cuando se usa en dispositivos personales, solamente se administran el acceso y los datos relacionados con la organización.


### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Configurar y proteger las aplicaciones de la organización.
* Comprender el ciclo de vida de la aplicación.
* Aplicar el marco de protección de datos usando directivas de protección de aplicaciones
***

## Unidad 2
### Descripción del ciclo de vida de la administración de aplicaciones
El ciclo de vida de la administración de aplicaciones en Intune y Configuration Manager comienza con la adición de la aplicación y avanza a través de varias fases hasta que se elimina la aplicación. 

El primer paso es agregar o crear la aplicación, y luego se implementa en dispositivos o usuarios específicos. Las aplicaciones también se pueden configurar, estableciendo valores y directivas específicas para la instalación y actualización de aplicaciones. La protección de datos es una consideración importante en la administración de aplicaciones, y las aplicaciones se pueden proteger mediante el acceso condicional y las directivas de protección de aplicaciones. 

Por último, las aplicaciones obsoletas se pueden quitar de los dispositivos mediante la desinstalación o eliminación de todas las implementaciones y referencias a la aplicación.

***

## Unidad 3
### Configuración de aplicaciones
Las directivas de configuración de aplicaciones son herramientas que permiten seleccionar los valores de configuración de una aplicación y asignarlos automáticamente a los usuarios finales antes de ejecutar la aplicación. Estos valores de configuración son únicos para cada aplicación y permiten personalizarla mediante la configuración y administración de aplicaciones.

La utilización de directivas de configuración de aplicaciones reduce los errores de configuración por parte de los usuarios finales y ayuda a mantener la coherencia en la configuración de la compañía, lo que reduce las llamadas al departamento de soporte técnico. Los desarrolladores de la aplicación deciden los parámetros de configuración disponibles y se debe revisar la documentación del proveedor para conocer qué configuraciones están disponibles.

Para obtener más información sobre la configuración de aplicaciones, consulte las directivas de configuración de aplicaciones para Microsoft Intune y el planeamiento y configuración de la administración de aplicaciones en Configuration Manager.
***

## Unidad 4
### Protección de aplicaciones
Las directivas de protección de aplicaciones en Intune ayudan a proteger los datos de la organización en dispositivos móviles, aislando los datos personales de los datos de la organización y limitando las acciones que los usuarios pueden realizar con los datos de la organización, como copiar y pegar o guardar y ver. 

Las directivas de protección de aplicaciones se pueden aplicar en dispositivos inscritos en Intune o en otro servicio de administración de dispositivos móviles (MDM) o en dispositivos que no estén inscritos en ningún servicio MDM. Las directivas de protección de aplicaciones con inscripción en MDM ofrecen una capa adicional de protección al permitir que el departamento de TI controle los datos de la organización mientras los usuarios finales mantienen el control y la privacidad de sus datos personales. Además, se pueden usar directivas de protección de aplicaciones con y sin MDM al mismo tiempo. Para obtener más información sobre la protección de aplicaciones en Intune, se puede consultar la guía general de directivas de protección de aplicaciones.
***

## Unidad 5
### Aplicaciones protegidas
Intune ofrece aplicaciones protegidas con características especiales de administración de aplicaciones móviles, que están habilitadas con un amplio conjunto de directivas de protección de aplicaciones móviles. Estas aplicaciones permiten restringir funciones como Copiar y pegar y Guardar como, configurar vínculos web para abrir dentro del explorador de Microsoft seguro y habilitar el uso de varias identidades y el acceso condicional de nivel de aplicación. 

Las aplicaciones protegidas también permiten aplicar directivas de prevención de pérdida de datos sin tener que administrar el dispositivo del usuario, habilitar la protección de aplicaciones sin necesidad de inscripción y proteger aplicaciones en dispositivos administrados con herramientas de EMM de terceros. Se pueden usar herramientas como el SDK de aplicaciones de Intune o el App Wrapping Tool para iOS o Android para crear aplicaciones protegidas y administrarlas con Intune. Un ejemplo de una aplicación protegida que se puede administrar con Intune es Outlook para iOS y Android.
***

## Unidad 6
### Aplicación del marco de protección de datos
El marco de protección de datos de Intune utiliza directivas de protección de aplicaciones (APP) para garantizar que los datos de una organización permanezcan seguros o se encuentren contenidos en una aplicación administrada, independientemente de si el dispositivo está inscrito. 

Hay tres niveles de configuración de APP: protección de datos empresariales básica, protección de datos empresariales mejorada y protección de datos empresariales elevada. Cada nivel tiene recomendaciones específicas sobre cómo configurar las directivas para cumplirlo. Microsoft ha incluido una taxonomía similar en Windows 10/11 para ayudar a las organizaciones a priorizar los esfuerzos de protección de los puntos de conexión de los clientes.
***


