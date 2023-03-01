# Realización de la administración segura de Windows Server

## Introducción

Comprenda el principio de privilegios mínimos, sepa cuándo usar estaciones de trabajo de acceso con privilegios e identifique cuentas con privilegios integradas.

### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Describir los modelos administrativos de menor privilegio.
- Implementar el privilegio delegado.
- Describir las estaciones de trabajo con privilegios de acceso.
- Describir los servidores de saltos.
***

## Unidad 2
### Definición de la administración con privilegios mínimos

La administración con privilegios mínimos es un principio de seguridad informática que consiste en restringir los derechos de acceso de los usuarios, las cuentas de servicio y los procesos informáticos a solo los permisos necesarios para realizar una tarea específica. Todos los usuarios deben iniciar sesión con una cuenta que tenga los permisos mínimos necesarios para completar la tarea actual y nada más, lo que protege contra código malintencionado y otros ataques. 

Sin embargo, el principio puede ser difícil de implementar, especialmente para los administradores, que no quieren iniciar sesión con una cuenta de usuario estándar para sus tareas cotidianas. Se debe identificar a las entidades de seguridad, como los usuarios y grupos que pertenecen a los grupos administrativos, y realizar los cambios necesarios para controlar la pertenencia a grupos en todos los equipos mediante la característica Grupos restringidos en un entorno de Active Directory Domain Services (AD DS).

***

## Unidad 3
### Implementación de los privilegios delegados

El informe describe cómo las cuentas de usuario con privilegios elevados deben estar estrechamente protegidas, pero hay usuarios que requieren determinados derechos de administrador para realizar sus tareas. Por lo tanto, se propone utilizar el Asistente para la delegación de controles de Active Directory para asignar permisos más granulares a usuarios o grupos específicos.

El Asistente para la delegación de controles permite asignar permisos en el nivel de la unidad de sitio, del dominio o de la organización y tiene tareas predefinidas, como crear y administrar cuentas de usuario, restablecer contraseñas, leer información del usuario, crear y administrar grupos, y más. También puede combinar permisos para crear tareas personalizadas.

Para iniciar el Asistente, se debe abrir Usuarios y equipos de Active Directory, buscar la unidad organizativa (OU) o el objeto de dominio en el que se desea delegar el control y hacer clic con el botón derecho para seleccionar Delegar control. Luego, se selecciona el usuario o grupo al que se desea delegar el control, se eligen las tareas que se van a delegar y se finaliza la asignación.

Después de asignar el acceso delegado, no se puede usar el Asistente para la delegación de controles para revisar la configuración. En su lugar, se debe seleccionar Ver y luego Características avanzadas en el menú de Usuarios y equipos de Active Directory para buscar la unidad organizativa y verificar o cambiar los permisos delegados en la pestaña Seguridad del cuadro de diálogo Propiedades de la unidad organizativa. El Asistente para la delegación de controles proporciona una interfaz sencilla basada en el Asistente para la configuración de permisos de AD DS en objetos de AD DS.
***

## Unidad 4
### Uso de estaciones de trabajo con privilegios de acceso

En resumen, una estación de trabajo de acceso con privilegios (PAW) es un equipo utilizado por administradores para tareas de administración y debe estar protegido de Internet y bloqueado para que solo se ejecuten aplicaciones necesarias. Se recomienda usar Windows 10 Enterprise para las PAW, ya que admite características de seguridad adicionales, como el control de aplicaciones de Windows Defender, Credential Guard de Windows Defender, Device Guard de Windows Defender y Windows Defender Exploit Guard.

Para mantener la seguridad, se recomienda que los administradores utilicen dos estaciones de trabajo: una PAW para tareas administrativas y otra para tareas cotidianas que no requieran elevación. Esto se puede lograr mediante perfiles de hardware de PAW, como hardware dedicado o uso simultáneo. Cada perfil tiene ventajas e inconvenientes, y se deben considerar antes de elegir uno.

***

## Unidad 5
### Uso delos servidores de salto

Los servidores de salto son servidores protegidos que se utilizan para obtener acceso a dispositivos y administrarlos en una zona de seguridad diferente, como una red interna y una red perimetral. Estos servidores pueden funcionar como el único punto de contacto y administración. Pueden proporcionar un medio para mejorar la seguridad en ubicaciones donde la seguridad física es más desafiante. Se deben proteger los servidores de salto porque no suelen tener datos confidenciales, pero las credenciales de usuario se almacenan en la memoria y los hackers malintencionados pueden interesarse por esas credenciales. Por ese motivo, normalmente se usa una PAW para obtener acceso a un servidor de saltos y así garantizar el acceso seguro.
***