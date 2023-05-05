# Administración de identidades de Azure Active Directory

## Introducción
El resumen de introducción indica que al utilizar Azure AD es necesario administrar usuarios, grupos y dispositivos, pero se utilizan herramientas diferentes a las de AD DS. También se menciona la posibilidad de utilizar el control de acceso basado en roles (RBAC) de Azure y que es posible administrar varios inquilinos de Azure AD con una sola cuenta de inquilino. En esta lección se aprenderá cómo administrar Azure AD.

### Objetivos: Después de este módulo, podrá hacer lo siguiente:

* Describir RBAC y los roles de usuario en Azure AD.
* Crear y administrar usuarios en Azure AD.
* Crear y administrar grupos en Azure AD.
* Usar cmdlets de Windows PowerShell para administrar Azure AD.
* Describir cómo puede sincronizar objetos de AD DS con Azure AD.

## Unidad 2 : Análisis de RBAC y de los roles de usuario en Azure AD
Azure AD (Active Directory) es una plataforma de identidad y acceso basada en la nube de Microsoft. En Azure AD, los roles están integrados en los tres niveles de servicio y cada rol proporciona distintos niveles de permisos para todo el directorio. El administrador de servicios de la suscripción que hospeda la instancia de Azure AD es el administrador global predeterminado, con permisos completos para todos los objetos del directorio. El modelo de delegación en Azure AD es más simple que en AD DS, y con él se pueden conceder permisos a las aplicaciones registradas en un inquilino de Azure AD para sus usuarios y grupos.

Azure Portal ofrece una manera flexible y precisa de restringir la administración de recursos de Azure mediante la implementación de RBAC (Control de Acceso Basado en Roles). Este mecanismo se basa en tres roles integrados: propietario, colaborador y lector, que realizan un conjunto específico de acciones en los recursos de Azure que se exponen a través de Azure Portal.

Puede usar tres tipos de cuentas con Azure AD: cuenta organizativa, cuenta de referencia a una cuenta organizativa creada en otras instancias de Azure AD y cuenta de referencia a una cuenta Microsoft. En Azure AD, se pueden configurar usuarios con los roles de administrador global y administrador limitado, y este último puede asignar uno o varios de los siguientes roles administrativos, según las aplicaciones que se usen: administrador de contraseñas, administrador de servicios y administrador.


## Unidad 3: Crear y administrar usuarios en Azure AD
Azure Active Directory (Azure AD) permite a los usuarios, grupos y dispositivos ser administrados a través de Azure Portal, Microsoft Azure Active Directory para Windows PowerShell o Microsoft 365. Los usuarios pueden ser agregados a un directorio y también a grupos.

Existen dos tipos de cuentas de usuario en Azure Portal: Usuarios miembros, que son cuentas administradas por el inquilino de Azure AD, y usuarios invitados, que son cuentas que no son administradas por el inquilino, pero a las que se les asignan permisos.

Para crear y administrar usuarios, hay dos opciones: identidades en la nube mediante el uso exclusivo de Azure AD o identidades sincronizadas con un directorio mediante el uso de un servicio de directorio local para la sincronización con Azure AD.

Azure Portal ofrece una interfaz web sencilla para crear y administrar usuarios. Para crear un solo usuario, el usuario debe seguir estos pasos:

1. En Azure Portal, en el panel izquierdo, seleccionar Azure Active Directory.
2. Seleccionar Usuarios y grupos y, luego, Todos los usuarios.
3. Seleccionar + Nuevo usuario.
4. Escribir la información del usuario: nombre, nombre de usuario, perfil, propiedades, grupos y rol de directorio.
5. Seleccionar Crear para finalizar la creación de usuarios. Una vez creado el usuario, aparecerá una contraseña temporal.

En resumen, la administración de usuarios en Azure AD es fácil de realizar a través de Azure Portal, con opciones para crear identidades en la nube o identidades sincronizadas con un directorio local. Además, Azure Portal ofrece una interfaz web sencilla para crear y administrar usuarios.

## Unidad 4: Creación y administración de grupos en Azure AD
En Azure AD se pueden crear cuatro tipos de grupo: seguridad, seguridad habilitada para correo, distribución y grupos de Office 365. Los grupos de seguridad y de Office 365 se pueden crear en el Portal de Azure, mientras que los grupos de seguridad habilitados para correo y de distribución se crean en el Portal de Microsoft 365. 

La pertenencia a un grupo puede ser asignada o dinámica, y en este último caso se pueden basar en una consulta de objetos de Azure AD. Además, al crear un grupo con pertenencia dinámica, se debe seleccionar si es para usuarios o dispositivos. Los grupos de AD DS local con pertenencia dinámica no se sincronizan con Azure AD.

## Unidad 5: Administración de objetos de Azure AD con PowerShell
El módulo de Microsoft Azure Active Directory para el módulo de Windows PowerShell permite administrar usuarios, grupos y dispositivos de Azure AD. Para usarlo, se deben cumplir ciertos requisitos como tener Windows 7 o posterior, instalar Microsoft .NET Framework 3.51 y el Ayudante para el inicio de sesión de Microsoft Online Services. Para conectarse a Azure AD, se utiliza el comando Connect-MsolService.

Para crear varios usuarios de forma masiva, se puede importar un archivo .csv con información de cuenta o usar scripting Azure PowerShell. El archivo .csv debe tener el formato adecuado con la información del usuario. Luego, se usa el módulo de Microsoft Azure Active Directory para comandos de Windows PowerShell para procesar el archivo .csv y crear las cuentas de usuario.

## Unidad 6: Sincronización de objetos de AD DS con Azure AD
La sincronización de directorios permite la sincronización de usuarios, grupos y contactos entre Active Directory local y Azure AD para ofrecer la mejor experiencia de usuario a las organizaciones que tienen algunos servicios en sus redes y otros en la nube. Azure AD Connect es el componente que se utiliza para realizar la sincronización de directorios entre Azure AD y AD DS, permitiendo la personalización del flujo de atributos y la sincronización de contraseñas. Además, ofrece opciones de autenticación como la contraseña de nube independiente, la contraseña sincronizada, la autenticación de paso a través y las identidades federadas. 

El equipo que ejecuta Azure AD Connect debe comunicarse con Azure AD y estar en un miembro del dominio. La mayoría de las organizaciones usan la opción de configuración rápida para sincronizar un único bosque de AD DS con un inquilino de Azure AD, pero también se puede optar por la configuración personalizada. Después de la implementación de Azure AD Connect, los nuevos objetos de usuario, grupo y contacto en Active Directory local se replican en Azure AD.