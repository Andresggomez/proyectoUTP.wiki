# Protección de soluciones de Azure con Azure Active Directory


## Introducción

Azure Active Directory (Azure AD) es un servicio de administración de identidades y acceso basado en la nube de Microsoft que ayuda a los empleados a iniciar sesión y acceder a recursos en:

- Recursos externos, como Microsoft 365, Azure Portal y miles de otras aplicaciones SaaS.
- Recursos internos, como las aplicaciones de la red corporativa y la intranet, junto con todas las aplicaciones en la nube desarrolladas por su propia organización.

## Escenario
Como ingeniero de seguridad, usa Azure Active Directory para administrar identidades, y trabaja en tareas como las siguientes:

1. Crear usuarios, grupos y unidades administrativas para acceder de forma segura a los recursos y servicios.
3. Configurar el acceso a los sistemas para que no tengan contraseña.
3. Definir una estrategia para usar Azure AD y Azure AD Domain Services para bloquear el acceso a las soluciones.

### Objetivos de aprendizaje

- Comparación y contraste de Azure AD frente a los servicios de directorio locales con Azure AD Domain Services.
- Configure e implemente usuarios, grupos y unidades administrativas para acceder de forma segura a los recursos del inquilino.
- Implemente una solución de inicio de sesión sin contraseña para los usuarios y recursos de Azure.
***

## Unidad 2
### Exploración de las características de Azure Active Directory

Azure Active Directory (Azure AD) es un servicio de administración de identidades y directorios basado en la nube multiinquilino de Microsoft que permite a los empleados y asociados empresariales acceder a miles de aplicaciones SaaS en la nube mediante una solución de inicio de sesión único (SSO). Azure AD también permite a los desarrolladores de aplicaciones integrarse con una solución de administración de identidades de clase mundial, y a los administradores de TI proporcionar una solución asequible y fácil de usar para la administración de identidades.

Azure AD incluye un conjunto completo de funcionalidades de administración de identidades, como la autenticación multifactor, el registro de dispositivos, la administración de contraseñas de autoservicio, la administración de grupos de autoservicio, la administración de cuentas con privilegios, el control de acceso basado en roles, la supervisión del uso de aplicaciones, la auditoría y la supervisión de seguridad enriquecidas, y las alertas. Además, Azure AD se puede integrar con un directorio de Windows Server Active Directory existente.

Azure Active Directory se presenta en cuatro ediciones: Free, Aplicaciones de Microsoft 365, Premium P1 y Premium P2. La edición Free se incluye con una suscripción de Azure, mientras que las ediciones Premium están disponibles mediante un Contrato Enterprise de Microsoft, el programa Licencia por volumen abierto y el programa Proveedores de soluciones en la nube. La edición Premium P1 permite a los usuarios híbridos acceder a recursos locales y en la nube, mientras que la edición Premium P2 ofrece Azure Active Directory Identity Protection y Privileged Identity Management, además de las características de las licencias Gratis y P1. La página de precios de Azure Active Directory contiene información detallada sobre lo que se incluye en cada una de las ediciones.
***

## Unidad 3
### Comparación de Azure AD y Active Directory Domain Services

Azure AD es diferente de AD DS: aunque Azure AD tiene muchas semejanzas con AD DS, también hay muchas diferencias. Es importante tener en cuenta que el uso de Azure AD es distinto de implementar un controlador de dominio de Active Directory en una máquina virtual de Azure y agregarlo a su dominio local. Estas son algunas de las características de Azure AD que lo hacen diferente.

1. Solución de identidad. Azure AD es principalmente una solución de identidad y está diseñado para aplicaciones basadas en Internet al usar las comunicaciones HTTP y HTTPS.
2. Consulta de API REST. Dado que Azure AD está basado en HTTP o HTTPS, no se puede consultar mediante LDAP. En su lugar, Azure AD usa la API REST sobre HTTP y HTTPS.
3. Protocolos de comunicación. Debido a que Azure AD está basado en HTTP o HTTPS, no usa la autenticación Kerberos. En su lugar, usa los protocolos HTTP y HTTPS, como SAML, WS-Federation y OpenID Connect para la autenticación, así como OAuth para la autorización.
4. Servicios de autenticación. Incluya SAML, WS-Federation o bien OpenID.
5. Servicio de autorización. Usa OAuth.
6. Servicios de federación. Azure AD incluye servicios de federación y muchos servicios de terceros (como Facebook).
7. Estructura plana. Los usuarios y grupos de Azure AD se crean en una estructura plana y no hay unidades organizativas (UO) ni objetos de directiva de grupo (GPO).

Característica | Azure Active Directory | Active Directory Domain Services
-- | -- | --
Tipo de implementación | Nube | Local
Protocolos de consulta | API REST | LDAP
Diseñado para | Autenticación y autorización en la nube | Autenticación y autorización en entornos locales
Métodos de autenticación | SAML, WS-Federation o bien OpenID | Kerberos
Servicios federados | Incluye servicios de federación | Sin servicios federados
Método de autorización | OAuth | No especificado
Unidades organizativas (UO) | No tiene UO, utiliza grupos y roles | Sí, incluye UO
Directiva de grupo (GPO) | No tiene GPO, utiliza políticas de acceso y permisos | Sí, incluye GPO
Estructura | Plana  | 

***

