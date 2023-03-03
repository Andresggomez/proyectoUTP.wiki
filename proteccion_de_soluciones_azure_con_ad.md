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

Azure Active Directory Domain Services (Azure AD DS) es un servicio de dominio administrado que ofrece características como unión a un dominio, directiva de grupo, LDAP y autenticación Kerberos/NTLM. Es compatible con Windows Server Active Directory y se integra con el inquilino de Azure AD existente. También puede usar los grupos y las cuentas de usuario existentes para proteger el acceso a los recursos, lo que ofrece una mejor migración mediante lift-and-shift de los recursos en el entorno local a Azure.

Azure AD DS replica la información de identidad desde Azure AD, por lo que funciona con los inquilinos de Azure AD que solo están en la nube o se sincronizan con un entorno de Active Directory Domain Services (AD DS) local. Si tiene un entorno de AD DS local, puede sincronizar la información de las cuentas de usuario para proporcionar una identidad coherente para los usuarios.

Las características de Azure AD DS incluyen una experiencia de implementación simplificada, integración con Azure AD, uso de credenciales corporativas, alta disponibilidad y compatibilidad con la autenticación NTLM y Kerberos. También ofrece compatibilidad con un entorno de AD DS tradicional para las operaciones como la unión a un dominio, LDAP seguro (LDAPS), la administración de DNS y directiva de grupo, y el enlace LDAP y la compatibilidad con la lectura.

En resumen, Azure AD DS es una solución útil para proporcionar servicios de identidad a aplicaciones y máquinas virtuales en la nube, ya sea que tenga un entorno de AD DS local o no. Proporciona una experiencia de implementación simplificada y se integra con Azure AD, lo que permite a los usuarios utilizar sus credenciales corporativas para las máquinas de unión al dominio y autenticarse en el dominio administrado de Azure AD DS. Además, ofrece alta disponibilidad y compatibilidad con la autenticación NTLM y Kerberos.

## Unidad 6
### Creación y administración de usuarios de Azure AD

Este artículo describe cómo crear y administrar usuarios en Azure Active Directory (Azure AD). Los usuarios pueden ser creados o eliminados por un administrador de usuarios o global. 

Para agregar un nuevo usuario, inicie sesión en el portal de Azure como administrador de usuarios y vaya a Azure Active Directory>Usuarios. Luego, seleccione Crear nuevo usuario o Invitar a un usuario externo en el menú, proporcione la información del nuevo usuario y seleccione Crear. También puede invitar a un usuario externo a colaborar con su organización si selecciona Invitar usuario en la página Nuevo usuario. 

Si desea agregar otros usuarios, puede crear manualmente cuentas de consumidor en el directorio de Azure Active Directory B2C o sincronizar los datos de la cuenta de usuario existentes desde Windows Server Active Directory. Para eliminar un usuario, inicie sesión en Azure Portal como administrador de usuarios, vaya a Azure Active Directory>Usuarios, busque y seleccione el usuario que desea eliminar y seleccione Eliminar usuario. 

Tenga en cuenta que cuando se elimina un usuario, las licencias consumidas por el usuario se ponen a disposición de otros usuarios y el usuario eliminado puede ser restaurado durante los próximos 30 días.
***

## Unidad 7
### Administración de usuarios con grupos de Azure AD

En resumen, Azure Active Directory (Azure AD) permite administrar el acceso a recursos, aplicaciones y tareas mediante grupos, lo que ayuda a implementar el principio de seguridad de Confianza cero al limitar el acceso solo a los usuarios que necesitan dicho acceso. Los grupos de Azure AD pueden usarse para administrar el acceso a recursos internos y externos, y existen dos tipos de grupos: Seguridad y Microsoft 365. Además, hay tres tipos de pertenencia a grupos: asignado, usuario dinámico y dispositivo dinámico. 

Los grupos de seguridad se usan para administrar el acceso de usuarios y equipos a los recursos compartidos, mientras que los grupos de Microsoft 365 se usan para conceder acceso a un buzón compartido, calendarios, archivos, sitios de SharePoint y más. Los grupos dinámicos permiten agregar y quitar automáticamente miembros del grupo según las reglas de pertenencia establecidas, y es importante tener en cuenta que no se puede crear un grupo de dispositivos basado en los atributos de los propietarios de los dispositivos.

***
## Unidad 8
### Configuración de unidades administrativas de Azure AD

Azure AD permite crear unidades administrativas que pueden contener usuarios y grupos, y restringir los permisos de los roles a cualquier parte de la organización que se defina. Las unidades administrativas se utilizan para delegar roles específicos a los especialistas regionales, para que solo puedan administrar los usuarios de su región. 

Para utilizar unidades administrativas, se necesita una licencia de Azure Active Directory Premium para cada administrador de unidad administrativa y licencias gratuitas para los miembros de las unidades administrativas. Los roles disponibles para las unidades administrativas son: Administrador de autenticación, Administrador de grupos, Administrador del departamento de soporte técnico, Administrador de licencias, Administrador de contraseñas y Administrador de usuarios. Cada rol tiene una descripción específica y un conjunto de permisos asignados a la unidad administrativa correspondiente.

## Unidad 9 
### Implementación de la autenticación sin contraseña

La autenticación sin contraseña es un método de autenticación que sustituye la contraseña por algo que tiene más que ver con la identidad del usuario, como un gesto biométrico o una identificación personal (PIN) específica del dispositivo.

Los métodos de autenticación sin contraseña incluyen Windows Hello para empresas, claves de seguridad FIDO2, la aplicación Microsoft Authenticator, tarjetas inteligentes FIDO2 (versión preliminar) y el pase de acceso temporal (versión preliminar).

Las ventajas de la autenticación sin contraseña incluyen una mayor seguridad al reducir el riesgo de ataques de suplantación de identidad, una mejor experiencia del usuario al proporcionar un acceso cómodo desde cualquier lugar y una sólida información de registro y auditoría de la actividad sin contraseña de los usuarios.
***