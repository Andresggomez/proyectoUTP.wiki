# Ejecución de perfiles de dispositivo

## Introducción

En este módulo se presenta la importancia de los perfiles de dispositivo Intune como componente esencial de la solución de administración de dispositivos de Microsoft. Se describen diferentes tipos de perfiles de dispositivo y se enseña a administrar scripts de PowerShell en Intune para dispositivos Windows. También se aborda la creación y administración de perfiles de dispositivo personalizados para Windows, Android e iOS. Este módulo proporciona una visión general de la gestión de perfiles de dispositivo en Intune.

### Objetivos: Al término de este módulo, sabrá hacer lo siguiente:

* Describir los distintos tipos de perfiles de dispositivo en Intune
* Explicar la diferencia entre los perfiles integrados y personalizados
* Crear y administrar perfiles
* Administrar scripts de PowerShell en Intune

## Unidad 2: Exploración de perfiles de dispositivo Intune

Los perfiles de configuración en Microsoft Intune permiten a los administradores de dispositivos habilitar o deshabilitar valores de configuración y características en distintos dispositivos de su organización. Se mencionan algunos ejemplos de perfiles, como los perfiles de Wi-Fi y VPN que proporcionan acceso a la red corporativa, y se indica que los tipos de perfiles disponibles dependen de la plataforma en la que se va a crear el perfil de configuración.

Tipo de perfil | Plataformas admitidas | Descripción
-- | -- | --
Plantillas administrativas | Windows, macOS, iOS, Android | Permite a los administradores de grupo administrar las directivas de grupo basadas en ADMX mediante la nube
Certificados | Windows, macOS, iOS, Android | Configura certificados de confianza, SCEP y PKCS que se pueden asignar a los dispositivos y que se usan para autenticar perfiles de Wi-Fi, VPN y correo electrónico
Características del dispositivo | iOS, macOS | Controla las características de dispositivos iOS y macOS, como configuraciones de AirPrint, notificaciones y dispositivos compartidos
Restricciones de dispositivos | Windows, macOS, iOS, Android | Controla la seguridad, el hardware, el uso compartido de datos y otras opciones de configuración de los dispositivos
Actualizaciones de edición y cambio de modo | Windows | Actualiza automáticamente dispositivos que ejecutan algunas versiones de Windows a una edición más reciente
Correo electrónico | Windows, macOS, iOS, Android | Crea, asigna y supervisa la configuración de correo electrónico de Exchange ActiveSync en los dispositivos
Endpoint protection | Windows | Configura los valores de BitLocker y Microsoft Defender para dispositivos Windows
Protección de identidad | Windows | Controla la experiencia de Windows Hello para empresas en dispositivos Windows 10 y Windows 10 Mobile
Quiosco | Windows, macOS, iOS, Android | Configura un dispositivo para ejecutar una o varias aplicaciones, y personaliza otras características en el quiosco, como un menú de inicio y un explorador web
VPN | Windows, macOS, iOS, Android | Asigna perfiles de VPN a los usuarios y dispositivos de la organización para que puedan conectarse a la red de forma fácil y segura
Wi-Fi | Windows, macOS, iOS, Android | Asigna valores de configuración de red inalámbrica a los usuarios y los dispositivos para que puedan obtener acceso a su red Wi-Fi corporativa sin tener que configurarla ellos mismos
Perfil personalizado | Windows, macOS, iOS, Android | Permite asignar valores de configuración del dispositivo que no están integrados en Intune

## Unidad 3: Creación de perfiles de dispositivo
Esta guía explica cómo crear perfiles de dispositivo en Microsoft Intune. Los perfiles de dispositivo son conjuntos de valores de configuración y características que se pueden habilitar o deshabilitar en diferentes dispositivos de la organización, y se administran mediante perfiles. Se describen los siguientes pasos para crear un perfil de dispositivo Windows:

* 1. En el centro de administración de Microsoft Intune, seleccionar Dispositivos, luego la plataforma Windows y, por último, Perfiles de configuración.
* 2. Seleccionar Crear perfil.
* 3. Especificar las siguientes propiedades: Plataforma y Tipo de perfil.
* 4. Seleccionar Crear.
* 5. Configurar la información del perfil en las pestañas de Conceptos básicos, Opciones de configuración, Asignaciones y Reglas de aplicabilidad.
* 6. Revisar y crear el perfil.

En la pestaña de Opciones de configuración se pueden configurar diferentes opciones según el tipo de perfil seleccionado, por ejemplo, opciones del panel de control disponibles, configuraciones de Microsoft Edge o restricciones de App Store para el perfil de Restricciones de dispositivos, o configuración SSID y EAP para el perfil de Wi-Fi.

En la pestaña de Asignaciones, se puede asignar el perfil a grupos seleccionados, todos los usuarios y dispositivos, todos los dispositivos o todos los usuarios. También se puede excluir grupos de una asignación de directiva, pero es importante tener en cuenta que la inclusión tiene prioridad sobre la exclusión.

Por último, en la pestaña de Reglas de aplicabilidad se pueden establecer reglas para restringir la asignación de perfiles o excluir versiones o ediciones específicas del sistema operativo. Una vez que se completa el proceso de configuración, se muestra un resumen de la configuración del perfil con la opción de crear el perfil.

## Unidad 4: Creación de un perfil de dispositivo personalizado

Esta guía explica cómo crear un perfil de dispositivo personalizado en Microsoft Intune. A veces, Intune no tiene la configuración integrada que se necesita o se quiere utilizar un valor disponible en otros perfiles de dispositivo. Para agregar estos valores, se debe crear un perfil de dispositivo y configurarlo con los valores personalizados del dispositivo.

Para crear un perfil personalizado de Microsoft Intune para Windows 10 y versiones posteriores, se debe usar el perfil personalizado de OMA-URI (identificador uniforme de recursos de Open Mobile Alliance). En el centro de administración de Microsoft Intune, se debe crear un perfil de dispositivo para Windows 10 y versiones posteriores como se describe en la unidad anterior y seleccionar Personalizado como tipo de perfil. Luego, en la pestaña Configuración, en Configuración OMA-URI personalizada, se debe seleccionar Agregar para crear una nueva configuración.

Para cada configuración de OMA-URI que se quiera agregar, se debe escribir un nombre único para el valor OMA-URI que le ayude a identificarlo en la lista de valores de configuración, una descripción, el OMA-URI para el que se quiere proporcionar un valor de configuración, y elegir el tipo de datos (String, Cadena (XML), Fecha y hora, Integer, Punto flotante, Boolean, cadena codificada en Base64) y escribir el valor o el archivo que se quiere asociar con la configuración OMA-URI especificada.

En el caso de dispositivos Android Enterprise, los pasos para crear un perfil personalizado son idénticos a la creación de un perfil personalizado en Windows, pero se debe crear en la plataforma Android. Intune admite un número limitado de perfiles personalizados de Android Enterprise. Además de la configuración personalizada, se puede usar OEMConfig para agregar, crear y personalizar la configuración específica de OEM para dispositivos Android Enterprise.

Finalmente, para asignar la configuración creada mediante la herramienta Apple Configurator en dispositivos Apple, se debe usar el perfil personalizado de iOS/iPadOS o macOS de Microsoft Intune.
