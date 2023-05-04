# Descripción de Azure Active Directory

## Introducción
Bienvenido al módulo de aprendizaje de Azure Active Directory. Azure Active Directory (Azure AD) es un servicio de administración de acceso e identidades basado en la nube proporcionado por Microsoft. Azure Active Directory es una solución completa para administrar identidades, aplicar directivas de acceso y proteger las aplicaciones y los datos en la nube y en el entorno local.

###  Objetivos:
* Describa Azure AD.
* Comparar Azure AD con Active Directory Domain Services (AD DS).
* Describir cómo se usa Azure AD como directorio para aplicaciones en la nube.
* Describir Azure AD Premium P1 y P2.
* Describir Azure AD Domain Services.

## Unidad 2: Examen de Azure Active Directory

Azure Active Directory (Azure AD) es un servicio de directorio administrado por Microsoft en la nube que forma parte de la oferta de plataforma como servicio (PaaS). A diferencia de Active Directory Domain Services (AD DS), que se ejecuta como un servicio en Windows Server denominado controlador de dominio, Azure AD se ejecuta en la nube y proporciona un conjunto de características adicionales, como la compatibilidad con la autenticación multifactor, la protección de identidades y el autoservicio de restablecimiento de contraseña.

Azure AD se utiliza para proporcionar acceso más seguro a los recursos basados en la nube para organizaciones y usuarios a través de la configuración del acceso a las aplicaciones, el inicio de sesión único (SSO), la administración de usuarios y grupos, el aprovisionamiento de usuarios, la habilitación de la federación entre organizaciones, la identificación de la actividad de inicio de sesión irregular, la configuración de la autenticación multifactor, la ampliación de las implementaciones locales de Active Directory existentes a Azure AD, la configuración de Application Proxy para aplicaciones locales y en la nube y la configuración del acceso condicional para usuarios y dispositivos.

Azure AD es un servicio independiente que no forma parte de la infraestructura básica que los clientes poseen y administran, lo que significa que no es necesario dedicar recursos a su implementación o mantenimiento. Azure AD es multiinquilino por diseño y se implementa de forma específica para garantizar el aislamiento entre sus instancias de directorio individuales. Es el directorio multiinquilino más grande del mundo y cada inquilino de Azure AD se le asigna un nombre de dominio DNS predeterminado que se deriva del nombre de la organización. La implementación de Azure AD no es lo mismo que la implementación de máquinas virtuales en Azure y AD DS, ya que Azure AD se centra más en proporcionar servicios de administración de identidades a aplicaciones basadas en la web.

## Unidad 3 : Comparación entre Azure AD y Active Directory Domain Services
La principal diferencia entre Azure AD y Active Directory Domain Services (AD DS) es que Azure AD es un servicio de directorio en la nube, mientras que AD DS es una implementación tradicional de Active Directory basada en Windows Server en un servidor físico o virtual. AD DS es un verdadero servicio de directorio jerárquico que utiliza DNS para buscar recursos, mientras que Azure AD es principalmente una solución de identidad para aplicaciones basadas en Internet que utiliza la API REST sobre HTTP y HTTPS en lugar de LDAP. 

Además, AD DS utiliza principalmente el protocolo Kerberos para la autenticación, mientras que Azure AD utiliza SAML, WS-Federation, OpenID Connect y OAuth. En resumen, aunque Azure AD y AD DS comparten algunas características comunes, también hay varias diferencias significativas entre estos servicios.

## Unidad 4 : Examen de Azure AD como servicio de directorio para aplicaciones en la nube

En resumen, al utilizar servicios en la nube como Microsoft 365 o Intune, es importante tener servicios de directorio en la nube para proporcionar autenticación y autorización. Azure AD es un servicio de identidad que proporciona autenticación y autorización centralizadas para las aplicaciones de Azure mediante otros proveedores de identidades o AD DS local. Es posible habilitar la autenticación de Azure AD para la característica de Web Apps de Azure App Service directamente desde la hoja Autenticación o autorización del Azure Portal. 

Al designar el inquilino de Azure AD, solo los usuarios con cuentas de ese directorio pueden acceder al sitio web y se pueden aplicar diferentes configuraciones de autenticación a ranuras de implementación individuales. El proceso de implementación de la compatibilidad de Azure AD con aplicaciones personalizadas es complejo, pero el Azure Portal y Microsoft Visual Studio 2013 y versiones posteriores hacen que el proceso de configuración sea más sencillo.

## Unidad 5: Comparación entre los planes Azure AD Premium P1 y P2
En resumen, Azure AD Premium P1 y P2 son licencias adicionales que ofrecen funcionalidades avanzadas para la administración de grupos, informes y alertas de seguridad, autenticación multifactor, licencias de Microsoft Identity Manager, Cloud App Discovery, acceso condicional y Azure AD Connect Health. 

Además, la licencia P2 incluye Azure AD Identity Protection y Azure AD Privileged Identity Management para una mayor supervisión y protección de las cuentas de usuario y niveles de seguridad adicionales para usuarios con privilegios. Ambas licencias conllevan un costo adicional por aprovisionamiento de usuarios y pueden adquirirse individualmente o como parte de Microsoft Enterprise Mobility + Security. Microsoft ofrece un período de evaluación gratuito para Azure AD Premium P2.

## Unidad 6: Examen de Azure AD Domain Services
Azure AD Domain Services es un servicio que proporciona servicios de dominio, como la administración de la directiva de grupo y la autenticación Kerberos al inquilino de Azure AD. Es compatible con instancias de AD DS implementadas localmente, lo que significa que se pueden usar sin necesidad de implementar controladores de dominio adicionales en la nube. 

Azure AD Domain Services se integra con la instancia local de AD DS, lo que permite que los usuarios empleen credenciales de la organización tanto en instancias locales de AD DS como en Azure AD Domain Services. También se pueden migrar aplicaciones que usan LDAP, NTLM o los protocolos de Kerberos desde la infraestructura local a la nube de forma gratuita mediante el uso de Azure AD Domain Services. Sin embargo, hay algunas limitaciones actuales en el servicio, como la falta de soporte para la estructura de la unidad organizativa anidada. El servicio se cobra por hora en función del tamaño del directorio y se puede habilitar mediante Azure Portal.