# Implementación y actualización de aplicaciones

## Introducción
En este módulo, se aprende a implementar aplicaciones utilizando herramientas de administración como Intune y Configuration Manager. Además, se explora la implementación de aplicaciones a través de la directiva de grupo, una técnica importante para controlar y administrar sistemas en red. También se profundiza en la implementación de aplicaciones mediante aplicaciones de Microsoft Store, lo que amplía aún más la comprensión de diversos métodos de distribución de aplicaciones. Con estos conocimientos, se estará bien equipado para administrar y mantener varias aplicaciones en toda la organización mediante el control de estos enfoques.

### Objetivo: Después de este módulo, podrá hacer lo siguiente

* Explicar cómo implementar aplicaciones mediante Intune y Configuration Manager
* Aprender a implementar aplicaciones mediante directiva de grupo
* Describir aplicaciones de Microsoft Store
* Aprender a implementar aplicaciones mediante aplicaciones de Microsoft Store
* Aprender a configurar aplicaciones de Microsoft Store

## Unidad 2: Implementación de aplicaciones con Intune
El artículo describe cómo los administradores de TI pueden utilizar Microsoft Intune para administrar las aplicaciones cliente que los trabajadores de la empresa utilizan en sus dispositivos, ya sean de la empresa o personales. Intune ofrece diversas funcionalidades para ayudar a los administradores a implementar y administrar aplicaciones en dispositivos inscritos y no inscritos en Intune.

El ciclo de vida de la aplicación de Microsoft Intune se divide en varias fases que empiezan con la adición de la aplicación a Intune y terminan con la retirada de la aplicación del servicio. Durante el ciclo de vida de la aplicación, Intune permite a los administradores trabajar con diferentes tipos de aplicaciones, incluyendo aplicaciones escritas internamente, aplicaciones de la tienda, aplicaciones integradas y aplicaciones en Internet.

Después de agregar la aplicación a Intune, el administrador puede asignarla a usuarios y dispositivos que administre y supervisar la implementación desde el centro de administración de Endpoint Manager. Intune también permite la compra de licencias de aplicación en masa para algunas tiendas de aplicaciones, como el App Store de Apple y la Tienda de aplicaciones Windows.

Como parte del ciclo de vida de la aplicación, Intune ofrece herramientas para actualizar aplicaciones a una versión más reciente y configurar funcionalidades adicionales para algunas aplicaciones, como directivas de configuración de aplicaciones iOS y directivas de explorador administrado.

Intune también ofrece varias maneras de ayudar a proteger los datos de las aplicaciones, incluyendo el acceso condicional y las directivas de protección de aplicaciones. Por último, Intune facilita la retirada de aplicaciones del servicio cuando se vuelven obsoletas o ya no se necesitan.

En general, el artículo proporciona una visión detallada de cómo los administradores de TI pueden utilizar Intune para implementar y administrar aplicaciones en dispositivos inscritos y no inscritos en Intune, así como para proteger los datos de las aplicaciones y retirarlas del servicio cuando sea necesario.

## Unidad 3: Adición de aplicaciones a Intune
Tipo de aplicación | Descripción
-- | --
Aplicación de la Tienda | Aplicaciones cargadas en tiendas de aplicaciones como Microsoft Store, App Store o Google Play Store. El proveedor mantiene y proporciona actualizaciones de la aplicación.
Aplicaciones de Microsoft 365 | Aplicaciones que se asignan a dispositivos que ejecutan Windows o macOS. También se pueden instalar aplicaciones de Microsoft Project Online y Microsoft Visio Pro si se poseen sus licencias.
Vínculo web | Una aplicación cliente-servidor que se mantiene separada en Internet y se apunta a través de Intune.
Aplicación integrada | Facilita la asignación de aplicaciones administradas y seleccionadas como aplicaciones de Microsoft 365 a dispositivos iOS y Android.
Aplicación de línea de negocio (LOB) | Aplicación agregada desde un archivo de instalación de la aplicación. Se admite para Windows, Android e iOS.
Aplicación de Windows (Win32) | Se pueden implementar aplicaciones de línea de negocio (LOB) Win32 existentes de la organización a través de Intune en dispositivos Windows en una variedad de formatos, como archivos MSI, Setup.exe o MSP.

## Unidad 4: Administración de aplicaciones Win32 con Intune

El artículo trata sobre las funcionalidades de administración de aplicaciones Win32 en Intune. Ahora, Intune admite la administración de aplicaciones Win32, lo que brinda más opciones a los clientes para la implementación de aplicaciones. Se pueden implementar aplicaciones de 32 y 64 bits y definir dependencias de otras aplicaciones y requisitos de instalación. Para implementar aplicaciones Win32, los dispositivos deben cumplir ciertos criterios, como tener Windows 10 versión 1607 o posterior y estar unidos a Azure AD e inscritos automáticamente. 

Se requiere una herramienta de preparación de contenido de Win32 (IntuneWinAppUtil.exe) para preparar la aplicación para Intune. Una vez que se ha creado el archivo Intunewin, se puede agregar a Intune y se debe proporcionar información de la aplicación, como el nombre, la descripción, el publicador, etc. También se pueden definir los comandos de instalación y desinstalación, requisitos de la aplicación, reglas de detección de aplicaciones y códigos de retorno de la aplicación. Una vez completado el proceso de agregar la aplicación, se puede asignar como cualquier otra aplicación y se admite la optimización de la entrega y la supresión de notificaciones del sistema.

## Unidad 5: Implementar aplicaciones con Configuration Manager
Configuration Manager es una herramienta que permite administrar la implementación de aplicaciones en dispositivos. A diferencia de las directivas de grupo, Configuration Manager proporciona más flexibilidad y control para administrar el estado de las aplicaciones. Una aplicación en Configuration Manager es una caja que contiene uno o varios conjuntos de archivos de instalación de un paquete de software (conocidos como tipo de implementación) y las instrucciones necesarias para su implementación.

Algunos elementos clave del modelo de aplicación son el tipo de implementación, los requisitos, las condiciones globales, la implementación simulada, las aplicaciones de implementación, el propósito, las revisiones, los métodos de detección, las dependencias, la sustitución y los grupos de aplicaciones. La creación de una aplicación en Configuration Manager implica seleccionar la información adecuada, como el tipo de instalador, la ubicación del archivo de instalación y los requisitos, entre otros, en el Asistente para crear aplicaciones.

En resumen, Configuration Manager es una herramienta que permite una administración más eficiente y efectiva de la implementación de aplicaciones en dispositivos.

## Unidad 6: Implementación de aplicaciones con directiva de grupo
La implementación de aplicaciones con directiva de grupo permite a los administradores de TI instalar, mantener y quitar software de los equipos de una organización de manera automática y sin costo adicional en Windows Server 2022 y versiones posteriores. Se pueden administrar las fases de implementación, mantenimiento y eliminación del ciclo de vida del software con la directiva de grupo, lo que tiene ventajas como una distribución de software rápida y fácil de usar, pero también desventajas como un conjunto limitado de características y la imposibilidad de generar informes. 

El servicio Windows Installer automatiza la instalación y eliminación de aplicaciones mediante la aplicación de un conjunto de reglas de instalación definidas de forma centralizada durante el proceso de instalación. Para organizaciones más grandes con requisitos específicos, Configuration Manager proporciona características y control de nivel empresarial.

## Unidad 7: Asignación y publicación de software
La asignación y publicación de software son dos formas de implementar software para los clientes. La asignación de software instala el software para el usuario o equipo de antemano, mientras que la publicación permite que los usuarios instalen el software cuando lo necesiten. Para agregar software a un objeto de directiva de grupo (GPO), se debe agregar un nuevo paquete al nodo de Instalación de software y especificar si se asignará o publicará.

La asignación de software a un usuario anuncia el software en el menú Inicio del usuario, y la instalación comienza cuando el usuario hace doble clic en el icono de la aplicación. La asignación de software a un equipo instala el software la próxima vez que se inicie el equipo, y estará disponible para todos los usuarios del equipo. La asignación de software a un usuario es preferible cuando solo un subconjunto de usuarios usará el software o cuando hay costos de licencia asociados. La asignación de software a un equipo es preferible cuando se necesita que el software esté instalado en un conjunto específico de equipos.

La publicación de software anuncia la aplicación en el acceso directo Programas del Panel de control, y los usuarios pueden instalar la aplicación utilizando el acceso directo Instalar un programa desde la red o la activación de extensiones. La publicación de software no está disponible para equipos y las aplicaciones solo están disponibles para los usuarios que tienen permiso para instalarlas.

## Unidad 8:  Exploración de Microsoft Store para Empresas
La plataforma Microsoft Store para Empresas permite adquirir aplicaciones para la organización, administrarlas desde un portal vinculado a Microsoft Intune y sincronizarlas en Intune. También es posible supervisar las licencias disponibles y en uso y evitar la asignación e instalación de aplicaciones si el número de licencias disponibles es insuficiente. 

Es importante tener en cuenta que Microsoft Store para Empresas se retirará en el primer trimestre de 2023, pero los administradores pueden seguir aprovechando la conexión hasta entonces. A partir de marzo de 2023, Intune permitirá a los administradores examinar, implementar y supervisar aplicaciones de Microsoft Store. Además, hay mejoras en la funcionalidad más reciente de las aplicaciones de Microsoft Store con respecto a la funcionalidad heredada, y es necesario que los dispositivos cliente cumplan con ciertos requisitos previos para utilizar estas aplicaciones.

## Unidad 9: Implementación de aplicaciones de Microsoft Store
La implementación de aplicaciones en dispositivos puede ser complicada para los administradores, especialmente cuando se trabajan con muchos dispositivos y se deben administrar licencias y garantizar la compatibilidad con diferentes dispositivos. Sin embargo, utilizar aplicaciones de Microsoft Store con Intune puede simplificar este proceso al proporcionar una plataforma centralizada para administrar la implementación y las actualizaciones de aplicaciones. Además, Intune proporciona controles granulares para administrar la asignación de aplicaciones y las licencias, lo que garantiza que solo los usuarios autorizados tengan acceso a aplicaciones específicas.

Los pasos necesarios para agregar e implementar una aplicación de Microsoft Store son los siguientes:

Paso 1: Agregar una aplicación desde Microsoft Store en el centro de administración de Microsoft Intune, seleccionando Aplicaciones > Todas las aplicaciones > Agregar y luego seleccionando Aplicación de Microsoft Store (nueva) en la sección Aplicación de la Tienda. La experiencia de creación de aplicaciones tiene tres pasos: Información de la aplicación, Asignaciones y Configuraciones.

Paso 2: Buscar la aplicación en Microsoft Store utilizando la barra de búsqueda y seleccionar la aplicación deseada para implementar. Los campos de la información de la aplicación, como el nombre, la descripción y el publicador, se rellenan automáticamente a partir de los metadatos de la tienda.

En resumen, la integración de aplicaciones de Microsoft Store con Intune simplifica la implementación y administración de aplicaciones, lo que reduce la carga de trabajo en los administradores y garantiza un proceso de administración de aplicaciones optimizado y eficaz.

## Unidad 10: Actualización de aplicaciones de Microsoft Store con Intune
Mantener las aplicaciones actualizadas para garantizar la seguridad, la estabilidad y la experiencia general del usuario. Además, señala que las aplicaciones obsoletas pueden ser incompatibles con los sistemas operativos y otros componentes de software, lo que puede provocar problemas de rendimiento o incluso bloqueos de la aplicación.

Actualizar eficazmente las aplicaciones de Microsoft Store con Intune, lo que garantiza que el equipo siga siendo productivo y seguro con las últimas características y mejoras. También se habla de las aplicaciones Win32 de Microsoft Store, que están actualmente en versión preliminar, y de cómo Intune toma el control de la administración de la aplicación cuando una aplicación Win32 de Microsoft Store se publica en un dispositivo con la opción "Requerido", pero ya está instalada.

Las restricciones de directivas de grupo de Store que pueden afectar a las implementaciones de aplicaciones de Microsoft Store y proporciona detalles sobre cómo configurarlas correctamente. En general, el texto destaca la importancia de mantener las aplicaciones actualizadas para proteger la seguridad y la privacidad de los usuarios, y cómo Intune puede ayudar a garantizar que las aplicaciones estén actualizadas y sean seguras.

## Unidad 11: Asignación de aplicaciones a los empleados de la empresa

La asignación de aplicaciones a los empleados de una empresa se puede hacer mediante Microsoft Intune. Es posible asignar una aplicación a un dispositivo, independientemente de si este está o no administrado por Intune. Sin embargo, la opción de implementación disponible solo se admite para dispositivos totalmente administrados de Android Enterprise (COBO) y dispositivos corporativos con habilitación personal de Android Enterprise (COPE). 

Las diversas opciones para asignar aplicaciones a usuarios y dispositivos son: asignar a usuarios, asignar a dispositivos, asignar aplicaciones encapsuladas o aplicaciones que incorporan el SDK de Intune, asignar aplicaciones como disponibles, asignar aplicaciones como obligatorias, desinstalar aplicaciones, y recibir actualizaciones de aplicaciones de Intune. Las asignaciones disponibles solo son válidas cuando se asignan a grupos de usuarios, no a grupos de dispositivos. 

Las aplicaciones Win32 se pueden asignar a grupos de usuarios o de dispositivos. Para asignar una aplicación, se debe iniciar sesión en el Centro de administración de Microsoft Intune y seguir unos pasos sencillos que incluyen la selección de la aplicación, la apertura del panel Agregar grupo que está relacionado con la aplicación y la elección del tipo de asignación que se desea hacer. También se dan algunas notas específicas para las aplicaciones iOS/iPadOS y Android.

