# Administración de la autenticación de dispositivos

## Introducción
En este módulo se aborda la importancia de la autenticación y administración de dispositivos al implementar Azure AD en una organización. La protección de las identidades de los dispositivos es crucial para mantener un entorno de TI seguro y fiable, al igual que la autenticación de usuarios y la protección de identidades. Azure AD proporciona las funcionalidades necesarias para unir dispositivos con Windows y administrarlos mediante métodos distintos en comparación con Active Directory Domain Services. A lo largo del módulo, se proporcionan conocimientos valiosos sobre la autenticación y administración de dispositivos en Azure AD.

### Objetivos: Después de completar este módulo, podrá:

* Descripción del concepto de unión a Azure AD.
* Explique las limitaciones, las ventajas y los requisitos previos de la unión a Azure AD.
* Una un dispositivo a Azure AD.
* Administre dispositivos unidos a Azure AD.

## Unidad 2: Descripción de la unión a Azure AD
Descripción de la unión a Azure AD

Con Windows 11 o versiones posteriores, se puede unir un dispositivo a Azure AD además de un dominio de AD DS. Los dispositivos que se unen a un dominio de AD DS acceden a servicios y aplicaciones locales, mientras que los dispositivos que se unen a Azure AD pueden acceder a recursos en la nube y ser administrados mediante Intune.

La unión a Azure AD es ventajosa para las empresas que operan y administran identidades en la nube, para instituciones educativas con estudiantes a corto plazo, si la mayoría de las aplicaciones y recursos se encuentran en la nube, para separar cuentas temporales y permitir que los usuarios unan sus propios dispositivos al entorno organizativo.

Los usuarios pueden unir dispositivos Windows a Azure AD durante la configuración inicial de Windows o posteriormente mediante su configuración del sistema. Es necesario preparar Azure AD para que pueda unirse a un dispositivo.

## Unidad 3: Examen de las limitaciones, las ventajas y los requisitos previos de la unión a Azure AD
La unión a Azure AD es posible siempre que el servicio de registro de dispositivos esté configurado y el inquilino de Azure AD tenga permiso para unir dispositivos y no haya alcanzado el límite máximo de dispositivos registrados. Además, si el inquilino es federado, el proveedor de identidad debe admitir puntos de conexión de nombre de usuario y contraseña WS-Fed y WS-Trust.

Las ventajas de la unión a Azure AD incluyen inicio de sesión único (SSO) a las aplicaciones y servicios SaaS, itinerancia de configuraciones de usuario, compatibilidad con Windows Hello, restricción de acceso a aplicaciones según las políticas de cumplimiento, acceso ininterrumpido a recursos locales y compatibilidad con una infraestructura de Windows Server Active Directory local.

La unión a Azure AD es ideal para organizaciones que priorizan la nube o que usan solo la nube y funciona bien incluso en un entorno híbrido. Es especialmente útil para administrar dispositivos móviles o para proporcionar capacidades de unión a los trabajadores de sucursales remotas con infraestructura local limitada.

## Unidad 4: Unión de dispositivos a Azure AD
Este texto describe el proceso de autenticación y registro de dispositivos en Azure AD. Cuando un dispositivo Windows busca un inquilino en Azure AD, se verifica si es un dominio federado o no. En el primer caso, se redirige al servidor del servicio de token seguro local (STS) como AD FS. Si es un usuario en un dominio no federado, deberá escribir sus credenciales directamente en la página hospedada en Azure AD y, a continuación, se le presentará un desafío de autenticación multifactor. 

Después, Azure AD verificará si se requiere una inscripción en la administración de dispositivos móviles y registrará el dispositivo en el directorio de la organización en Azure AD y lo inscribirá en la administración de dispositivos móviles, si procede. Finalmente, si es un usuario administrado, se le llevará automáticamente al escritorio mediante el proceso de inicio de sesión automático. En cambio, si es un usuario federado, verá la pantalla de inicio de sesión de Windows y deberá escribir sus credenciales.

## Unidad 5: Administración de dispositivos unidos a Azure AD
La administración de dispositivos que se unen a Azure AD no se puede realizar con la directiva de grupo, y tampoco hay un mecanismo de administración integrado para dispositivos que no admiten esta función. Sin embargo, se puede configurar la integración entre Azure y un mecanismo de administración de dispositivos móviles, como Intune, para inscribir automáticamente los dispositivos que se unen a Azure AD. 

Es necesario tener una suscripción a Intune activa y asignar una licencia de Intune al usuario que une el dispositivo. Una vez que el dispositivo está inscrito en Intune, se pueden configurar directivas de configuración y seguridad, enfocadas principalmente en la seguridad y en las aplicaciones que se encuentran en dispositivos administrados.