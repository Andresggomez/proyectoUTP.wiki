# Configurar Azure Active Directory


## Introducción

La implementación de **Azure Active Directory (Azure AD)** protege los recursos e identifica los usuarios autorizados en la transición de las cargas de trabajo en la nube. La implementación incluye la elección de la edición de **Azure AD** adecuada y la implementación de características como la unión a Azure AD y el autoservicio de restablecimiento de contraseña. Es importante para las empresas pensar en la protección de sus recursos al mover servidores, sitios web y datos a la nube.

### Objetivos de aprendizaje. En este módulo aprenderá a:

- Defina los conceptos de Azure AD, incluidas las identidades, las cuentas y los inquilinos.
- Describa las características de Azure AD para admitir diferentes configuraciones.
- Comprenda las diferencias entre Azure AD y Active Directory Domain Services (AD DS).
- Elija entre las ediciones admitidas de Azure AD.
- Implemente la característica de unión a Azure AD.
- Use la característica de autoservicio de restablecimiento de contraseña de Azure AD
***

## Unidad 2
### Descripción de las ventajas y características de Azure Active Directory

[Azure Active Directory (Azure AD)](https://learn.microsoft.com/es-es/azure/active-directory/) es el servicio de administración de identidades y directorios basado en la nube multiinquilino de Microsoft, ademas Azure AD ayuda a admitir el acceso de los usuarios a recursos y aplicaciones, como:

- Recursos y aplicaciones internos ubicados en la red corporativa.
- Recursos externos como Microsoft 365, Azure Portal y aplicaciones SaaS.
- Aplicaciones en la nube desarrolladas para la organización.

### Características destacadas de Azure AD.
- **Azure AD** ofrece acceso mediante inicio de sesión único (SSO) seguro a las aplicaciones web en la nube y en las aplicaciones locales.
- **Compatibilidad con dispositivos omnipresente** para una experiencia común en todos los dispositivos. 
- **Acceso remoto seguro** para aplicaciones web locales.
- **Extensibilidad a la nube** para administrar un conjunto coherente de usuarios, grupos, contraseñas y dispositivos en todos los entornos.
- **Protección de datos confidenciales** para supervisar la actividad de inicio de sesión sospechosa y posibles vulnerabilidades.
- **Soporte mediante autoservicio** para delegar tareas a los empleados y mejorar la seguridad.

El uso de las características de Azure AD requiere considerar ciertos aspectos para aprovechar al máximo sus ventajas en los escenarios corporativos. Es importante habilitar el inicio de sesión único (SSO) para que los usuarios puedan conectarse a la nube y a las aplicaciones locales con el mismo conjunto de credenciales. Además, es recomendable diseñar una experiencia de usuario coherente y compatible con todos los dispositivos y puntos de acceso de directorio.

El acceso remoto seguro con MFA y directivas de acceso es una ventaja importante para proteger las aplicaciones web locales. La extensibilidad a la nube permite conectar los directorios locales a Azure AD en pocos pasos, facilitando la administración de los mismos usuarios, grupos, contraseñas y dispositivos en todos los entornos admitidos.

La protección avanzada para los datos confidenciales es una característica de Azure AD que ofrece informes de seguridad avanzados, notificaciones, recomendaciones de corrección y directivas basadas en riesgos para mejorar la seguridad de los datos y las aplicaciones. 

Por último, las opciones de autoservicio de Azure AD pueden reducir los costos de la organización al delegar determinadas tareas, como el restablecimiento de contraseñas y la creación y administración de grupos, a los usuarios que no son administradores.
***

## Unidad 3
### Descripción de los conceptos de Azure Active Directory

El resumen de los conceptos de Azure Active Directory incluye los siguientes componentes clave: identidad, cuenta, cuenta de Azure AD, inquilino (directorio) de Azure y suscripción de Azure. 

- Una identidad es un objeto que se puede autenticar, como un usuario con nombre de usuario y contraseña, una aplicación o un servidor. 
- Una cuenta es una identidad con datos asociados.
- Una cuenta de Azure AD es una identidad creada en Azure AD o en otro servicio de Microsoft. 
- Un inquilino de Azure es una instancia única, dedicada y de confianza de Azure AD que representa una sola organización.
- Una suscripción de Azure se utiliza para pagar los servicios en la nube de Azure y está vinculada a un único inquilino.
***

## Unidad 4
### Comparación de Azure Directory Domain Services con Azure Active Directory

Azure Active Directory (Azure AD) es una solución de identidad basada en la nube que se enfoca en la autenticación y autorización de usuarios y aplicaciones en entornos basados en la nube. A diferencia de Active Directory Domain Services (AD DS), que es una solución de directorio en la nube, Azure AD es una solución completa de identidad basada en la nube que se integra con aplicaciones SaaS y aplicaciones personalizadas.

### A continuación se presentan algunas de las principales diferencias entre Azure AD y AD DS:

Solución de identidad: Azure AD es una solución de identidad completa, mientras que AD DS es principalmente un servicio de directorio. Azure AD está diseñado para aplicaciones basadas en Internet que utilizan comunicaciones HTTP y HTTPS. Las características y capacidades de Azure AD admiten la administración segura de identidades en la nube.

Protocolos de comunicación: Azure AD se basa en HTTP y HTTPS y no usa la autenticación Kerberos. Azure AD implementa los protocolos HTTP y HTTPS, como SAML, WS-Federation y OpenID Connect para la autenticación, así como OAuth para la autorización.

Servicios de federación: Azure AD incluye servicios de federación y muchos servicios de terceros, como Facebook.

Estructura plana: los usuarios y grupos de Azure AD se crean en una estructura plana, mientras que en AD DS se utilizan unidades organizativas (OU) para la organización de los objetos.

Servicio administrado: Azure AD es un servicio administrado, lo que significa que Microsoft administra muchas de las tareas de back-end, como la implementación, la configuración y la aplicación de revisiones.

En general, Azure AD es la solución recomendada para las necesidades de identidad en la nube, mientras que AD DS es una solución adecuada para la administración de identidades en entornos locales o en infraestructuras de IaaS.
***

## Unidad 5
### Selección de ediciones de Azure Active Directory

Azure Active Directory se presenta en cuatro ediciones: Free, Aplicaciones de Microsoft 365, Premium P1 y Premium P2. 

- La edición Free proporciona administración de usuarios y grupos, sincronización de directorios locales e inicio de sesión único en Azure, Microsoft 365 y muchas aplicaciones SaaS populares. 
- La edición de Aplicaciones de Microsoft 365 se incluye con Microsoft 365 y ofrece características adicionales como la administración de identidades y acceso para aplicaciones de Microsoft 365, personalización de marca y autenticación multifactor (MFA). 
- La edición Premium P1 incluye todas las características de la edición Free y permite a los usuarios de entornos híbridos acceder a recursos locales y en la nube, además de capacidades avanzadas de administración. 
- La edición Premium P2 ofrece todas las características de las ediciones anteriores y agrega características adicionales como Azure AD Identity Protection y Privileged Identity Management para acceso condicional basado en riesgos y administración de acceso privilegiado, respectivamente.
***

## Unidad 6
### Implementación de la unión a Azure Active Directory

Azure Active Directory habilita el inicio de sesión único (SSO) en dispositivos, aplicaciones y servicios desde cualquier ubicación. Para admitir el SSO, los administradores de TI deben asegurarse de que los recursos corporativos están protegidos y de que los dispositivos cumplen los estándares de seguridad y cumplimiento.
La característica de unión a Azure AD funciona con SSO para proporcionar acceso a aplicaciones y recursos de la organización, así como simplificar las implementaciones de dispositivos de trabajo Windows.

La característica de unión a Azure AD ofrece varias ventajas, como inicio de sesión único, Enterprise State Roaming, acceso a Microsoft Store para Empresas, Windows Hello, restricción de acceso y acceso sin problemas a los recursos locales. Sin embargo, hay algunas consideraciones importantes que se deben tener en cuenta al usar dispositivos unidos, como las opciones de conexión, la posibilidad de combinar el registro con otras soluciones, y los otros escenarios de implementación posibles. La unión a AD está diseñada para organizaciones que no tienen una infraestructura de Windows Server Active Directory local, pero también se puede usar en otros escenarios, como sucursales.
***

## Unidad 7
### Implementación del autoservicio de restablecimiento de contraseña de Azure Active Directory

La característica de Autoservicio de Restablecimiento de Contraseña (SSPR) de Azure Active Directory permite a los usuarios restablecer sus propias contraseñas sin tener que llamar al departamento de soporte técnico. Sin embargo, hay ciertos aspectos que deben considerarse al usar SSPR. 

La cuenta de Azure AD con privilegios de administrador global es necesaria para administrar las opciones de SSPR, y se utiliza un grupo de seguridad para limitar los usuarios que tienen privilegios de SSPR. Además, todas las cuentas de usuario de la organización deben tener una licencia válida para usar SSPR. 

Al implementar SSPR, es importante decidir quiénes pueden restablecer sus contraseñas, cuántos métodos de autenticación se requieren para restablecer una contraseña y seleccionar las opciones de autenticación para los usuarios. SSPR también ofrece opciones para preguntas de seguridad que se deben configurar correctamente y combinar con otros métodos de autenticación para mejorar la seguridad.
***





