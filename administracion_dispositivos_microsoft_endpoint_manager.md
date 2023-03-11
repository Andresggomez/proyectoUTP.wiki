# Descripción de la administración de dispositivos con Microsoft Endpoint Manager


## Introducción

Como parte de la administración de dispositivos, Microsoft Endpoint Manager ayuda a proteger los datos de los dispositivos, a administrar las asignaciones de directivas, a garantizar un acceso adecuado a los dispositivos, a poner en marcha reglas de seguridad de dispositivos y a resolver problemas de cumplimiento de dispositivos.

Todos los dispositivos que administra tienen un ciclo de vida. Microsoft Intune y Microsoft Endpoint Configuration Manager pueden ayudarle a administrar este ciclo de vida: desde la inscripción del dispositivo, pasando por la configuración y la protección, hasta su retirada cuando ya no sea necesario.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Aprovisionar los dispositivos de la organización.
* Describir el ciclo de vida de la administración de dispositivos
* Describir los diferentes tipos de métodos de inscripción disponibles con Microsoft Endpoint Manager
***

## Unidad 2
### Descripción del aprovisionamiento
El aprovisionamiento es el proceso mediante el cual una organización distribuye dispositivos nuevos o reasignados a sus usuarios. El proceso de aprovisionamiento implica que el usuario inicie sesión en el dispositivo y lo conecte a la organización, lo que puede incluir la inscripción en Intune o Configuration Manager. Es posible inscribir dispositivos con estas plataformas durante o después del proceso de aprovisionamiento, dependiendo de las necesidades particulares.

El aprovisionamiento moderno es una opción que reporta ventajas como la reducción de la carga de trabajo de TI, el aprovisionamiento de autoservicio directamente por parte de los usuarios finales, la aceleración de la productividad de los usuarios finales, el aumento de la seguridad integrada y la reducción de los gastos operativos.

Para aprovisionar dispositivos Windows, se puede usar Windows AutoPilot, que simplifica el proceso de inscripción de dispositivos en Intune. Hay cuatro tipos de implementación de Windows AutoPilot: el modo de autoimplementación para dispositivos de pantalla completa, el modo White Glove para asociados o personal de TI, el modo de AutoPilot para dispositivos existentes y el modo controlado por el usuario para usuarios tradicionales.

Para aprovisionar dispositivos Apple, se puede usar Apple Business Manager (ABN) o Apple School Manager (ASM). Intune se puede configurar para inscribir dispositivos iOS/iPadOS/macOS adquiridos a través de la Inscripción automatizada de dispositivos de Apple. La Inscripción de dispositivos automatizada permite inscribir una gran cantidad de dispositivos sin siquiera tocarlos.

Para aprovisionar dispositivos Android de propiedad corporativa, se puede usar el programa zero-touch de Android Enterprise. Cuando el dispositivo se inicia, comprueba si se tiene asignada una configuración de empresa y, si es así, inicia el proceso de aprovisionamiento de dispositivo totalmente administrado.
***

## Unidad 3
### Inscripción de dispositivos
La inscripción de dispositivos es un paso importante para proteger los dispositivos que acceden a los recursos de la organización. En Intune, la inscripción de un dispositivo significa que el dispositivo está conectado y reconocido por Intune mediante un certificado de administración de dispositivos móviles (MDM). Existen varios métodos para inscribir dispositivos, y cada uno depende de la propiedad del dispositivo (corporativa o personal), del tipo de dispositivo o plataforma (iOS/iPadOS, Windows, Android, macOS) y de los requisitos de administración de dispositivos (restablecimiento, afinidad y bloqueo).

Los dispositivos corporativos (COD) se refieren a dispositivos propiedad de la empresa, como teléfonos, tabletas y equipos facilitados por la empresa. La inscripción de COD permite escenarios como la inscripción automática, el uso compartido de dispositivos o los requisitos de inscripción autorizada previamente. Los dispositivos iOS/iPadOS se pueden inscribir directamente a través de las herramientas de inscripción automatizada de dispositivos de Apple. Los dispositivos de propiedad personal (BYOD) son dispositivos que los usuarios traen a la organización, y los usuarios pueden instalar y ejecutar la aplicación Portal de empresa para inscribir sus dispositivos BYOD.

Endpoint Manager puede administrar diferentes tipos de dispositivos, como iOS/iPadOS, Windows, Android y macOS, cada uno con diferentes métodos de inscripción, configuraciones y acciones remotas. Además, la organización puede requerir acciones iniciales específicas, como el restablecimiento, la afinidad de usuario y el bloqueo, para garantizar la protección y un acceso seguro a los dispositivos.

En resumen, la inscripción de dispositivos es un paso crucial para proteger los recursos de la organización, y existen varios métodos y requisitos de administración de dispositivos disponibles en función de la propiedad y el tipo de dispositivo.
***

## Unidad 4
### Descripción de la configuración del dispositivo
Se pueden habilitar o deshabilitar características y opciones de configuración mediante la creación de perfiles de configuración en Intune. Estos perfiles pueden ser asignados a diferentes dispositivos y plataformas, como iOS/iPadOS, administrador de dispositivos Android, Android Enterprise y Windows. Los perfiles de configuración permiten realizar distintas tareas, como bloquear controles ActiveX en Internet Explorer, permitir el uso de impresoras AirPrint, permitir o impedir el acceso a Bluetooth, crear perfiles Wi-Fi o VPN, administrar actualizaciones de software y ejecutar un dispositivo Android como dispositivo de pantalla completa dedicado.
***

## Unidad 5
### Protección de dispositivos
La protección de dispositivos es una tarea importante en el sector de las TI. Intune proporciona funciones para proteger los dispositivos de posibles ataques malintencionados o accesos no autorizados. Se pueden restringir características de hardware, requerir que los dispositivos sean conformes y proteger aplicaciones y datos mediante directivas de administración de aplicaciones móviles (MAM). 

También se puede agregar una capa extra de protección mediante autenticación multifactor o Windows Hello para empresas. Además, Intune y Configuration Manager pueden ayudar a administrar las actualizaciones de software de los dispositivos para mantenerlos actualizados y protegidos contra amenazas de seguridad.
***

## Unidad 6
### Retirada de dispositivos
Cuando se pierde, roba o se necesita reemplazar un dispositivo en una empresa, es necesario retirarlo o borrarlo. En Intune, se pueden configurar acciones para retirar dispositivos que no cumplan las reglas de la organización. 

Es importante destacar que la acción de retirada en Intune solo borra los datos de la aplicación administrada, configuración y perfiles de correo electrónico asignados, pero no borra los datos personales del usuario del dispositivo. La retirada se producirá la próxima vez que el dispositivo se registre y reciba la acción remota de retirada. Si se quiere quitar dispositivos obsoletos inmediatamente, se debe usar la acción "Eliminar".
***

## Unidad 7
### Descripción de los métodos de inscripción de dispositivos
Los diferentes tipos de dispositivos, como iOS/iPadOS, Windows, Android y macOS, tienen distintos métodos de inscripción que se adaptan a sus características y necesidades. En iOS/iPadOS y macOS, se pueden inscribir dispositivos utilizando el método Bring Your Own Device (BYOD), que permite a los usuarios inscribir su dispositivo con Intune, o mediante el administrador de inscripciones de dispositivos (DEM), que se usa para inscribir y administrar varios dispositivos de propiedad corporativa. 

Para Windows, se pueden usar BYOD, Autopilot o inscripción masiva para inscribir dispositivos, según las necesidades de la organización. En Android, los usuarios finales pueden inscribir sus dispositivos personales o de propiedad corporativa a través de BYOD o la aplicación Portal de empresa, mientras que la inscripción corporativa se realiza a través de una cuenta de administrador de inscripción de dispositivos (DEM). Además, Android Enterprise contempla dos modos específicos: dispositivos de propiedad corporativa y perfiles de trabajo, que permiten separar los datos personales de los de trabajo en los dispositivos de los usuarios finales.
***