# Protección del entorno de puntos de conexión con Microsoft Endpoint Manager


## Introducción
Microsoft Endpoint Manager es una herramienta que ayuda a proteger los recursos digitales de una organización, como dispositivos, aplicaciones y datos. Las opciones de configuración se establecen a través del centro de administración de Endpoint Manager y se aplican a través de directivas. Estas directivas se pueden asignar a grupos específicos de usuarios o dispositivos. El artículo utiliza el ejemplo de un requisito de seguridad que obliga a los usuarios a usar un PIN para acceder a los dispositivos y muestra cómo se puede implementar esto usando Microsoft Intune y las directivas de configuración.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Administrar y proteger los dispositivos, las aplicaciones y los datos de la organización
* Describir las principales consideraciones de la administración de puntos de conexión al usar el entorno de puntos de conexión y las plataformas disponibles
***

## Unidad 2
### Administración y protección de dispositivos
Las directivas de dispositivos en Microsoft Intune permiten proteger y administrar los dispositivos y datos almacenados en ellos. Intune ofrece características y opciones de configuración que se pueden habilitar o deshabilitar en cada dispositivo de la organización, y estas opciones se agregan a los perfiles de configuración. Los perfiles se pueden crear para diferentes dispositivos y plataformas, y se aplican o asignan a los dispositivos mediante Intune. Los tipos de directivas de dispositivo que se pueden realizar con Intune incluyen restringir, resetear, requerir, configurar, proteger, controlar y retirar.


Directiva de configuración | Ejemplo
-- | --
Restricción de características de hardware | Restringir el uso de la cámara o Bluetooth en el dispositivo.
Restablecimiento de códigos de acceso | Restablecer el código de acceso de un dispositivo si el usuario no puede acceder a él.
Requisitos de protección de dispositivos | Exigir a los usuarios el uso de un PIN para acceder al dispositivo.
Configuración de aplicaciones | Configurar aplicaciones conformes y recibir alertas si se instala una aplicación no conforme.
Protección de aplicaciones y datos | Proteger las aplicaciones y los datos en el dispositivo.
Protección de dispositivos según la identidad | Agregar una capa extra de protección a los dispositivos según la identidad.
Configuración de Windows Hello | Configurar el método alternativo de inicio de sesión de Windows 10 y versiones posteriores.
Retirada de dispositivos y eliminación de datos | Retirar un dispositivo de la organización y quitar los datos de dicho dispositivo.
Configuración de correo electrónico | Permitir a los usuarios acceder al correo electrónico corporativo en sus dispositivos personales sin configuración adicional.


## Unidad 3
### Administración y protección de aplicaciones
Microsoft Intune proporciona características para administrar y proteger aplicaciones y datos, incluyendo directivas de administración de aplicaciones móviles (MAM) que se pueden usar sin administrar el dispositivo. MAM se puede configurar de dos formas: utilizando MDM junto con MAM o usando MAM sin inscripción de dispositivos (MAM-WE). La última opción permite a los administradores de TI administrar aplicaciones en dispositivos que no están inscritos con MDM de Intune.

Las directivas de aplicaciones se utilizan para configurar y proteger aplicaciones y se pueden asignar a dispositivos y usuarios de la organización. Algunas acciones que se pueden realizar con las directivas de aplicaciones son: asignar aplicaciones a dispositivos y usuarios, usar directivas de configuración de aplicaciones para controlar el comportamiento de inicio de las aplicaciones, limitar las acciones de copiar y pegar en otras aplicaciones y requerir un PIN para acceder a una aplicación.
***

## Unidad 4
### Administración y protección de los datos de la organización
Endpoint Manager de Microsoft nos permite administrar y proteger los datos de nuestra organización para prevenir pérdidas de datos y accesos no autorizados.

**Para evitar pérdidas de datos,** podemos configurar directivas de protección de aplicaciones en Microsoft Intune para proteger los datos de la empresa en dispositivos propiedad de los usuarios. Estas directivas también funcionan en dispositivos administrados con soluciones de administración de dispositivos no Microsoft. Las directivas de protección de aplicaciones pueden incluir requisitos de dispositivo, como PIN basados en aplicaciones o cifrado de datos de la empresa, o configuraciones avanzadas para limitar la capacidad de los usuarios para realizar operaciones de cortar, copiar, pegar y guardar como entre aplicaciones administradas y no administradas. También podemos borrar datos corporativos de forma remota sin que los usuarios tengan que inscribir sus dispositivos.

**Para evitar accesos no autorizados,** podemos clasificar, etiquetar y proteger los documentos y mensajes de correo electrónico de Office 365 para que solo los usuarios autorizados tengan acceso a los datos. Esto se administra automáticamente una vez que se establecen las reglas y condiciones, y los administradores y usuarios pueden revocar el acceso a los datos compartidos sin la ayuda de otra autoridad. De esta manera, podemos controlar quién tiene acceso y quién puede actualizar los datos protegidos, incluso cuando los datos salen de la red de la compañía.
***

## Unidad 5
### Descripción del entorno de puntos de conexión
El texto describe los diferentes entornos de puntos de conexión que se pueden administrar con Microsoft Endpoint Manager. Los puntos de conexión incluyen dispositivos móviles, equipos de escritorio, máquinas virtuales, dispositivos insertados y servidores, así como las aplicaciones que se usan en la organización.

La administración de puntos de conexión se puede realizar en tres entornos diferentes: en la nube, local y conjuntamente. La administración en la nube se puede realizar utilizando un servicio de administración de dispositivos móviles (MDM) y de administración de aplicaciones móviles (MAM) basado en la nube, como Microsoft Intune. Intune se integra con otros servicios, como Microsoft 365 y Azure Active Directory, para controlar quién tiene acceso y a qué tienen acceso.

La administración local se puede realizar con una solución de administración de puntos de conexión local, como Configuration Manager. Esto permite administrar los dispositivos con Windows 10/11, así como sus aplicaciones y datos, y optimizar las descargas y el contenido. Al restringir el acceso y la ubicación, el entorno será más seguro.

La administración conjunta combina la inversión de Configuration Manager local existente con la nube mediante Intune y otros servicios en la nube de Microsoft 365. Se puede elegir si Configuration Manager o Intune es la entidad de administración. Mediante la administración conjunta, se pueden mantener algunas tareas locales, mientras se ejecutan otras tareas en la nube con Intune.

En resumen, Microsoft Endpoint Manager permite administrar los puntos de conexión de una organización en diferentes entornos, lo que permite un mayor control y seguridad sobre los dispositivos, aplicaciones y datos utilizados por la organización.
***

## Unidad 6
### Consideraciones sobre la plataforma
Microsoft Endpoint Manager es compatible con varias plataformas de dispositivos, incluyendo iOS/iPadOS, Windows, Android y macOS. Cada plataforma tiene diferentes métodos de inscripción, configuraciones de dispositivos, configuraciones de directivas de protección, configuraciones de directivas de configuración, configuraciones de directivas personalizadas y acciones remotas.

En cuanto a los sistemas operativos admitidos por Intune, se pueden administrar dispositivos que ejecutan Apple iOS 13.0 y versiones posteriores, Apple iPadOS 13.0 y versiones posteriores, macOS X 10.15 y versiones posteriores, Android 8.0 y versiones posteriores, Windows 11 y 10, Windows 10 IoT Enterprise, Windows Holographic for Business y más.

Por otro lado, Configuration Manager puede administrar decenas de versiones de sistemas operativos compatibles en clientes y dispositivos, incluyendo equipos Windows, Windows Server, equipos Mac y más.

Es importante decidir las plataformas que se deben admitir en un entorno de puntos de conexión y comprobar la compatibilidad de cada una de ellas con Intune o Configuration Manager antes de crear el diseño de la administración de puntos de conexión. Para obtener más información sobre los dispositivos, plataformas y sistemas operativos compatibles con Intune o Configuration Manager, se pueden consultar los enlaces proporcionados en el texto.
***


