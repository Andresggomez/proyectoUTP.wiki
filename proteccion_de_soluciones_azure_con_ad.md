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

## Unidad 4
### Investigación de roles en Azure AD

Puede designar administradores limitados que administren tareas de identidad en roles con menos privilegios. Los administradores se pueden asignar para realizar tareas como agregar usuarios o cambiarlos, asignar roles administrativos, restablecer contraseñas de usuario, administrar licencias de usuario y administrar nombres de dominio. 

Limitación del uso de administradores globales : 
Los usuarios que tienen asignado el rol Administrador global pueden leer y modificar cada configuración administrativa de la organización de Azure AD. De manera predeterminada, a la persona que se suscribe a Azure se le asigna el rol Administrador global para la organización de Azure AD. Solo los administradores globales y los que tengan un rol con privilegios pueden delegar roles de administrador. 

**Para reducir el riesgo para su negocio, le recomendamos asignar este rol a la menor cantidad posible de personas de su organización.**

### Tabla de roles Azure AD

Rol de Administración | Descripción
-- | --
Administrador de aplicaciones | Permite crear y administrar todos los aspectos de las aplicaciones empresariales, registros de aplicaciones y configuración del proxy de aplicación.
Desarrollador de aplicaciones | Permite crear registros de las aplicaciones independientes de la opción de configuración "Los usuarios pueden registrar aplicaciones".
Administrador de autenticación | Permite establecer o restablecer cualquier método de autenticación (incluidas las contraseñas) para los usuarios que no son administradores y algunos otros roles. También puede requerir que los usuarios vuelvan a registrarse con credenciales existentes y revocar la autenticación multifactor.
Administrador de Azure DevOps | Permite administrar la directiva de Azure DevOps para restringir la creación de nuevas organizaciones de Azure DevOps organización a un conjunto de usuarios o grupos configurables.
Administrador de Azure Information Protection | Tiene todos los permisos en el servicio Azure Information Protection.
Administrador de flujos de usuario de B2C | Permite crear y administrar flujos de usuario de B2C (también llamados directivas "integradas") en Azure Portal.
Administrador de atributos de flujos de usuario de B2C | Agrega o elimina atributos personalizados disponibles para todos los flujos de usuario del inquilino.
Administrador de conjuntos de claves IEF de B2C | Permite crear y administrar claves de directiva y secretos para el cifrado de tokens, las firmas de token y el cifrado y descifrado de notificaciones.
Administrador de directivas IEF de B2C | Permite crear, leer, actualizar y eliminar todas las directivas personalizadas de Azure AD B2C y tener control total sobre Identity Experience Framework en el inquilino de Azure AD B2C correspondiente.
Administrador de facturación | Realiza compras, administra suscripciones e incidencias de soporte técnico, y supervisa el estado del servicio.
Administrador de aplicaciones en la nube | Tiene los mismos permisos que el rol de administrador de la aplicación, excluida la capacidad de administrar el proxy de aplicación.
Administrador de dispositivos en la nube | Permite habilitar, deshabilitar y eliminar dispositivos en Azure AD y leer las claves de BitLocker de Windows 10 (si están presentes) en Azure Portal.
Administrador de cumplimiento | Tiene permisos para administrar características relacionadas con el cumplimiento en el centro de cumplimiento de Microsoft 365, el centro de administración de Microsoft 365 y el centro de seguridad y cumplimiento de Microsoft 365.
Administrador de datos de cumplimiento | Tiene permisos para realizar el seguimiento de los datos del centro de cumplimiento de Microsoft 365, el centro de administración de Microsoft 365 y Azure.
Administrador del acceso condicional | Permite administrar la configuración de acceso condicional de Azure Active Directory.
Administrador de Exchange | Tiene permisos globales en Microsoft Exchange Online, cuando el servicio está presente.
Lectores de directorios | Pueden leer información básica del directorio.
Administrador global/Administrador de empresa | Tiene acceso a todas las características administrativas de Azure Active Directory, así como a los servicios que usan identidades de Azure Active Directory como el centro de
***

La seguridad de los recursos empresariales depende de la integridad de las cuentas con privilegios que administran los sistemas de TI, y los ciberatacantes se centran en el acceso con privilegios para obtener información confidencial. Los enfoques tradicionales de seguridad son menos eficaces debido al aumento del uso de aplicaciones SaaS y dispositivos personales en Internet. Por lo tanto, los controles de autenticación y autorización en la capa de identidad de una organización son fundamentales para proteger el acceso con privilegios, y es esencial adoptar un enfoque global para proteger los sistemas de la organización de todo riesgo.

## Unidad 5
### Implementación de Azure AD Domain Services


