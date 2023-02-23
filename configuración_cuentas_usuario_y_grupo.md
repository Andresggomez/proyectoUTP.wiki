# Configuración de cuentas de usuario y de grupo


## Introducción

El acceso a los recursos de Azure se controla mediante cuentas de usuario e identidades definidas en Azure Active Directory (Azure AD). Azure AD admite cuentas de grupo para ayudarle a organizar las cuentas de usuario y facilitar la administración.

En este módulo, su empresa quiere aprovechar las características de la cuenta de usuario y grupo en Azure AD. Debe comprender los conceptos de cuentas de usuario y cuentas de grupo. Busca información sobre cómo crear, configurar y administrar estas cuentas. La organización necesita compatibilidad con la configuración masiva de opciones, la organización de cuentas de grupo y la administración de cuentas en varios directorios.

### Objetivos de aprendizaje. En este módulo aprenderá a:

- Configurar cuentas de usuario y propiedades de las cuentas de usuario
- Crear cuentas de usuario
- Importar cuentas de usuario de forma masiva con una plantilla
- Configurar cuentas de grupo y tipos de asignación
***

## Unidad 2
### Crear las cuentas de usuario

En Azure, cada usuario que necesite acceder a sus recursos debe tener una cuenta de usuario de Azure, que contiene toda la información necesaria para autenticar al usuario durante el proceso de inicio de sesión. 

### Azure Active Directory (Azure AD) admite tres tipos de cuentas de usuario: 

- **Identidad en la nube**, identidades sincronizadas con Directory y usuario invitado. La elección de qué tipo de cuenta de usuario utilizar depende de la forma en que los usuarios son definidos (en la nube o en el entorno local) y si son internos o externos a la organización de Azure AD. Las identidades en la nube solo se definen en Azure AD y se utilizan para cuentas de administrador y usuarios administrados internamente. 

- **Las identidades sincronizadas con Directory** se definen en una instancia local de Active Directory y se sincronizan con Azure a través de Azure AD Connect. 

- **Las cuentas de usuario invitado** se definen fuera de Azure, como en otros proveedores de nube o cuentas de Microsoft, y son útiles para proporcionar acceso a colaboradores externos.

Es importante considerar dónde se definen los usuarios y si hay usuarios externos a la organización, y permitir que los colaboradores externos accedan a los recursos de Azure utilizando el tipo de cuenta de usuario invitado. También se puede implementar una combinación de tipos de cuentas de usuario para satisfacer las necesidades empresariales de la organización.
***

## Unidad 3
### Administrar cuentas de usuario

Hay varias formas de agregar cuentas de usuario en Azure AD, incluyendo el uso de Azure Portal, el Centro de administración de Microsoft 365, la consola de administración de Microsoft Intune y la CLI de Azure.

Las cuentas de usuario en Azure AD tienen un nombre para mostrar y un nombre de cuenta de usuario asociado. La información y configuración del usuario se almacenan en el perfil de la cuenta de usuario, que puede incluir datos como el puesto del usuario y su dirección de correo electrónico. Los usuarios con privilegios de administrador global o administrador de usuarios pueden predefinir los datos del perfil en las cuentas de usuario, como el número de teléfono principal de la empresa.

Al administrar cuentas de usuario en la nube, se deben tener en cuenta aspectos como permitir que los usuarios establezcan la información del perfil en sus cuentas, considerar las opciones de restauración para las cuentas eliminadas y recopilar información de inicio de sesión y registro de auditoría para las cuentas de usuario.

En resumen, la administración de cuentas de usuario de identidad en la nube en Azure AD es importante para garantizar un acceso seguro y eficiente a los recursos de la organización.
***

## Unidad 4
### Creación masiva de cuentas de usuario

Azure Active Directory permite la creación y eliminación masiva de cuentas de usuario a través de Azure Portal o Azure PowerShell. Solo los administradores tienen privilegios para hacer estas operaciones. 

Los administradores pueden descargar plantillas CSV para completar con los datos de las cuentas de usuario y luego subirlas para realizar operaciones masivas. Al crear cuentas de usuario, se deben considerar convenciones de nomenclatura, contraseñas iniciales y estrategias para minimizar errores. Descargar y solucionar errores en grupos de usuarios más pequeños puede simplificar el proceso de creación masiva.
***

## Unidad 5
### Creación de cuentas de grupo

Azure Active Directory permite crear dos tipos de cuentas de grupo: grupos de seguridad y grupos de Microsoft 365. Los grupos de seguridad se utilizan para administrar el acceso a los recursos compartidos de un grupo de usuarios y se pueden crear para una directiva de seguridad específica. Por otro lado, los grupos de Microsoft 365 se utilizan para la colaboración y los miembros tienen acceso a recursos compartidos como buzones, calendarios y archivos.

Cuando se agregan miembros a un grupo, se pueden asignar derechos de acceso de diferentes maneras. Los derechos de acceso asignado permiten agregar usuarios específicos con permisos únicos, mientras que el usuario dinámico utiliza reglas de pertenencia dinámicas para agregar y quitar miembros automáticamente. Por último, el dispositivo dinámico (solo para grupos de seguridad) utiliza reglas de grupos dinámicos para agregar y quitar automáticamente dispositivos en grupos de seguridad.

Es importante tener en cuenta que solo un administrador de Azure AD puede implementar grupos de seguridad, mientras que tanto los usuarios normales como los administradores pueden usar grupos de Microsoft 365. Además, al agregar miembros a un grupo, se debe considerar qué grupos son necesarios para el funcionamiento de la organización y qué derechos de acceso se deben aplicar a los miembros del grupo.


## Unidad 6
### Crear unidades administrativas

Al diseñar una estrategia para la administración de identidades y la gobernanza en Azure, puede ser útil planificar la administración completa de la infraestructura de Azure Active Directory mediante la creación de unidades administrativas. 

Estas unidades pueden ayudar a restringir el ámbito administrativo y a dividir roles y responsabilidades en organizaciones con múltiples divisiones independientes. Al trabajar con unidades administrativas, es importante considerar herramientas de administración, requisitos de rol en Azure Portal y el ámbito de las unidades administrativas. 

Los miembros y administradores de una unidad administrativa pueden ejercer sus permisos de usuario predeterminados para examinar otros usuarios, grupos o recursos fuera de su unidad administrativa.



