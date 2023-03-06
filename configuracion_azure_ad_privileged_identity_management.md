# Configuración de Azure AD Privileged Identity Management


## Introducción

Azure AD Privileged Identity Management (PIM) le permite administrar, controlar y supervisar el acceso a los recursos más importantes de su organización. Puede proporcionar a los usuarios acceso Just-In-Time y Just Enough para permitirles realizar sus tareas.

### Escenario

Los ingenieros de seguridad usan Privileged Identity Management para proteger los privilegios de administrador y mitigar el riesgo de derechos de acceso excesivos o mal usados. A continuación se indican algunas tareas comunes:

1. Configuración del ámbito de usuarios y roles basado en la Confianza cero.
2. Configuración de un flujo de trabajo de PIM para exigir la aprobación del uso de roles y supervisar el acceso.
3. Implementación de acceso Just-In-Time.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

- Describir la Confianza cero y cómo afecta a la seguridad
- Configurar e implementar roles con Privileged Identity Management (PIM)
- Evaluar la utilidad de cada configuración de PIM en relación con los objetivos de seguridad
***

## Unidad 2
### Exploración del modelo de confianza cero

La confianza cero es una arquitectura de seguridad que protege los recursos corporativos mediante la eliminación de dispositivos desconocidos y no administrados y la limitación del movimiento lateral. Este modelo se basa en el principio de "nunca confiar, comprobar siempre", y requiere que todos los componentes, incluyendo la identidad del usuario, el dispositivo, la red y las aplicaciones, se validen y demuestren su confianza antes de conceder acceso a los recursos corporativos. 

La autenticación segura de la identidad, la inscripción de dispositivos en la administración de dispositivos, el acceso de privilegios mínimos y la verificación del estado de los servicios son elementos críticos para la implementación del modelo de confianza cero. Microsoft recomienda este modelo de seguridad y ha desarrollado una arquitectura de referencia simplificada para su implementación, que se basa en tres principios rectores: comprobar explícitamente, usar el acceso de privilegios mínimos y asumir que hay brechas.

## Unidad 3
### Revisión de la evolución de la administración de identidades

La administración de identidades ha evolucionado para abordar las necesidades de las organizaciones modernas y la seguridad de las cuentas con privilegios. Microsoft Identity Manager (MIM) ayuda a las organizaciones a administrar usuarios, credenciales y acceso dentro de sus organizaciones y entornos híbridos. Las identidades híbridas incluyen varias identidades de usuario, como Windows Server Active Directory.

La identidad digital se ha convertido en el nuevo firewall, el límite de seguridad y el plano de control. La administración de identidades ha evolucionado desde el enfoque tradicional hasta el óptimo, pasando por el avanzado. Los enfoques tradicionales de identidad incluyen proveedores de identidades locales sin inicio de sesión único presente entre las aplicaciones en el entorno local y en la nube. Los enfoques avanzados de identidad incluyen el uso de directivas de acceso condicional y análisis mejorados de riesgo de identidad. Los enfoques óptimos de identidad incluyen la autenticación sin contraseña habilitada, análisis en tiempo real del usuario, la ubicación, los dispositivos y el comportamiento, y protección continua frente al riesgo de identidad.

Para un mundo sin contraseña, se recomienda exigir MFA y reducir flujos de trabajo de autenticación heredados, así como quitar contraseñas y crear coherencia entre Active Directory Domain Services y Azure Active Directory. Además, se recomienda Azure AD Privileged Identity Management como servicio de ayuda a la protección de cuentas con privilegios.
***

## Unidad 4
### Implementación de Azure AD Privileged Identity Management

Azure AD Privileged Identity Management (PIM) es un servicio de Microsoft que permite administrar, controlar y supervisar el acceso a recursos importantes en una organización, incluyendo recursos de Azure AD, Azure y otros servicios en línea de Microsoft. Con PIM, las organizaciones pueden otorgar acceso con privilegios "Just-In-Time" (JIT) a los recursos de Azure y Azure AD, lo que ayuda a mitigar el riesgo de derechos de acceso excesivos, innecesarios o mal usados.

PIM ofrece características clave como la concesión de acceso con privilegios JIT, asignación de acceso con límite de tiempo a los recursos, requisito de aprobación para activar los roles con privilegios, aplicación de Azure Multi-Factor Authentication (MFA), uso de justificación para comprender por qué se activan los usuarios, obtención de notificaciones cuando se asigna un privilegio a un usuario y cuando el privilegio se activa, realización de revisiones de acceso, y descarga del historial de auditoría.

PIM se utiliza para ver los usuarios que tienen asignados roles con privilegios, habilitar el acceso administrativo JIT a servicios de Microsoft Online Services y recursos de Azure, revisar un historial de activación del administrador, obtener alertas sobre los cambios en las asignaciones del administrador, requerir la aprobación para activar los roles de administrador con privilegios de Azure AD, revisar la pertenencia a roles administrativos y requerir a los usuarios que proporcionen una justificación para la pertenencia continuada.

## Unidad 5
### Configuración del ámbito de Privileged Identity Management

Privileged Identity Management (PIM) de Azure AD permite asignar a los usuarios roles de administración en Azure AD y en los recursos de Azure. PIM asigna a los usuarios a uno o varios roles de Azure AD y puede asignar una persona para que esté permanentemente en el rol o sea apta para el rol. Algunos roles administrados en PIM incluyen administrador global, administrador de roles con privilegios, administrador de facturación, administrador de contraseñas, administrador de servicios, administrador de control de usuarios, administrador de Exchange y administrador de SharePoint. Los roles de recursos de Azure están vinculados a un recurso, grupo de recursos, suscripción o grupo de administración de Azure.


Rol de Azure AD | Función
-- | --
Administrador global | Tiene acceso a todas las características administrativas. Puede tener más de un administrador global en la organización. La persona que se suscribe para comprar Microsoft 365 se convierte automáticamente en administrador global.
Administrador de roles con privilegios | Administra PIM de Azure AD y actualiza las asignaciones de roles para otros usuarios.
Administrador de facturación | Realiza compras, administra suscripciones, administra incidencias de soporte técnico y supervisa el estado del servicio.
Administrador de contraseñas | Los usuarios con este rol tienen una capacidad limitada para administrar las contraseñas. Este rol no concede la capacidad de administrar solicitudes de servicio ni supervisar el estado del servicio.
Administrador de servicios | Administra las solicitudes de servicio y supervisa el estado del servicio.
Administrador de control de usuarios | Restablece las contraseñas, supervisa el estado del servicio y administra cuentas de usuario, grupos de usuarios y solicitudes de servicio.
Administrador de Exchange | Tiene acceso administrativo a Exchange Online a través del centro de administración de Exchange (EAC) y puede realizar prácticamente cualquier tarea en Exchange Online.
Administrador de SharePoint | Tiene acceso administrativo a SharePoint Online a través del centro de administración de SharePoint Online y puede realizar prácticamente cualquier tarea en SharePoint Online.
Administrador de Skype Empresarial | Tiene acceso administrativo a Skype Empresarial a través del centro de administración de Skype Empresarial y puede realizar prácticamente cualquier tarea en Skype Empresarial Online.
***

## Unidad 6
### Implementación de la incorporación de Privileged Identity Management

La incorporación de Privileged Identity Management (PIM) requiere una licencia de Azure AD Premium P2, Enterprise Mobility + Security (EMS) E5 o Microsoft 365 M5. El primer administrador global que use PIM se asigna automáticamente los roles de Administrador de seguridad y Administrador de roles con privilegios en el directorio, y solo los administradores de roles con privilegios pueden administrar las asignaciones de roles de directorio de Azure AD de los usuarios. Los administradores de recursos pueden asignar roles, configurar valores de roles y revisar el acceso con PIM para los recursos de Azure, pero nadie más en la organización de Azure Active Directory tiene acceso de escritura por defecto. Se debe asegurar que siempre haya al menos dos usuarios en un rol de administrador de roles con privilegios.
***

## Unidad 7
### Exploración de las opciones de configuración de Privileged Identity Management

La configuración de Privileged Identity Management (PIM) permite establecer opciones para la activación, asignación y notificación de roles con privilegios. En cuanto a la activación, se pueden establecer la duración máxima, requerir autenticación multifactor y solicitar una justificación. Además, se puede requerir la aprobación de uno o varios usuarios para activar un rol. 

En cuanto a la asignación, se puede permitir asignaciones permanentes y establecer fechas de inicio y finalización. En algunos casos, no es necesario que los usuarios soliciten la activación, y Privileged Identity Management no requerirá autenticación multifactor en ese caso. En cuanto a la notificación, se pueden enviar notificaciones cuando los miembros estén asignados como elegibles o activos en un rol, y cuando el rol esté activado. Las notificaciones pueden enviarse a administradores, solicitantes y aprobadores.
***

## Unidad 8
### Implementación de un flujo de trabajo de Privileged Identity Management

El objetivo es administrar los roles de acceso con privilegios elevados en Azure AD y supervisar el acceso, auditar las elevaciones de las cuentas y recibir alertas a través de un panel de administración en Azure Portal.

El acceso con privilegios elevados incluye los roles de trabajos que necesitan un mayor acceso, como el soporte técnico, los administradores de recursos, los propietarios de recursos, los administradores de servicios y los administradores globales. El acceso basado en roles se administra en el nivel de recurso. Se racionaliza las nuevas solicitudes de acceso con privilegios elevados y se lleva a cabo una nueva atestación periódica para los roles con privilegios elevados.

Se introdujo el concepto de administradores permanentes y elegibles en Azure AD y Azure. Los administradores permanentes tienen conexiones de roles con privilegios elevados persistentes, mientras que los administradores elegibles tienen acceso con privilegios solo cuando lo necesitan.

Para activar un rol, un administrador elegible inicializa Azure AD PIM en Azure Portal y solicita la activación de rol por tiempo limitado. Los usuarios que solicitan la activación deben cumplir las directivas de acceso condicional para asegurarse de que proceden de ubicaciones y dispositivos autorizados y sus identidades deben comprobarse mediante la autenticación multifactor.

Un panel en Azure Portal ofrece una vista centralizada de las alertas, número de usuarios asignados a cada rol con privilegios, número de administradores elegibles y permanentes, revisiones de acceso en curso y el historial de auditoría de PIM. El registro de auditoría de PIM realiza un seguimiento de los cambios en las asignaciones de roles con privilegios y del historial de activación de roles. Las revisiones de acceso permiten a los administradores revisar los permisos de los empleados y los administradores.
***





