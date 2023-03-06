# Implementación de Azure AD Identity Protection


## Introducción

Identity Protection es una herramienta que permite a las organizaciones automatizar la detección y corrección de riesgos basados en identidades, investigar riesgos mediante datos en el portal y exportar datos de detección de riesgos a utilidades de terceros para su posterior análisis.

### Escenario
Un ingeniero de seguridad usa Azure AD Identity Protection para configurar las características de Azure que supervisan y protegen las identidades del inquilino. Trabajará en tareas como:

1. Crear revisiones de acceso para comprobar cómo se usa cada identidad y que se asignan los derechos correctos.
2. Configurar directivas para identificar comportamientos de riesgo del usuario y patrones de inicio de sesión extraños.
3. Controlar y administrar el acceso a los recursos con directivas de acceso condicional.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

- Implementar y configurar Identity Protection
- Configurar MFA para usuarios, grupos y aplicaciones
- Crear directivas de acceso condicional para garantizar la seguridad
- Crear y seguir un proceso de revisión de acceso
***

## Unidad 2 
### Exploración de Azure AD Identity Protection

Azure AD Identity Protection es una herramienta de seguridad que permite a las organizaciones automatizar la detección y corrección de riesgos basados en la identidad, investigar los riesgos en el portal y exportar los datos de detección de riesgos a utilidades de terceros. Identity Protection se basa en los aprendizajes de Microsoft en su puesto en organizaciones con Azure AD, cuentas de Microsoft y juegos con Xbox para proteger a los usuarios. Se analizan 6.5 billones de señales al día para identificar y proteger a los clientes de las amenazas.

Las detecciones de riesgo en Azure AD Identity Protection incluyen todas las acciones sospechosas identificadas, relacionadas con las cuentas de usuario en el directorio. Identity Protection proporciona a las organizaciones acceso a recursos eficaces para que puedan responder rápidamente a actividades sospechosas.

Identity Protection incluye tres directivas predeterminadas que los administradores pueden optar por habilitar: Directiva de registro de Azure MFA, Directiva de riesgo de inicio de sesión y Directiva de acceso condicional personalizada. La primera ayuda a implementar Multi-Factor Authentication (MFA) de Azure mediante una directiva de acceso condicional que requiere registro al iniciar sesión. La segunda analiza las señales de cada inicio de sesión y calcula una puntuación de riesgo para aplicar requisitos organizativos. La tercera permite a los administradores crear una directiva de acceso condicional personalizada que incluya el riesgo de inicio de sesión como una condición de asignación. Todos ellos permiten excluir a los usuarios, como las cuentas de acceso o administrador de emergencia.

***

## Unidad 3
### Configuración de detecciones de eventos de riesgo
El artículo habla sobre la configuración de detecciones de eventos de riesgo en Azure Active Directory (Azure AD) para proteger a los usuarios y la organización de comportamientos de riesgo. Las directivas de Azure AD Identity Protection pueden bloquear automáticamente un intento de inicio de sesión o requerir una acción adicional como un cambio de contraseña, o bien solicitar una autenticación multifactor de Azure AD. Microsoft recopila y analiza señales anónimas de inicio de sesión de usuario para crear patrones de comportamiento correcto de inicio de sesión de usuario e identificar posibles intentos de inicio de sesión con riesgo.

Las acciones que pueden desencadenar la detección de riesgos de Azure AD Identity Protection incluyen usuarios con credenciales filtradas, inicios de sesión desde direcciones IP anónimas, viaje imposible a ubicaciones inusuales, inicios de sesión desde dispositivos infectados, e inicios de sesión desde direcciones IP con actividad sospechosa.

Las tres directivas disponibles en Azure AD Identity Protection son la Directiva de riesgo de usuario, Directiva de riesgo de inicio de sesión y Directiva de registro de MFA. Pueden ser activadas o desactivadas y se puede elegir el umbral para el nivel de riesgo. Esto permite decidir cómo se aplican los controles a los eventos de inicio de sesión sospechosos. En general, estas directivas son una capa de protección adicional para la organización.
***

## Unidad 4
### Implementación de la directiva de riesgo de usuario

La configuración de detecciones de eventos de riesgo en Azure Active Directory (Azure AD) se usa para proteger a los usuarios y la organización de comportamientos de riesgo. Las directivas de Azure AD Identity Protection pueden bloquear automáticamente un intento de inicio de sesión o requerir una acción adicional como un cambio de contraseña, o bien solicitar una autenticación multifactor de Azure AD. Microsoft recopila y analiza señales anónimas de inicio de sesión de usuario para crear patrones de comportamiento correcto de inicio de sesión de usuario e identificar posibles intentos de inicio de sesión con riesgo.

Las acciones que pueden desencadenar la detección de riesgos de Azure AD Identity Protection incluyen usuarios con credenciales filtradas, inicios de sesión desde direcciones IP anónimas, viaje imposible a ubicaciones inusuales, inicios de sesión desde dispositivos infectados, e inicios de sesión desde direcciones IP con actividad sospechosa.

Las tres directivas disponibles en Azure AD Identity Protection son la Directiva de riesgo de usuario, Directiva de riesgo de inicio de sesión y Directiva de registro de MFA. Pueden ser activadas o desactivadas y se puede elegir el umbral para el nivel de riesgo. Esto permite decidir cómo se aplican los controles a los eventos de inicio de sesión sospechosos. En general, estas directivas son una capa de protección adicional para la organización.
***

## Unidad 4
### Implementación de la directiva de riesgo de usuario

El resumen sobre la implementación de la directiva de riesgo de usuario en Azure AD Identity Protection indica que esta herramienta calcula la probabilidad de que se haya puesto en peligro una identidad y permite a los administradores tomar decisiones en función de esta señal de puntuación de riesgo. Los administradores pueden elegir bloquear el acceso, permitir el acceso o permitir el acceso pero requerir un cambio de contraseña mediante el autoservicio de restablecimiento de contraseña de Azure AD. 

También pueden utilizar un umbral alto durante la implementación de la directiva o un umbral bajo para mayor seguridad. Además, el informe de usuarios de riesgo proporciona detalles sobre las detecciones, historial de inicios de sesión de riesgo y riesgos anteriores de los usuarios, lo que permite a los administradores actuar sobre estos eventos, como restablecer la contraseña del usuario, confirmar o descartar el riesgo y bloquear el inicio de sesión del usuario. También pueden investigar con más detalle con Azure ATP.
***

## Unidad 5
### Implementación de la directiva de riesgo de inicio de sesión

El riesgo de inicio de sesión representa la probabilidad de que una solicitud de autenticación no sea autorizada por el propietario de la identidad. La directiva de riesgo de inicio de sesión en Azure Identity Protection permite evaluar el riesgo de inicio de sesión como parte de una directiva de acceso condicional. 

Las condiciones que se pueden configurar en la directiva incluyen la ubicación, las aplicaciones cliente y los inicios de sesión no seguros. Los administradores pueden tomar medidas en función de los eventos, como confirmar la seguridad o el peligro del inicio de sesión. El informe de inicios de sesión de riesgo proporciona información sobre los inicios de sesión clasificados como de riesgo, así como los niveles de riesgo, tipos de detección desencadenados y detalles de MFA, dispositivo, aplicación y ubicación.
***

## Unidad 6
### Implementación de la autenticación multifactor en Azure

En resumen, la autenticación multifactor (MFA) de Azure Active Directory ayuda a proteger el acceso a los datos y aplicaciones al requerir una segunda forma de autenticación, lo que puede ayudar a mitigar los ataques de robo de credenciales. 

MFA funciona con una variedad de métodos de autenticación fáciles de usar, incluyendo llamadas telefónicas, mensajes de texto, notificaciones de aplicaciones móviles y códigos de verificación de aplicaciones móviles. Además, MFA ayuda a proteger la empresa mediante la supervisión de la seguridad y los informes basados en el aprendizaje automático que identifican los patrones de inicio de sesión incoherentes, y agrega una capa de seguridad a la cuenta de administrador de Azure. MFA es compatible con Microsoft 365, Salesforce y miles de aplicaciones de software como servicio (SaaS).
***

## Unidad 7
### Exploración de la configuración de la autenticación multifactor

La configuración de autenticación multifactor (MFA) en Azure AD ofrece opciones para mejorar la seguridad de las cuentas de usuario mediante la adición de un segundo factor de autenticación. Además de las opciones estándar de MFA, Azure AD también ofrece la capacidad de personalizar la configuración de MFA según las necesidades de la organización.

La configuración de bloqueo de cuenta permite especificar el número de intentos de MFA que se permiten antes de que se bloquee la cuenta durante un período de tiempo. También se puede bloquear la autenticación para una cuenta asociada si el dispositivo del usuario se ha perdido o ha sido robado. La característica de alerta de fraude permite a los usuarios notificar intentos fraudulentos de acceder a sus recursos, y la cuenta del usuario se bloqueará si se notifica el fraude. Los administradores pueden revisar los inicios de sesión y desbloquear la cuenta del usuario si es necesario.

Las notificaciones por correo electrónico se pueden configurar para alertar a los administradores de identidad cuando los usuarios notifiquen alertas de fraude. Azure AD también admite el uso de tokens TOTP SHA-1 de OATH, que actualizan los códigos cada 30 o 60 segundos.
La función de dirección IP de confianza permite a los usuarios federados o a los intervalos de direcciones IP omitir la autenticación en dos pasos. Las selecciones que se pueden realizar dependen de si tiene inquilinos administrados o federados. La omisión de las direcciones IP de confianza solo funciona desde dentro de la intranet de la empresa. Si un usuario inicia sesión desde fuera de la intranet de la empresa, el usuario debe autenticarse mediante la verificación en dos pasos, incluso si presenta una notificación de AD FS.
***

## Unidad 8
### Habilitación de la autenticación multifactor

La autenticación multifactor (MFA) es una técnica de seguridad que requiere que los usuarios proporcionen dos o más formas de autenticación para verificar su identidad. Para habilitar MFA en Azure Active Directory, se debe ir a las Propiedades del usuario y seleccionar la opción de MFA. Desde allí, se pueden habilitar usuarios individuales o grupos de usuarios en masa con PowerShell. Los usuarios deben configurar sus ajustes de MFA después de iniciar sesión por primera vez después de que se haya habilitado MFA. Los estados de los usuarios pueden ser Habilitado, Aplicado o Deshabilitado.

La habilitación de MFA para los administradores globales se incluye de forma gratuita y proporciona un nivel adicional de seguridad al administrar y crear recursos de Azure. La autenticación secundaria incluye llamadas telefónicas, mensajes de texto y la aplicación de autenticador. Es importante tener en cuenta que solo se puede habilitar MFA para cuentas organizativas almacenadas en Active Directory, también conocidas como cuentas profesionales o educativas.

***

## Unidad 9
### Implementación del acceso condicional de Azure AD

El artículo describe cómo el acceso condicional es una herramienta importante utilizada por Azure Active Directory para aplicar directivas de seguridad a los usuarios y recursos de una organización. La identidad del usuario es considerada como el nuevo plano de control y se utilizan señales contextuales para aplicar controles de acceso adecuados. Las directivas de acceso condicional se aplican después de la autenticación y pueden ser utilizadas para proteger recursos y habilitar el acceso a ellos una vez que se cumplen condiciones específicas.
***

## Unidad 10
### Configuración de las condiciones de acceso condicional

La configuración de las condiciones de acceso condicional es una funcionalidad de Azure AD que permite aplicar controles sobre el acceso a las aplicaciones en función de condiciones específicas desde una ubicación central. Seis condiciones de acceso condicional incluyen usuario/grupo, aplicación en la nube, estado del dispositivo, ubicación (intervalo IP), aplicación cliente y riesgo de inicio de sesión. 

Puede usar combinaciones de estas condiciones para obtener la directiva de acceso condicional exacta que necesita. Los controles de acceso pueden bloquear el acceso por completo o conceder acceso con más requisitos seleccionando los controles deseados, como requerir MFA, conceder acceso solo a dispositivos de confianza, requerir un dispositivo unido a un dominio, etc. La condición de usuarios y grupos es obligatoria en una directiva de acceso condicional.
***

## Unidad 11
### Implementación de revisiones de acceso

Las revisiones de acceso en Azure AD son importantes porque permiten a las organizaciones administrar de manera eficiente la pertenencia a grupos, el acceso a aplicaciones empresariales y las asignaciones de roles. Esto ayuda a asegurarse de que solo las personas adecuadas tengan acceso continuado a los recursos y evita los riesgos y malos resultados en las auditorías debido a los derechos de acceso excesivos. Las revisiones de acceso se utilizan en varios casos, como cuando hay demasiados usuarios con roles con privilegios, cuando la automatización no es viable, cuando un grupo se utiliza para un nuevo propósito, cuando hay acceso a datos críticos para la empresa, para mantener la lista de excepciones de una directiva, y para confirmar que los invitados todavía tienen una necesidad empresarial legítima de acceso. 

Las revisiones se pueden configurar para repetirse periódicamente con una frecuencia establecida y se pueden realizar en las revisiones de acceso de Azure AD, las aplicaciones empresariales de Azure AD (en versión preliminar) o en Azure AD Privileged Identity Management. Es importante tener en cuenta que se necesita una licencia de Azure AD Premium P2 para utilizar esta función, aunque no es necesaria para los usuarios con roles de administrador global o administrador de usuarios que establecen revisiones de acceso.
***


