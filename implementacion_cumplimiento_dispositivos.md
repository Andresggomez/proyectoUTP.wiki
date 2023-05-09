# Implementación del cumplimiento de los dispositivos

## Introducción
Si Intune administra los dispositivos, puede definir cómo se deben configurar mediante directivas de cumplimiento de dispositivos. Las directivas de cumplimiento definen las condiciones que el dispositivo debe cumplir para que sea compatible y pueda acceder a los recursos de la empresa.

### Objetivos: Al finalizar este módulo, podrá hacer lo siguiente

* Descripción de una directiva de cumplimiento de los dispositivos
* Implementar una directiva de cumplimiento de dispositivos
* Descripción del acceso condicional
* Creación de directivas de acceso condicional

## Unidad 2: Protección del acceso a los recursos mediante Intune

El uso de tecnología de administración de dispositivos móviles (MDM) como Intune permite la administración de dispositivos y puede permitir el acceso al correo electrónico y documentos sólo desde dispositivos que cumplan con las directivas de la empresa, como tener contraseñas complejas, cifrado de datos locales, autenticación multifactor (MFA) y actualizaciones recientes. 

Se pueden definir directivas de empresa mediante la directiva de seguridad de dispositivos de Microsoft 365 o cumplimiento de dispositivos en Intune y controlar el acceso a través de directivas de acceso condicional que evalúan el cumplimiento de directivas de empresa, el riesgo de inicio de sesión, el tipo de dispositivo, la ubicación y las aplicaciones cliente. Si un dispositivo no está inscrito en Intune, no se puede evaluar su cumplimiento, pero puede impedir el acceso a recursos de Microsoft 365. Los usuarios pueden ser redirigidos para inscribir el dispositivo en MDM o se les podría conceder acceso, pero Microsoft 365 notificaría una infracción de directiva.


## Unidad 3: Exploración de las directiva de cumplimiento del dispositivo
¿Qué son las directivas de cumplimiento de dispositivos y cómo se aplican en Intune?

Las directivas de cumplimiento de dispositivos son un conjunto de reglas y opciones que se deben configurar en un dispositivo para que se considere compatible y se ajuste a los requisitos de seguridad de la organización. En Intune, estas directivas se pueden aplicar a los dispositivos inscritos para supervisar el estado de cumplimiento de cada uno de ellos y notificar de inmediato cualquier incumplimiento. Algunos de los aspectos que se incluyen en las directivas de cumplimiento de dispositivos son contraseñas, cifrado, versión del sistema operativo, amenazas móviles, entre otros.

Para implementar una directiva de cumplimiento en un dispositivo en Intune, este primero debe estar inscrito en el sistema y añadido a un grupo de dispositivos. Si la directiva de cumplimiento se ha asignado a ese grupo, se evaluará en el dispositivo y su estado de cumplimiento se notificará automáticamente en el portal. La implementación de estas directivas se basa en el usuario, no en el dispositivo, y se pueden usar con acceso condicional para bloquear o permitir el acceso a datos de la organización.

Existen dos tipos de acciones que se pueden configurar para dispositivos que no cumplan las directivas de cumplimiento: notificar al usuario por correo electrónico o marcar el dispositivo como no compatible. También se pueden configurar períodos de gracia para permitir que los dispositivos no compatibles accedan a los recursos de la empresa por un tiempo limitado.

Se recomienda el uso de grupos de Azure AD para aplicar cualquier tipo de directiva implementada con Intune, ya que permite la pertenencia dinámica en función de las propiedades del usuario o dispositivo. Las reglas de pertenencia a grupos se usan para llenar automáticamente un grupo con usuarios o dispositivos y se basan en una expresión binaria con una propiedad y un operador.

## Unidad 4: Implementar una directiva de cumplimiento de dispositivos
Este artículo explica cómo implementar una directiva de cumplimiento de dispositivos en una organización. Para ello, se deben cumplir ciertos requisitos previos, como tener licencias de Azure AD Premium P1 o P2 e Intune, y tener dispositivos compatibles inscritos en Intune. Luego, se pueden implementar directivas de cumplimiento en grupos de usuarios o dispositivos en el centro de administración de Endpoint Manager. 

Hay varias opciones de cumplimiento generales que se deben configurar, como marcar los dispositivos que no tienen asignada una directiva de cumplimiento como "No compatible", mejorar la detección de jailbreak y especificar un período de validez del estado de cumplimiento. 

Las directivas de cumplimiento se configuran de forma similar a otras directivas de configuración de Intune, como establecer una versión mínima o máxima del sistema operativo, requerir una contraseña para desbloquear el dispositivo, establecer requisitos de complejidad de contraseña, cifrar datos, requerir antivirus, etc. También se deben establecer acciones en caso de incumplimiento, como enviar un mensaje de correo electrónico al usuario, bloquear el dispositivo o retirarlo.

## Unidad 5: Exploración del acceso condicional
El acceso condicional es una función de Enterprise Mobility + Security (EMS) que proporciona un control detallado de acceso a los datos de una organización, mientras permite que los usuarios trabajen desde casi cualquier dispositivo y ubicación. Se utiliza Intune y Azure AD para habilitar el acceso condicional para dispositivos móviles y se basa en directivas que definen un escenario de acceso y una respuesta a ese acceso. 

Las directivas de acceso condicional pueden incluir condiciones obligatorias, como los usuarios que realizan el intento de acceso y las aplicaciones a las que intentan acceder, así como otras condiciones que describen cómo se realiza el intento de acceso. La respuesta de la directiva puede incluir requisitos adicionales, como la autenticación multifactor o la gestión de dispositivos, y en su forma más restrictiva, puede bloquear el acceso. 

El acceso condicional es especialmente útil en escenarios en los que se requiere mayor protección, como aplicaciones que requieren autenticación multifactor, redes que no son de confianza y el acceso solo a dispositivos de confianza para servicios como Microsoft 365.

## Unidad 6: Creación de directivas de acceso condicional
En resumen, el acceso condicional es una característica de Intune que utiliza condiciones y controles para permitir o bloquear el acceso a servicios en la nube, como Exchange Online, basado en el cumplimiento de las políticas de seguridad establecidas para los dispositivos que intentan acceder. Las condiciones se pueden basar en la plataforma del dispositivo, la ubicación y las aplicaciones utilizadas, mientras que los controles permiten o bloquean el acceso. La configuración del acceso condicional se realiza desde la consola de Intune en el centro de administración de Endpoint Manager y se puede aplicar a usuarios o grupos específicos. 

También se puede configurar el acceso condicional para Exchange ActiveSync para controlar el acceso a los buzones de correo electrónico. El acceso condicional se puede usar en combinación con una directiva de cumplimiento de dispositivo para garantizar que solo los dispositivos compatibles puedan acceder a los servicios en la nube.


