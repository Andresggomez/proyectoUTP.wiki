# Implementación de la nube híbrida con Windows Server

## Introducción

En este módulo, obtendrá información sobre cómo configurar un entorno de Microsoft Azure para que se admitan cargas de trabajo de infraestructura como servicio (IaaS) de Windows Server que requieran Active Directory. También descubrirá cómo integrar un entorno de AD DS local en Azure.

### Objetivos de aprendizaje. Tras finalizar este módulo, podrá:

- Seleccionar un modelo de integración de Azure AD
- Planificar la integración de Azure AD
- Preparar instancias de AD DS local para la sincronización de directorios
- Instalar y configurar la sincronización de directorios mediante Azure AD Connect
- Implementar SSO de conexión directa
- Habilitar el inicio de sesión de Azure AD para una máquina virtual Windows de Azure
- Describir Azure AD DS
- Implementar y configurar Azure AD DS
- Administrar Windows Server 2019 en una instancia de Azure AD DS
- Unir una máquina virtual Windows Server a un dominio administrado
***

## Unidad 2
### Selección de un modelo de integración de Azure Active Directory

Azure Active Directory (AD) es un servicio de directorio administrado por Microsoft en la nube diseñado para aplicaciones basadas en la nube y en la web. Se mencionan las características de Azure AD, como la compatibilidad con la autenticación multifactor, la protección de identidades y el autoservicio de restablecimiento de contraseña. También se describen los inquilinos de Azure AD, que son instancias individuales de Azure AD y que están diseñados para garantizar el aislamiento entre ellas. 

Finalmente, se mencionan las diversas formas en que se puede utilizar Azure AD, incluyendo la configuración del acceso a las aplicaciones, la administración de usuarios y grupos, la habilitación de la federación entre organizaciones y la configuración del acceso condicional para usuarios y dispositivos.
***

## Unidad 3
### Planificación de la integración de Azure Active Directory

El artículo habla sobre cómo los equipos de TI pueden integrar Azure Active Directory (AD) con su AD local mediante la sincronización de directorios para permitir que los usuarios inicien sesión en servicios basados en la nube usando sus credenciales locales. La sincronización de directorios permite la sincronización de usuarios, grupos y contactos entre AD local y Azure AD. 

Se proporcionan dos cuentas de administrador para configurar la sincronización y los usuarios pueden iniciar sesión con el mismo nombre de usuario y contraseña en su inicio de sesión de dominio. 

Azure AD Connect es una herramienta que permite la sincronización entre instancias de AD local y Azure AD. La sincronización de Active Directory tiene un flujo unidireccional desde la instancia local de AD DS a Azure, pero algunos atributos se replican en la otra dirección gracias a las características de Azure AD Premium. Los nuevos usuarios, grupos y objetos de contacto en AD local se agregan a Azure AD al ejecutar Azure AD Connect.
***

## Unidad 4
### Preparación de la instancia local de Active Directory para la sincronización de directorios
Antes de implementar Azure AD Connect, el personal de TI de Contoso debe realizar comprobaciones previas para identificar posibles incidencias en la instancia local de AD DS y corregirlas. Algunas de las comprobaciones incluyen la identificación de caracteres no válidos en atributos de objeto y nombres UPN incorrectos, la detección de correo electrónico de dominio y recuentos de usuarios, y la identificación de niveles funcionales de dominio y extensiones de esquema.

Después de completar estas comprobaciones, se deben corregir las incidencias, como quitar los atributos duplicados, actualizar los atributos no válidos y quitar los caracteres no válidos en ciertos atributos.

Además, si se implementa SSO, es importante que los nombres UPN cumplan los requisitos y que los dominios utilizados sean enrutables. Para identificar y corregir incidencias en AD DS, se pueden utilizar herramientas como IdFix y ADModify.NET. La primera herramienta identifica y corrige errores de sincronización de objetos, mientras que la segunda herramienta es útil para realizar cambios en varios objetos.
***

## Unidad 5
### Instalación y configuración de la sincronización de directorios con Azure Active Directory Connect

La instalación de Azure AD Connect incluye varias aplicaciones relacionadas con la sincronización de directorios. Al ejecutar Azure AD Connect, se puede optar por usar la configuración rápida o personalizar las opciones de configuración. Si se opta por la personalización, se pueden elegir diferentes opciones, como usar un servidor SQL Server personalizado en lugar de una base de datos local y especificar grupos de sincronización personalizados.

En la configuración personalizada, también se pueden elegir diferentes opciones para identificar a los usuarios, como el atributo de correo electrónico, el atributo ObjectSID y msExchangeMasterAccountSID, el atributo sAMAccountName y mailNickname, o un atributo personalizado.

Azure AD Connect también permite seleccionar un subconjunto específico de usuarios para sincronizar con Azure AD, y se pueden habilitar características opcionales como la sincronización de hash de contraseñas y la escritura diferida de contraseñas.
***

## Unidad 6
### Implementación del inicio de sesión único de conexión directa

El equipo de TI de Contoso quiere permitir que los usuarios usen SSO para acceder a recursos locales y en la nube. Una opción es implementar la autenticación de paso a través de Azure AD mediante Azure AD Connect, que utiliza un agente local para escuchar las solicitudes externas de validación de contraseñas. 

La autenticación de paso a través admite varios escenarios de autenticación, como el inicio de sesión en aplicaciones web y de Office que admiten la autenticación moderna, pero no es compatible con ciertos escenarios, como la versión 1.0 de Windows PowerShell. La autenticación de paso a través no es lo mismo que la autenticación de AD FS, aunque ambos métodos usan la infraestructura local para autenticar a los usuarios. La implementación de Azure AD DS y Azure AD Connect Health puede ser necesaria en ciertos escenarios.
***

## Unidad 7
### Habilitación del inicio de sesión de Azure Active Directory para una máquina virtual Windows en Azure

En esta demostración, obtendrá información sobre lo siguiente:

- [Habilitar el inicio de sesión de Azure AD en una máquina virtual Windows.](https://learn.microsoft.com/es-es/training/modules/implement-hybrid-identity-windows-server/07-enable-azure-active-directory-login)
***

## Unidad 9
### Descripción de Azure Active Directory Domain Services

Azure Active Directory Domain Services es un servicio de Azure que proporciona servicios de dominio, como la administración de directivas de grupo, la unión de dominios y la autenticación Kerberos. Es compatible con instancias de AD DS locales y se puede integrar con ellas mediante Azure AD Connect. 

También se puede usar como servicio solo en la nube. Una de las principales ventajas de Azure AD DS es que los administradores no necesitan administrar ni actualizar controladores de dominio. Sin embargo, hay algunas limitaciones en el servicio, como la estructura plana de unidades organizativas y la falta de compatibilidad con filtros WMI o filtrado de grupos de seguridad. Azure AD DS se puede utilizar para migrar aplicaciones a la nube, unir máquinas virtuales de Azure a un dominio administrado por Azure AD DS y permitir que las aplicaciones locales utilicen la autenticación de enlace LDAP

***

## Unidad 10
### Implementación y configuración de Azure Active Directory Domain Services

Al habilitar Azure AD DS, los usuarios y grupos de Azure AD están disponibles en el dominio recién creado y se puede unir máquinas virtuales de Azure que ejecutan Windows al dominio y administrarlas mediante la configuración básica de la directiva de grupo.

Para habilitar Azure AD DS, es necesario tener un inquilino de Azure AD creado en una suscripción de Azure AD y tener la sincronización de hash de contraseñas implementada con Azure AD Connect. Durante la implementación, se debe seleccionar el nombre de dominio DNS que se utilizará para este servicio y el dominio que se sincronizará con el entorno local. Es importante destacar que no se debe utilizar un espacio de nombres de dominio DNS local o de Azure existente.

Además, se deben seleccionar la ubicación de Azure en la que se debe crear el dominio administrado y la red virtual a la que se conectará este servicio. Azure AD DS también crea dos aplicaciones empresariales en el inquilino de Azure AD durante el aprovisionamiento, las cuales son necesarias para atender el dominio administrado y, por tanto, no se deben eliminar.

Este servicio es especialmente útil para organizaciones híbridas que pueden integrar sus identidades desde sus instancias de AD DS local con Azure AD DS mediante Azure AD Connect. Los usuarios de organizaciones híbridas pueden tener la misma experiencia al acceder a recursos basados en dominio, en una infraestructura local o al acceder a recursos de máquinas virtuales que se ejecutan en una red virtual de Azure que se integra con Azure AD DS.

***

## Unidad 11
### Administración de Windows Server 2019 en un entorno de Azure Active Directory Domain Services

Implica la gestión de un dominio administrado por Azure AD DS que proporciona un dominio seguro para usuarios, aplicaciones y servicios. Los administradores del grupo de controladores de dominio de Azure AD DS tienen privilegios para configurar el GPO, administrar el DNS y unidades organizativas personalizadas, y acceder a equipos unidos al dominio administrado. 

Sin embargo, no pueden realizar tareas como extender el esquema del dominio o agregar controladores de dominio. Para unirse al dominio administrado, debe unirse a una red virtual de Azure, e instalar herramientas para administrar la instancia de Azure AD DS. Las herramientas de administración remotas como ADAC y PowerShell de Active Directory se pueden instalar como parte de la característica de Herramientas de administración remota del servidor (RSAT) en Windows Server. 

También puede usar el módulo de Active Directory para Windows PowerShell para administrar acciones comunes en el dominio administrado por Azure AD DS. Además, para habilitar a los usuarios para la autenticación en el dominio administrado, Azure AD DS necesita los valores hash de contraseñas en un formato adecuado para la autenticación de NTLM y Kerberos. 

A menos que Azure AD DS esté habilitado para el inquilino, Azure AD no generará ni almacenará los hash de contraseñas en el formato necesario para la autenticación NTLM o Kerberos.
***

## Unidad 12
### Creación y configuración de una instancia de Azure Active Directory Domain Services

En esta demostración, descubrirá cómo hacer lo siguiente:
- [Implementar una instancia de AD DS mediante Azure Portal](https://learn.microsoft.com/es-es/training/modules/implement-hybrid-identity-windows-server/12-create-configure-azure-active-directory-domain-services-instance)
***

## Unidad 13
### Unir una máquina virtual Windows Server a un dominio administrado

En esta demostración, descubrirá cómo hacer lo siguiente:

- [Unir una máquina virtual Windows Server a un dominio administrado](https://learn.microsoft.com/es-es/training/modules/implement-hybrid-identity-windows-server/13-join-windows-server-virtual-machine-managed-domain)

***

