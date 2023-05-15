# Administración de Microsoft Defender para punto de conexión

## Introducción
Microsoft Defender para punto de conexión, antes conocido como Windows Defender Advanced Threat Protection, es un servicio basado en la nube que ayuda a las organizaciones a identificar, investigar y responder a amenazas cibernéticas avanzadas. Ofrece detección de ataques basada en el comportamiento, una escala de tiempo forense completa y una base de conocimientos de inteligencia sobre amenazas actualizada. Esta solución ayuda a combatir las amenazas cibernéticas en constante evolución y mejorar la seguridad.

### Objetivos : Después de este módulo, podrá hacer lo siguiente

* Describir Microsoft Defender para punto de conexión.
* Describir las funcionalidades clave de Microsoft Defender para punto de conexión.
* Describir Protección de aplicaciones de Microsoft Defender.
* Describir Protección contra vulnerabilidades de seguridad de Microsoft Defender.
* Describir Protección del sistema de Windows Defender.

## Unidad 2: Exploración de Microsoft Defender para punto de conexión
Microsoft Defender para punto de conexión es una plataforma diseñada para ayudar a las redes empresariales a prevenir, detectar, investigar y responder a amenazas avanzadas. A diferencia de Microsoft Defender, que está presente en todos los equipos Windows y se administra mediante directiva de grupo o Intune, Microsoft Defender para punto de conexión es una plataforma independiente que permite a los administradores mejorar la seguridad y tener un control centralizado sobre los recursos locales y en la nube.

Microsoft Defender para punto de conexión puede integrarse con diversas herramientas, como Microsoft 365, Cloud App Security, Azure ATP e Intune, y utiliza una combinación de tecnologías integradas en Windows y el servicio en la nube de Microsoft. Esto incluye sensores de comportamiento en los puntos de conexión que recopilan datos y los envían a la instancia en la nube del servicio. A través del análisis de seguridad en la nube y la inteligencia de amenazas, se convierten en detecciones y respuestas recomendadas a amenazas avanzadas.

Estas tecnologías permiten una supervisión proactiva de las máquinas, servidores y red del cliente, así como la realización de investigaciones automatizadas sobre incidentes conocidos. La consola principal para administrar Microsoft Defender para punto de conexión es el Centro de seguridad de Microsoft 365, donde los equipos de seguridad pueden ver, ordenar y clasificar las alertas, buscar información sobre indicadores observados y ajustar la configuración del servicio.

En resumen, Microsoft Defender para punto de conexión es una plataforma avanzada que ayuda a las organizaciones a protegerse contra amenazas cibernéticas y mantener un control de seguridad centralizado. Utiliza tecnologías integradas en Windows y la nube de Microsoft, y su consola principal es el Centro de seguridad de Microsoft 365.

## Unidad 3: Examen de las funcionalidades clave de Microsoft Defender para punto de conexión
funcionalidades clave de Microsoft Defender para punto de conexión:

**Reducción de la superficie expuesta a ataques:**

* Aislamiento basado en hardware: protege el sistema y valida su integridad.
* Control de aplicaciones: establece un modelo en el que las aplicaciones deben ganar confianza para ejecutarse.
* Protección contra vulnerabilidades de seguridad: aplica técnicas de mitigación de vulnerabilidades.
* Protección de red: amplía la protección contra malware e ingeniería social en el tráfico de red.
* Acceso controlado a carpetas: protege los archivos en carpetas clave de cambios no autorizados.
* Reducción de la superficie expuesta a ataques: reduce la superficie expuesta a ataques de aplicaciones con reglas inteligentes.
* Firewall de red: proporciona filtrado de tráfico de red bidireccional basado en host.

**Protección de próxima generación:**

* Protección en la nube: detección y bloqueo casi instantáneos de amenazas nuevas y emergentes.
* Examen siempre activo: supervisión avanzada del comportamiento de archivos y procesos.
* Actualizaciones de protección dedicadas: basadas en el aprendizaje automático y análisis de macrodatos.

**Detección de puntos de conexión y respuesta:**
* Detección anticipada de amenazas: permite a los analistas de seguridad priorizar las alertas y tomar medidas de respuesta.
* Recopilación de cibertelemetría de comportamiento: almacena información sobre actividades del sistema y del usuario.
* Investigación y corrección automáticas: reduce el volumen de alertas mediante investigaciones automatizadas.

**Puntuación segura:**

* Evaluación dinámica del estado de seguridad de la red y recomendaciones para mejorarla.
* Puntuación de seguridad de Microsoft: refleja la suma de los controles de seguridad y permite un análisis más exhaustivo.

**Búsqueda avanzada:**
* Permite buscar posibles amenazas en toda la organización mediante una herramienta de búsqueda y consulta.
* Creación de reglas de detección personalizadas y exposición de alertas en el Centro de seguridad de Microsoft 365.

**Administración y API:**

* Integración en flujos de trabajo existentes y soporte para distintas herramientas de administración.
* Control de acceso basado en rol (RBAC) para definir qué pueden ver y hacer los usuarios en el portal.
* Estas funcionalidades de Microsoft Defender para punto de conexión trabajan juntas para proporcionar una defensa integral contra amenazas avanzadas y ayudar a los administradores a proteger los dispositivos y redes de sus organizaciones.

## Unidad 4: Exploración del Control de aplicaciones y Device Guard de Microsoft Defender
El Control de aplicaciones y Device Guard de Microsoft Defender proporcionan una capa adicional de protección contra amenazas desconocidas. El Control de aplicaciones se aleja del modelo tradicional de confianza de aplicaciones y establece que las aplicaciones deben ganar confianza para ejecutarse. Examina los ejecutables del sistema y los firma mediante firmas de código de editores de software, bloqueando la ejecución de aquellos que no estén firmados correctamente. Es ideal para dispositivos de punto de servicio y escritorios basados en servidor.

Device Guard combina las características del Control de aplicaciones con el uso del hipervisor de Hyper-V para proteger los procesos del modo kernel de Windows de la ejecución de código malintencionado. Requiere controladores y hardware compatibles para habilitar la integridad de código protegida por hipervisor (HVCI).

Estas soluciones proporcionan una defensa adicional ante el creciente número de archivos malintencionados nuevos, ya que los métodos tradicionales como las soluciones antivirus basadas en firmas son insuficientes contra amenazas desconocidas.

## Unidad 5: Exploración de Protección de aplicaciones de Microsoft Defender
La Protección de aplicaciones de Microsoft Defender está diseñada para prevenir ataques antiguos y de reciente aparición, manteniendo la productividad de los empleados. Utilizando un enfoque de aislamiento de hardware único, tiene como objetivo invalidar los métodos de ataque obsoletos al representarlos.

Esta solución está diseñada para Windows y Microsoft Edge y ayuda a aislar los sitios no confiables definidos por la empresa, protegiendo a la organización mientras los empleados navegan por Internet. El administrador de la empresa define qué sitios web, recursos en la nube y redes internas se consideran confiables. Todo lo que no esté en la lista se considera no confiable.

Cuando un empleado accede a un sitio no confiable a través de Microsoft Edge o Internet Explorer, Microsoft Edge abre el sitio en un contenedor aislado habilitado para Hyper-V, que es independiente del sistema operativo principal. Este aislamiento del contenedor significa que si el sitio resulta ser malintencionado, el equipo principal está protegido y el atacante no puede acceder a los datos empresariales. Además, el contenedor aislado mantiene el anonimato, evitando el acceso a las credenciales empresariales de los empleados.

La Protección de aplicaciones se puede utilizar en diferentes tipos de dispositivos, como escritorios empresariales, portátiles móviles empresariales, portátiles móviles de propiedad personal (BYOD) y dispositivos personales. La configuración y administración de la Protección de aplicaciones se realiza a través del Panel de control o mediante herramientas como Endpoint Configuration Manager o Microsoft Intune, dependiendo del entorno y el tipo de dispositivo.

Para habilitar la Protección de aplicaciones en Microsoft Edge, se deben seguir algunos pasos, como abrir el Panel de control, seleccionar Programas y activar la opción de Protección de aplicaciones de Microsoft Defender. Después de reiniciar el equipo, se puede iniciar una sesión de Microsoft Edge con Protección de aplicaciones seleccionando la opción correspondiente.

Además, es posible configurar las características de la Protección de aplicaciones mediante Microsoft Intune, creando un perfil de configuración de dispositivo que se aplica a los sistemas operativos Windows 10 y versiones posteriores. Esto permite configurar la Protección de aplicaciones no solo para Microsoft Edge, sino también para otras aplicaciones de Office.

En resumen, la Protección de aplicaciones de Microsoft Defender ayuda a prevenir ataques a través del aislamiento de sitios no confiables en un contenedor aislado, protegiendo así los datos empresariales y garantizando la productividad de los empleados.


## Unidad 6: Examen de Protección contra vulnerabilidades de seguridad de Microsoft Defender

La Protección contra vulnerabilidades de seguridad de Microsoft Defender es un conjunto de funcionalidades diseñado para administrar y reducir la superficie expuesta a ataques de las aplicaciones utilizadas por los empleados en entornos de Windows.

Las características principales de la Protección contra vulnerabilidades de seguridad de Microsoft Defender son las siguientes:

Protección contra vulnerabilidades de seguridad: Aplica técnicas de mitigación de vulnerabilidades a nivel individual y global en todas las aplicaciones utilizadas por la organización. Esta función es compatible tanto con soluciones antivirus de terceros como con el Antivirus de Microsoft Defender. Para habilitarla, se deben seguir los pasos correspondientes en la configuración del sistema.

Reglas de reducción de la superficie expuesta a ataques: Permite reducir la superficie expuesta a ataques de las aplicaciones mediante reglas inteligentes que detienen los vectores utilizados por el malware basado en Office, scripts y correo electrónico. Esta característica requiere el uso del Antivirus de Microsoft Defender y se puede habilitar mediante directivas de grupo, claves del Registro o administración de dispositivos móviles.

Protección de red: Amplía la protección proporcionada por SmartScreen de Microsoft Defender en Microsoft Edge para abordar el tráfico de red y la conectividad en los dispositivos de la organización. Esta función también requiere el uso del Antivirus de Microsoft Defender y se puede habilitar mediante directivas de grupo.

Acceso controlado a carpetas: Protege los archivos en carpetas clave del sistema contra cambios realizados por aplicaciones maliciosas y sospechosas, incluyendo el malware de ransomware. También se pueden bloquear sectores de disco. Esta función requiere que el Antivirus de Microsoft Defender esté activo y se puede habilitar mediante directivas de grupo.

Además de estas características principales, existen otras funcionalidades adicionales, como el modo de auditoría, que proporciona registros de eventos básicos para evaluar el impacto de la Protección contra vulnerabilidades de seguridad, y la posibilidad de administrar e informar sobre Microsoft Defender EG a través de la aplicación Seguridad de Windows.

En resumen, la Protección contra vulnerabilidades de seguridad de Microsoft Defender ofrece un conjunto de funcionalidades para administrar y reducir la superficie expuesta a ataques de las aplicaciones utilizadas en entornos de Windows, proporcionando así una capa adicional de seguridad para proteger los sistemas y los datos de la organización.

## Unidad 7: Exploración de Protección del sistema de Windows Defender

La Protección del sistema de Windows Defender es un mecanismo utilizado por Windows para aislar y proteger los recursos críticos del sistema, como la autenticación, los tokens de inicio de sesión único y la plataforma segura virtual. Proporciona una serie de inversiones en seguridad diseñadas para proteger la integridad del sistema durante el arranque, después de la ejecución y mediante la validación remota de la integridad de la plataforma.

Durante el arranque del sistema, la Protección del sistema de Windows Defender garantiza que solo los archivos y controladores seguros y debidamente firmados se inicien en el dispositivo. También examina los controladores de terceros para asegurarse de que no representan una amenaza antes de que se complete el proceso de arranque.

Después de la ejecución del sistema, la Protección del sistema de Windows Defender utiliza la seguridad basada en virtualización para aislar los servicios y datos confidenciales del sistema en un contenedor seguro. Esto proporciona un límite de seguridad basado en hardware que ayuda a proteger y mantener la integridad de los servicios críticos del sistema.

Además, la Protección del sistema de Windows Defender realiza mediciones de integridad utilizando el TPM 2.0 del dispositivo al arrancar Windows. Estas mediciones se utilizan para determinar la integridad del firmware, la configuración del hardware y otros componentes relacionados con el arranque. Estas mediciones pueden ser selladas y firmadas por la Protección del sistema de Windows Defender y luego utilizadas para el análisis remoto de la integridad del dispositivo.

En resumen, la Protección del sistema de Windows Defender es una característica de Windows que ayuda a proteger y mantener la integridad del sistema operativo utilizando contenedores, verificaciones de firma y análisis remoto de la integridad de la plataforma. Esto ayuda a proteger los recursos críticos del sistema y proporciona una capa adicional de seguridad contra ataques maliciosos.

