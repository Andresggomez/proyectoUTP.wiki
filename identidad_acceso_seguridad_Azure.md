# Descripción de la identidad, el acceso y la seguridad de Azure

## En este módulo se tratan algunos de los métodos de autorización y autenticación disponibles con Azure.

Objetivos de aprendizaje
Al final de este módulo, podrá:

 - Descripción de los servicios de directorio de Azure, incluido Azure Active Directory (AD) y Azure AD DS
 - Descripción de los métodos de autenticación en Azure, incluido el inicio de sesión único (SSO), la autenticación multifactor (MFA) y sin contraseña
 - Descripción de identidades externas y acceso de invitado en Azure
 - Descripción del acceso condicional de Azure AD
 - Descripción del control de acceso basado en roles (RBAC) de Azure
 - Descripción del concepto de Confianza cero
 - Descripción del propósito del modelo de defensa en profundidad
 - Descripción del propósito de Microsoft Defender for Cloud

## Introducción

En este módulo, se le presentará la identidad, el acceso, y las herramientas y servicios de seguridad de Azure. 
Obtendrá información sobre los servicios de directorio en Azure, los métodos de autenticación y el control de acceso. También tratará cosas como Confianza cero y la defensa en profundidad, y cómo permiten mantener la nube más segura. 
Terminará con una introducción a Microsoft Defender for Cloud.

***

## Unidad 2

Azure Active Directory (Azure AD) es un servicio de directorio basado en la nube que permite a los usuarios iniciar sesión y acceder a aplicaciones en la nube de Microsoft y a aplicaciones personalizadas. 
Azure AD también puede ayudar a mantener la implementación de Active Directory local. 
Azure AD es similar a Active Directory en Windows Server y proporciona servicios de administración de acceso e identidades. 
La principal diferencia es que Azure AD es un servicio en la nube que está disponible globalmente, mientras que Active Directory se ejecuta localmente en la organización.

Al conectar Active Directory con Azure AD, Microsoft puede detectar intentos de inicio de sesión sospechosos para ayudar a proteger el entorno sin costo adicional. Por ejemplo, Azure AD puede detectar intentos de inicio de sesión desde ubicaciones inesperadas o dispositivos desconocidos. En resumen, Azure AD ofrece servicios de administración de identidades y acceso en la nube para aplicaciones de Microsoft y personalizadas, así como una capa adicional de seguridad para las implementaciones de Active Directory locales.

¿Qué es Azure AD y quiénes lo utilizan?

Azure AD (Azure Active Directory) es un servicio de Microsoft en la nube que proporciona servicios de autenticación y acceso a aplicaciones y recursos basados en la nube. 
Azure AD es utilizado por administradores de TI, desarrolladores de aplicaciones, usuarios y suscriptores de servicios en línea para controlar el acceso a aplicaciones y recursos, agregar funcionalidades a aplicaciones, administrar identidades, realizar acciones de mantenimiento, autenticar la identidad, proporcionar inicio de sesión único (SSO), y administrar aplicaciones y dispositivos en la nube y locales.

¿Cómo funciona la sincronización de Azure AD con AD local?

Se puede conectar Azure AD con Active Directory local a través de Azure AD Connect, que sincroniza las identidades de usuario entre la instalación local de Active Directory y Azure AD. 
Los cambios en las identidades de usuario se sincronizan entre ambos sistemas, lo que permite usar características como SSO, autenticación multifactor y autoservicio de restablecimiento de contraseña en ambos sistemas.

¿Qué es Azure Active Directory Domain Services?

Azure Active Directory Domain Services (Azure AD DS) es un servicio de dominio administrado que proporciona servicios como unión a un dominio, directivas de grupo, protocolo ligero de acceso a directorios (LDAP) y autenticación Kerberos o NTLM. 
Permite ejecutar aplicaciones heredadas en la nube que no pueden usar métodos de autenticación modernos o cuando no se quiere que las búsquedas de directorio regresen siempre a un entorno de AD DS local. 

Al crear un dominio administrado de Azure AD DS, se define un espacio de nombres único que actúa como nombre de dominio, y se implementan dos controladores de dominio de Windows Server en la región de Azure seleccionada. 

La plataforma Azure administra los controladores de dominio como parte del dominio administrado, incluidas las copias de seguridad y el cifrado en reposo mediante Azure Disk Encryption.
***

## Unidad 3

La autenticación es el proceso de establecer la identidad de una persona, servicio o dispositivo. 
Azure admite varios métodos de autenticación, incluyendo contraseñas estándar, inicio de sesión único (SSO), autenticación multifactor (MFA) y acceso sin contraseña. 
El SSO permite a los usuarios iniciar sesión una vez y utilizar esa credencial para acceder a varios recursos y aplicaciones de distintos proveedores. 
La autenticación multifactor es el proceso de solicitar a un usuario una forma adicional de identificación durante el proceso de inicio de sesión, lo que aumenta la seguridad. 
Azure AD Multi-Factor Authentication es un servicio de Microsoft que proporciona funcionalidades de autenticación multifactor.

***

## Unidad 4

Azure AD External Identities se refiere a la forma en que se puede interactuar de forma segura con usuarios externos a una organización en Azure. Las identidades externas pueden ser personas, dispositivos o servicios fuera de la organización. 
Con External Identities, los usuarios externos pueden usar sus propias credenciales para iniciar sesión, ya sea con una identidad digital corporativa o gubernamental, o con una identidad social no administrada como Google o Facebook. 
Azure AD y Azure AD B2C se utilizan para administrar el acceso y proteger los recursos. 
Las funcionalidades de External Identities incluyen la colaboración de empresa a empresa (B2B), la conexión directa B2B y la empresa a cliente de Azure AD (B2C), que permiten a los usuarios externos acceder a aplicaciones de Microsoft u otras aplicaciones empresariales. 
Con Azure AD, se puede habilitar fácilmente la colaboración entre distintas organizaciones mediante la característica B2B de Azure AD, y se puede asegurar que los usuarios invitados tengan el acceso adecuado mediante una revisión de acceso y certificación de los mismos.

***

## Unidad 5

El acceso condicional de Azure es una herramienta que utiliza Azure Active Directory para permitir o denegar el acceso a recursos basándose en señales de identidad como el usuario, la ubicación y el dispositivo utilizado. Los administradores de TI pueden utilizar el acceso condicional para proteger los recursos de la organización y permitir a los usuarios ser productivos en cualquier momento y lugar.

El acceso condicional también ofrece una experiencia de autenticación multifactor más detallada para los usuarios. En función de las señales de inicio de sesión, puede ser requerido o no un segundo factor de autenticación para acceder a los recursos. El acceso condicional es útil para requerir autenticación multifactor para acceder a aplicaciones en función del rol, ubicación o red del solicitante, limitar qué aplicaciones pueden conectarse a los servicios, exigir que los usuarios accedan a la aplicación solo desde dispositivos administrados y bloquear el acceso desde orígenes no confiables.

Durante el inicio de sesión, el acceso condicional recopila señales del usuario, toma decisiones basadas en esas señales y, después, aplica esa decisión para permitir o denegar la solicitud de acceso, o bien exigir una respuesta de autenticación multifactor. En el diagrama, se muestra este flujo de proceso.

***

## Unidad 6 

### Descripción del control de acceso basado en roles de Azure

El control de acceso basado en roles (RBAC) de Azure permite controlar el acceso a los recursos de la nube de forma granular, asignando permisos de acceso a usuarios o grupos basados en roles predefinidos o definidos por el usuario. 

Cada rol tiene un conjunto asociado de permisos de acceso que están relacionados con ese rol. 
Los ámbitos de aplicación pueden ser un grupo de administración, una suscripción, un grupo de recursos o un solo recurso, y los permisos otorgados en un ámbito primario se heredan en ámbitos secundarios. 
RBAC de Azure solo aplica permisos de acceso en el nivel de Resource Manager, por lo que la seguridad de la aplicación debe ser controlada por la propia aplicación.


El control de acceso basado en roles de Azure (RBAC de Azure) permite controlar el acceso que tienen los equipos de TI e ingeniería a los recursos de la nube de manera eficiente, asignando roles integrados o personalizados que contienen conjuntos específicos de permisos de acceso. 

Al asignar usuarios o grupos a uno o varios roles, se les otorgan automáticamente todos los permisos de acceso asociados. 

RBAC de Azure se aplica a un ámbito, que es un recurso o un conjunto de recursos en los que se permite este acceso. RBAC de Azure es jerárquico, lo que significa que al conceder acceso en un ámbito primario, todos los ámbitos secundarios heredan esos permisos. 

***

## Unidad 7

### Modelo de confianza cero 0

El modelo de Confianza Cero es un enfoque de seguridad que asume que siempre existe la posibilidad de una vulneración y, por lo tanto, se debe verificar explícitamente todas las solicitudes como si provinieran de una red no controlada. 

Este modelo se adapta eficazmente a la complejidad del entorno moderno, adopta los recursos móviles y protege a personas, dispositivos, aplicaciones y datos dondequiera que se encuentren. 

### El modelo se basa en tres principios rectores: 
 - Comprobar explícitamente: realice siempre las operaciones de autorización y autenticación en función de todos los puntos de datos disponibles.
 - Usar el acceso de privilegios mínimos: limite el acceso de los usuarios con Just-in-Time y Just-Enough-Access (JIT/JEA), directivas que se adaptan al nivel de riesgo y protección de datos.
 - Asumir que hay brechas: minimice el radio de expansión y el acceso a los segmentos. Comprobación del cifrado de un extremo a otro. Utilice el análisis para obtener visibilidad, impulsar la detección de amenazas y mejorar las defensas.

En el modelo de Confianza Cero, todos los usuarios deben autenticarse, y el acceso se concede basado en la autenticación, no en la ubicación. 

Este enfoque es necesario porque las redes corporativas ya no son restringidas y protegidas, y los dispositivos personales son cada vez más utilizados. Microsoft recomienda encarecidamente el modelo de seguridad de Confianza Cero para abordar el nuevo mundo informático y mejorar las defensas contra las amenazas.

***

## Unidad 8

### Descripción de defensa en profundidad

El objetivo de la defensa en profundidad es proteger la información y evitar que personas no autorizadas a acceder puedan sustraerla.

Una estrategia de defensa en profundidad usa una serie de mecanismos para ralentizar el avance de un ataque dirigido a adquirir acceso no autorizado a los datos.

## Capas de defensa en profundidad
Puede visualizar la defensa en profundidad como un conjunto de capas, con los datos que se van a proteger en el centro y todas las demás capas en funcionamiento para proteger esa capa de datos central.

Cada capa proporciona protección de modo que, si se produce una brecha en una capa, ya existe otra en funcionamiento para evitar una mayor exposición. Este enfoque elimina la dependencia de cualquier capa de protección única. Ralentiza un ataque y proporciona información de alertas sobre la que pueden actuar los equipos de seguridad, ya sea de forma automática o manual.

Aquí tiene una breve descripción del rol de cada capa:

 - La capa de **seguridad física** es la primera línea de defensa para proteger el hardware informático del centro de datos.
 - La capa de **identidad y acceso** controla el acceso a la infraestructura y al control de cambios.
 - La capa **perimetral** usa protección frente a ataques de denegación de servicio distribuido (DDoS) para filtrar los ataques a gran escala antes de que puedan causar una denegación de servicio para los usuarios.
 - La capa de **red** limita la comunicación entre los recursos a través de controles de acceso y segmentación.
 - La capa de **proceso** protege el acceso a las máquinas virtuales.
 - La capa de **aplicación** ayuda a garantizar que las aplicaciones sean seguras y estén libres de vulnerabilidades de seguridad.
 - La capa de **datos** controla el acceso a los datos empresariales y de clientes que es necesario proteger.

Estas capas proporcionan una guía para ayudarle a tomar decisiones de configuración de seguridad en todas las capas de las aplicaciones.

Azure proporciona herramientas y características de seguridad en todas las capas del concepto de defensa en profundidad.

### Seguridad física
La protección física del acceso a los edificios y el control del acceso al hardware de proceso del centro de datos son la primera línea de defensa.

La intención de la seguridad física es proporcionar medidas de seguridad físicas contra el acceso a los recursos. Estas medidas garantizan que no se puedan omitir otras capas y se controle apropiadamente la pérdida o el robo. Microsoft usa varios mecanismos de seguridad físicos en sus centros de datos de la nube.

### Identidad y acceso
La capa de identidad y acceso consiste en garantizar que las identidades están protegidas, que solo se otorga el acceso necesario y que se registran los cambios y los eventos de inicio de sesión.

En esta capa, es importante que realice lo siguiente:

 - Controle el acceso a la infraestructura y al control de cambios.
 - Use el inicio de sesión único (SSO)y la autenticación multifactor.
 - Audite los eventos y los cambios.

### Perímetro
El perímetro de la red protege frente a ataques basados en red contra los recursos. Identificar estos ataques, eliminar sus repercusiones y recibir alertas sobre ellos cuando suceden son formas importantes de proteger la red.

En esta capa, es importante que realice lo siguiente:

 - Use protección contra DDoS para filtrar los ataques a gran escala antes de que puedan afectar a la disponibilidad de un sistema para los usuarios.
 - Use firewalls perimetrales para identificar los ataques malintencionados contra la red y alertar sobre ellos.

### Red
En esta capa, el enfoque está en limitar la conectividad de la red en todos los recursos para permitir solo la necesaria. Al limitar esta comunicación, se reduce el riesgo de que se propaguen los ataques a otros sistemas de la red.

En esta capa, es importante que realice lo siguiente:

 - Limite la comunicación entre los recursos.
 - Deniegue de forma predeterminada.
 - Restrinja el acceso entrante de Internet y limite el saliente cuando sea apropiado.
 - Implemente conectividad segura a las redes locales.

### Proceso
El software malintencionado, los sistemas sin revisiones aplicadas y los sistemas protegidos inadecuadamente abren el entorno a los ataques. El enfoque en esta capa es asegurarse de que sus recursos de proceso estén seguros y de que cuenta con los controles adecuados para minimizar los problemas de seguridad.

En esta capa, es importante que realice lo siguiente:

 - Proteja el acceso a las máquinas virtuales.
 - Implemente la protección del punto de conexión de los dispositivos y mantenga los sistemas revisados y actualizados.

### Aplicación
La integración de la seguridad en el ciclo de vida de desarrollo de aplicaciones ayuda a reducir el número de vulnerabilidades en el código. Todos los equipos de desarrollo deberían asegurarse de que sus aplicaciones son seguras de forma predeterminada.

En esta capa, es importante que realice lo siguiente:

 - Garantice que las aplicaciones son seguras y están libres de vulnerabilidades.
 - Almacene los secretos de aplicación confidenciales en un medio de almacenamiento seguro.
 - Convierta la seguridad en un requisito de diseño en todo el desarrollo de aplicaciones.

### Datos
Los que almacenan y controlan el acceso a los datos son responsables de asegurarse de que están protegidos correctamente. A menudo, los requisitos legales dictan los controles y procesos que deben cumplirse para garantizar la confidencialidad, la integridad y la disponibilidad de los datos.

En casi todos los casos, los atacantes intentan conseguir datos:

 - Almacenados en una base de datos.
 - Almacenados en discos en máquinas virtuales.
 - Almacenados en aplicaciones de software como servicio (SaaS), como Office 365.
 - Administrados mediante el almacenamiento en la nube.

***

## Unidad 9

Microsoft Defender for Cloud es una herramienta de seguridad que supervisa y protege entornos en la nube, locales, híbridos y multinube. 
Ofrece una evaluación continua de la posición de seguridad, protección contra amenazas y detección de anomalías en los registros de actividad de Azure. También puede proteger recursos híbridos y de otras nubes, como AWS y GCP. 

Defender for Cloud incluye características de defensa nativas de Azure, como limitar la exposición a ataques por fuerza bruta y establecer directivas de acceso seguro. Además, permite clasificar automáticamente los datos en Azure SQL y obtener evaluaciones de vulnerabilidades en los servicios de Azure SQL y Azure Storage, así como recomendaciones para mitigarlas. La implementación de Defender for Cloud es fácil y se integra nativamente en Azure.

Defender for Cloud es una solución que ayuda a evaluar continuamente la seguridad de su entorno en la nube, proporcionando soluciones de evaluación de vulnerabilidades para máquinas virtuales, registros de contenedor y servidores de SQL. Además, incluye exámenes regulares y detallados que cubren el proceso, los datos y la infraestructura, y se pueden revisar y responder a través de la plataforma.

La seguridad en la nube es esencial, y Defender for Cloud ofrece directivas de seguridad adaptables que se ejecutan en grupos de administración, suscripciones y todo el inquilino. 
La plataforma también supervisa constantemente los nuevos recursos implementados en las cargas de trabajo y proporciona una lista prioritaria de recomendaciones para corregir cualquier configuración insegura. 
Las recomendaciones se agrupan en controles de seguridad y se les asigna una puntuación de seguridad para proporcionar una indicación visual del estado de la postura de seguridad y las acciones necesarias para mejorarla. Defender for Cloud es compatible con Azure Security Benchmark, un conjunto de directrices específico de Azure creado por Microsoft para cumplir con marcos de cumplimiento comunes.

Defender for Cloud ofrece alertas de seguridad y características avanzadas de protección contra amenazas para defender su entorno en la nube. Las alertas de seguridad incluyen detalles de los recursos afectados y sugerencias de corrección, y también se puede exportar. 

La protección contra amenazas avanzada proporciona características de protección para varios recursos, incluidas las máquinas virtuales, las bases de datos SQL y los contenedores, como la protección de los puertos de administración de las VM con acceso Just-in-Time y controles de aplicaciones adaptables. Además, Defender for Cloud utiliza el análisis de la cadena de eliminación de fusión para correlacionar automáticamente las alertas y comprender mejor el proceso de un ataque.

