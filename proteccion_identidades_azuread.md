# Protección de identidades en Azure Active Directory

## Introducción
A medida que aumenta el número de conjuntos de credenciales que deben administrarse, la seguridad de las contraseñas se vuelve más débil. Es común que los usuarios usen contraseñas similares para sus cuentas personales y empresariales, lo que puede poner en peligro todas las identidades si se produce una infracción de seguridad en una cuenta. Por lo tanto, se recomienda utilizar métodos de autenticación adicionales y tecnologías de supervisión de identidades y comportamientos de cuentas para proteger contra ataques y mejorar la seguridad.

### Objetivos: Al finalizar este módulo, podrá hacer lo siguiente

* Descripción de Windows Hello para empresas
* Descripción de la implementación y administración de Windows Hello
* Describir Azure AD Identity Protection
* Descripción y administración del autoservicio del restablecimiento de contraseñas en Azure AD
* Describir y administrar la autenticación multifactor

## Unidad 2: Descripción de Windows Hello para empresas
En Windows 11 y versiones posteriores, Windows Hello para empresas reemplaza las contraseñas por autenticación segura en dos fases utilizando la autenticación biométrica o un PIN en dispositivos móviles y equipos. Este método de autenticación utiliza una nueva credencial de usuario vinculada al dispositivo. Windows Hello permite a los usuarios autenticarse en cuentas de Microsoft, Active Directory, Microsoft Azure Active Directory y servicios de proveedores de identidades que admitan la autenticación de Fast ID Online (FIDO) versión 2.0.

Durante la inscripción, Windows Hello se instala en el dispositivo del usuario y se le pide al usuario que establezca un gesto biométrico o un PIN para comprobar su identidad. Windows Hello ofrece una autenticación biométrica completamente integrada basada en el reconocimiento facial o la coincidencia de huella digital utilizando cámaras de infrarrojos y sensores capacitivos. Windows almacena los datos biométricos utilizados por Windows Hello de forma segura solo en el dispositivo local y nunca los envía a servidores o dispositivos externos. Como administrador, es posible crear directivas para administrar el uso de Windows Hello para empresas en dispositivos conectados a la organización.

## Unidad 3: Implementación de Windows Hello

El artículo habla sobre la implementación de Windows Hello para empresas, una característica exclusiva de Windows 10 y versiones posteriores. Se presentan tres modelos de implementación: solo en la nube, entorno local y híbrido. El modelo solo en la nube es para organizaciones que solo tienen identidades en la nube y usan exclusivamente recursos en la nube, mientras que el modelo local es para organizaciones que no tienen identidades en la nube. 

El modelo híbrido es para organizaciones que usan tanto AD DS local como Azure AD y otros recursos en la nube. Es importante realizar un planeamiento adecuado en varios equipos de una organización, ya que Windows Hello para empresas es un sistema distribuido. En el modelo solo en la nube, se debe configurar Windows Hello para empresas mediante Intune, mientras que en el modelo local, se debe usar directiva de grupo. En el modelo híbrido, se debe elegir qué mecanismos se van a usar y asegurarse de que no se superpone la configuración entre directiva de grupo e Intune. Además, al usar la administración de Intune de Windows Hello para empresas, los dispositivos deben estar inscritos con un cliente de Intune o conectados a Azure AD.


## Unidad 4: Administración de Windows Hello para empresas
Windows Hello para empresas es una solución de autenticación que ofrece un conjunto detallado de configuraciones de directivas para administrar dispositivos y usuarios en una organización. Puede administrar e implementar Windows Hello para empresas utilizando Microsoft Intune o una directiva de grupo.

En Microsoft Intune, puede habilitar o deshabilitar el uso de Windows Hello para empresas y configurar opciones como la longitud mínima y máxima del PIN, caracteres especiales en el PIN, autenticación biométrica, entre otros. También puede configurar Windows Hello para empresas en las directivas de inscripción de dispositivos.

Para administrar Windows Hello para empresas con una directiva de grupo, se necesita una estación de trabajo Windows 10 o posterior para ejecutar la Consola de administración de directivas de grupo. Se puede configurar la opción de directiva de grupo Habilitar Windows Hello para empresas para equipos o usuarios y se recomienda implementar esta directiva de grupo para un grupo de usuarios en implementaciones piloto.

Para habilitar Windows Hello para empresas mediante directiva de grupo, es necesario crear un nuevo objeto de directiva de grupo y seleccionar la opción Usar Windows Hello para empresas. También se puede configurar la opción de utilizar un certificado para la autenticación local.

En la configuración de Windows Hello para empresas, se inscribe el certificado de autenticación de Windows Hello para empresas, el cual tiene una fecha de expiración. El proceso de renovación de certificados se realiza automáticamente para evitar problemas de autenticación por certificados expirados.

## Unidad 5: Exploración de Azure AD Identity Protection
Azure AD Identity Protection es una tecnología de protección de identidades desarrollada por Microsoft para usuarios de Microsoft 365 y otros servicios en la nube de Microsoft. Es una característica de la licencia de Azure AD Premium P2 y ayuda a supervisar de manera proactiva el comportamiento del usuario durante la autenticación y a tomar medidas si se detecta algún riesgo o vulnerabilidad. Azure AD Identity Protection supervisa cada sesión de usuario que se autentica en cualquiera de los recursos en la nube y calcula el riesgo potencial. 

En función de un riesgo calculado, Azure AD Identity Protection puede notificar a los administradores, intentar corregirlo, aumentar los requisitos de seguridad de autenticación o realizar otra acción definida por la directiva de riesgo. Azure AD Identity Protection proporciona un panel donde se pueden supervisar en tiempo real qué usuarios están marcados como de riesgo, cuántos eventos de riesgo se han producido y las posibles vulnerabilidades de la organización.

## Unidad 6: Administración del autoservicio de restablecimiento de contraseña en Azure AD
En resumen, cuando se utiliza solo AD DS local, los usuarios no pueden restablecer sus contraseñas olvidadas por sí mismos, ya que no hay soporte nativo para el autoservicio de restablecimiento de contraseña. Sin embargo, si se utilizan licencias de Azure AD Premium P1 o P2, es posible ampliar esta funcionalidad a AD DS local, lo que permite a los usuarios cambiar sus contraseñas en un entorno local o en la nube. Para habilitar el autoservicio de restablecimiento de contraseña en Azure Portal, debe seleccionar el elemento "Restablecimiento de contraseña" en el panel de administración de inquilinos de directorio. 

También debe definir métodos alternativos de autenticación, como el teléfono del trabajo, el teléfono móvil, la dirección de correo electrónico alternativa, las preguntas de seguridad o la captura de pantalla. Es recomendable que los usuarios registren al menos cuatro preguntas de seguridad y que confirmen sus métodos de autenticación al menos dos veces al año. Si tiene implementada la sincronización de directorios, es importante habilitar la funcionalidad de escritura diferida de contraseñas para asegurarse de que las contraseñas que los usuarios restablezcan en Azure se vuelvan a sincronizar con AD DS. Los usuarios pueden registrarse en la funcionalidad de autoservicio de restablecimiento de contraseña mediante el portal de aplicaciones de Azure AD y también pueden usar este portal para cambiar su contraseña y configurar métodos alternativos de comprobación de identidad. 

Si los usuarios olvidan su contraseña al acceder a un recurso basado en la nube, deben seleccionar el vínculo "¿No puede acceder a su cuenta?" para empezar a usar un método alternativo para restablecer su contraseña.

## Unidad 7: Implementar la autenticación multifactor
La autenticación multifactor (MFA) es un proceso de autenticación que requiere más de un método para validar la identidad del usuario. Puede implementarse de varias maneras, como a través de una aplicación móvil, una llamada telefónica, mensajes de texto o tokens de OAuth. Azure Active Directory ofrece una solución de autenticación multifactor que proporciona seguridad adicional mientras mantiene la simplicidad para los usuarios.

Existen varias opciones de implementación, incluidas las licencias de Azure AD Premium y Enterprise Mobility + Security, y el Servicio Multi-Factor Authentication de Azure Active Directory en la nube. Cuando se configura la autenticación multifactor, es importante tener en cuenta algunas sugerencias, como no crear un proveedor de MFA por autenticación y notificar a los usuarios después de habilitarlos.