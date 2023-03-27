# [Introducción a la administración de GitHub](#)


## Introducción 
Los administradores de GitHub tienen la tarea de proteger el código y los recursos de contenido de la organización, mientras proporcionan acceso a los repositorios para colaborar y compartir el trabajo en equipo. Si se le pide a alguien que cree un plan de adopción para toda la empresa, es necesario asegurarse de que todos los grupos tengan acceso adecuado a los repositorios correctos y que haya una forma sostenible de proporcionar permisos pertinentes a los equipos de contenido y desarrollo de software correspondientes. Para esto, es importante comprender las opciones disponibles en GitHub y asignar los niveles de acceso adecuados a las tareas que los administradores tendrán que realizar.

### Objetivos de aprendizaje. Al término de este módulo, sabrá hacer lo siguiente:

* Resumir las estructuras organizativas y los niveles de permisos que los administradores de GitHub pueden usar para organizar los miembros con el fin de controlar el acceso y la seguridad.
* Identificar las diversas tecnologías que permiten una estrategia de autenticación segura que ayude a los administradores a administrar de forma centralizada el acceso al repositorio.
* Describir las tecnologías necesarias para administrar los equipos y los miembros de forma centralizada mediante los servicios de información de directorio existentes y explicar la manera en que se puede usar GitHub como proveedor de identidades para la autenticación y la autorización.
***

## Unidad 2 : ¿Qué es la administración de GitHub?

La administración de GitHub se refiere a la gestión de los usuarios, permisos y repositorios en la plataforma de GitHub. En este sentido, hay dos niveles de administración en GitHub: el nivel de equipo y el nivel de organización. En el nivel de equipo, los usuarios se organizan en equipos con permisos de acceso en cascada y menciones para reflejar la estructura de la empresa o grupo. Los equipos son útiles para refinar los permisos de repositorio en un nivel más granular y habilitar la comunicación y notificación entre los miembros del equipo. 

Además, se pueden sincronizar los equipos con grupos de proveedores de identidades (IdP), lo que permite replicar los cambios automáticamente y reducir la necesidad de actualizaciones manuales y scripts personalizados. En este nivel, los administradores pueden crear, eliminar y cambiar el nombre de los equipos, agregar o quitar miembros de la organización, agregar o quitar colaboradores externos de los repositorios, habilitar o deshabilitar las discusiones del equipo en la página del equipo, cambiar la visibilidad del equipo dentro de la organización y administrar la asignación automática de revisión de código. 

En el nivel de organización, los usuarios colaboran en muchos proyectos a la vez. Los propietarios y los administradores pueden administrar el acceso de los miembros a los datos y los repositorios de la organización con sofisticadas características de seguridad y administración. En este nivel, los administradores pueden invitar a usuarios a unirse a la organización, organizar a los usuarios en un equipo y conceder permisos de "responsable de mantenimiento del equipo", agregar o quitar colaboradores externos de los repositorios de la organización, conceder niveles de permisos de repositorio a miembros y establecer el nivel de permiso base (predeterminado) para un repositorio determinado, configurar la seguridad y la facturación de la organización, extraer varios tipos de información sobre los repositorios mediante el uso de scripts personalizados y aplicar cambios en toda la organización mediante el uso de scripts personalizados.
***

## Unidad 3 : ¿Cómo funciona la autenticación de GitHub?
La autenticación en GitHub se puede realizar mediante varias opciones, como el nombre de usuario y la contraseña, los tokens de acceso personal, las claves SSH y las claves de implementación. El método recomendado es el uso de tokens de acceso personal o claves SSH, ya que el método básico de autenticación con nombre de usuario y contraseña ha demostrado ser inseguro en el manejo de información altamente confidencial.

Además, GitHub ofrece opciones de seguridad adicionales como la autenticación en dos factores (2FA), que agrega un nivel de seguridad adicional al inicio de sesión en la plataforma, y SSO de SAML, que permite a los propietarios de la organización y de la empresa controlar y proteger el acceso a los recursos de la organización en GitHub. Los propietarios de la organización pueden requerir que los miembros habiliten la autenticación en dos fases y también pueden aplicar ciertas políticas de seguridad a todas las organizaciones propiedad de una cuenta empresarial.
***

## Unidad 4 : ¿Cómo funcionan los permisos y la organización de GitHub?
GitHub tiene diferentes niveles de permisos para cada nivel jerárquico, como los permisos de repositorio, de equipo, de organización y de empresa. Para los permisos de repositorio, hay cinco niveles: lectura, evaluación de prioridades, escritura, mantenimiento y administración. Los permisos de equipo tienen dos niveles: miembro y responsable de mantenimiento. 

Para los permisos de organización, hay tres niveles: propietario, miembro y administrador de facturación. Además, se pueden establecer permisos predeterminados para todos los miembros de la organización. La elección de los permisos adecuados para cada nivel jerárquico es importante para garantizar la seguridad y la eficiencia del proyecto en GitHub.
***

