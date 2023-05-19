# Planear una transición a la administración moderna de puntos de conexión

## Introducción

Este módulo introductorio se enfoca en la administración moderna de dispositivos a través de Windows Autopilot y la administración conjunta. Explora los conceptos clave y las consideraciones principales para la transición a esta forma de administración. Windows Autopilot y la administración conjunta simplifican el aprovisionamiento y la gestión de dispositivos en la era digital. Se analizan los escenarios de uso, los beneficios de combinar estas tecnologías y los requisitos previos. Además, se brindan pautas para una transición exitosa y se capacita en la planificación de una estrategia de migración o aprovisionamiento eficiente utilizando estas herramientas poderosas.

### Objetivos: Después de completar este módulo, podrá

* Identificación de escenarios de uso de unión de Azure AD
* Identificación de cargas de trabajo de las que puede realizar la transición a Intune.
* Identificación de los requisitos previos para la administración conjunta.
* Identificación de las consideraciones para realizar la transición a la administración moderna.
* Planeamiento de una transición a la administración moderna mediante tecnologías existentes.
* Planeamiento de una transición a la administración moderna mediante Microsoft Intune.

## Unidad 2: Exploración del uso de la administración conjunta para realizar la transición a la administración moderna de puntos de conexión
El uso de la administración conjunta es una forma de facilitar la transición a la administración moderna de dispositivos. Muchas organizaciones todavía utilizan combinaciones de Windows Server Active Directory (AD) local y Configuration Manager para administrar sus dispositivos Windows. Con la característica de Administración conjunta de Microsoft, es posible simplificar esta transición.

Si se tiene un entorno de Active Directory local y se desea administrar conjuntamente los dispositivos unidos a un dominio, se puede lograr mediante la configuración de dispositivos unidos a Azure Active Directory (Azure AD) híbridos. Al migrar los dispositivos a Azure AD, se maximiza la productividad de los usuarios con un inicio de sesión único (SSO) en los recursos tanto de la nube como del entorno local. Al mismo tiempo, se puede proteger el acceso a los recursos locales y en la nube mediante el uso de acceso condicional, una función de Azure Active Directory que permite implementar decisiones automatizadas de control de acceso basadas en condiciones.

Intune ofrece una manera de establecer la configuración deseada sin exponer todos los ajustes posibles, lo que permite una administración más eficiente. Además, Intune permite aplicar una amplia configuración de privacidad, seguridad y administración de aplicaciones a través de herramientas más ligeras y eficientes. También permite dirigirse a dispositivos conectados a Internet para administrar directivas, lo que es especialmente útil para dispositivos en movimiento que no están unidos a un dominio local.

Una vez que la administración conjunta está configurada, es recomendable crear grupos piloto de usuarios y dispositivos para implementarla en fases. Comenzar con grupos de prueba pequeños, como los del departamento de TI, permite verificar su funcionamiento antes de expandir gradualmente la implementación al resto del entorno.

De esta manera, la administración conjunta proporciona una forma más sencilla y eficiente de realizar la transición a la administración moderna de dispositivos, aprovechando las ventajas de Azure AD, Intune y la implementación gradual mediante grupos piloto.


## Unidad 3: Examen de los requisitos previos para la administración conjunta
El texto proporciona un resumen de los requisitos previos para la administración conjunta de dispositivos en Active Directory. A continuación se presentan los puntos clave del texto:

Para habilitar la administración conjunta de dispositivos de Active Directory local, se deben configurar los dispositivos como dispositivos unidos a Azure AD híbrido.

Antes de habilitar dispositivos híbridos, es necesario asegurarse de que se cumplan los siguientes requisitos: tener Azure AD Connect actualizado y sincronizado con Azure AD, tener instalado y configurado MDM de Intune para la inscripción automática, tener Microsoft Endpoint Manager instalado y utilizar la versión 1709 de Windows 10 o una versión posterior en los dispositivos unidos a Active Directory.

Se recomienda habilitar la inscripción automática de Azure AD y controlar el registro automático de dispositivos mediante directivas de grupo (GPO) o Configuration Manager.

Se proporcionan instrucciones para controlar el registro de dispositivos de Windows a través de GPO.
Después de unir los dispositivos de Active Directory a Azure AD, se pueden realizar diversas acciones remotas de Intune, como restablecimiento de fábrica, borrado selectivo, eliminación de dispositivos, reinicio del dispositivo, comenzar de cero y transferir cargas de trabajo a Intune.

Antes de transferir cargas de trabajo a Intune, es importante asegurarse de que las cargas de trabajo estén configuradas e implementadas correctamente en Intune.

Se enumeran algunas de las cargas de trabajo que se pueden mover a Intune, como políticas de acceso a recursos, perfiles de correo electrónico, perfiles de Wi-Fi, políticas de Windows Update, protección de endpoint, configuración de dispositivos y aplicaciones seleccionadas para ejecutar de Microsoft 365.

Se recomienda priorizar y migrar primero las cargas de trabajo con configuraciones sencillas, alineándolas con la configuración de directiva de grupo existente.

En resumen, el texto proporciona una guía para preparar y configurar los dispositivos en Active Directory para la administración conjunta con Azure AD híbrido, utilizando Intune y Microsoft Endpoint Manager. También se mencionan las acciones remotas y las cargas de trabajo que se pueden mover a Intune.

**En la lista siguiente se muestran algunas de las cargas de trabajo que puede mover a Intune:**

**Directivas de acceso a recursos**

* Perfil de correo electrónico
* Perfil de Wi-Fi
* Perfil de VPN
* Perfil de certificado
* Directivas de Windows Update

**Endpoint Protection**

* Antivirus de Microsoft Defender
* Protección de aplicaciones de Microsoft Defender
* Firewall de Microsoft Defender
* SmartScreen de Microsoft Defender
* Cifrado de Windows
* Protección contra vulnerabilidades de seguridad de Microsoft Defender
* Control de aplicaciones de Windows Defender
* Microsoft Defender para punto de conexión
* Windows Information Protection
* Configuración de dispositivos

La configuración de dispositivos es básicamente la configuración que se realiza mediante la directiva de grupo.
Aplicaciones de selección para ejecutar de Microsoft 365

Cuando haya movido la carga de trabajo, la aplicación aparecerá en el Portal de empresa en el dispositivo.

## Unidad 4: Evaluación de las consideraciones de administración modernas
El texto proporciona una evaluación de las consideraciones de administración moderna en relación con los métodos de implementación del sistema operativo. A continuación se presentan los puntos clave del texto:

Los métodos de implementación modernos buscan eliminar la creación de imágenes y transformar el sistema operativo existente sin una nueva instalación de Windows.

* Estos métodos modernos son más rápidos, eficientes y utilizan menos recursos de red.
* Es necesario tener instalado Windows 11 en el dispositivo de destino para utilizar los métodos modernos.
* Para dispositivos que ejecutan Windows 7 u 8.1, se recomienda el método de actualización local.
* Los métodos tradicionales deben utilizarse para dispositivos que ejecutan otros sistemas operativos o ninguno.

* La implementación moderna de Windows 11 puede incluir acciones como la eliminación de software preinstalado, actualización a una edición de Windows 11, unión a AD DS o Azure AD, inscripción en una solución de MDM, restricción de la creación de la cuenta de administrador, asignación automática de dispositivos a grupos de configuración y personalización del contenido de OOBE específico de la organización.

* Se presentan consideraciones sobre la transición moderna, incluidas las herramientas como MDT, Administrador de configuración y Windows Autopilot, y sus capacidades en términos de creación de imágenes, restablecimiento del sistema operativo existente, instalación de aplicaciones, migración de datos de usuario, etc.

* La transición puede realizarse mediante la migración de tecnologías existentes y aprovechando las ventajas de cada configuración, o adoptando tecnologías modernas desde el principio.

* Aunque se prefieren los métodos modernos, hay situaciones en las que se requieren métodos tradicionales que utilizan imágenes, como problemas de arranque, implementación de aplicaciones complejas o manejo de errores de hardware.

* En resumen, el texto evalúa los métodos de implementación modernos y tradicionales en la administración de sistemas operativos, enfocándose en la implementación de Windows 11. Se destacan las ventajas y consideraciones de los métodos modernos, así como las situaciones en las que los métodos tradicionales son necesarios.

## Unidad 5: Evaluación de actualizaciones y migraciones en la transición moderna

El texto proporciona una evaluación de las actualizaciones y migraciones en la transición moderna de dispositivos. Aquí tienes un resumen de los puntos clave:

La migración de dispositivos en la transición moderna es similar a la implementación de un nuevo dispositivo. Se pueden utilizar métodos tradicionales o métodos modernos como Autopilot si el dispositivo de destino tiene Windows 11.
La principal diferencia es garantizar la seguridad de los datos y la configuración del usuario durante el proceso de migración.
Algunos escenarios comunes para la migración de usuarios incluyen la sustitución del dispositivo del usuario, la actualización de un dispositivo existente desde un sistema operativo anterior a Windows 11 y la necesidad de una instalación limpia.
Hay dos escenarios de migración: migración en paralelo (mismo equipo de origen y destino) y migración de barrido y carga (equipo de origen y destino diferentes).

La migración requiere una instalación limpia de Windows 11 y implica mover archivos y configuraciones desde una versión anterior del sistema operativo Windows.

Es importante tener en cuenta los riesgos de pérdida de datos en caso de problemas durante la migración, ya que no se puede revertir una migración.
La actualización local conserva el entorno y no requiere reinstalar aplicaciones ni transferir datos, mientras que la migración proporciona un entorno estándar y permite controlar lo que se migra.

Las actualizaciones locales se pueden realizar con Windows Autopilot, lo que facilita la implementación de la versión más reciente de Windows en dispositivos existentes.

La administración conjunta con herramientas como Microsoft Intune y Autopilot ofrece opciones para distribuir las cargas de trabajo entre Intune y Configuration Manager, y puede ser parte del recorrido hacia la administración moderna.
Es posible configurar grupos de Autopilot para probar las cargas de trabajo de administración conjunta y realizar pruebas de migración de dispositivos administrados por Configuration Manager a Intune.

En resumen, el texto evalúa las actualizaciones y migraciones en la transición moderna de dispositivos, destacando los escenarios de migración, las diferencias entre actualización local y migración, el uso de herramientas como Autopilot y la administración conjunta, y la importancia de garantizar la seguridad de los datos durante el proceso.

## Unidad 6: Migración de datos al realizar la transición moderna

La migración de datos durante la transición moderna se refiere al proceso de mover la configuración y los datos de un usuario a un nuevo dispositivo o entorno. Aquí se resumen algunos puntos clave relacionados con este proceso:

Sincronización del estado del usuario: A partir de Windows 10, los usuarios de Azure Active Directory (Azure AD) pueden sincronizar su configuración de usuario y datos de configuración de aplicaciones de forma segura en la nube mediante Enterprise State Roaming (ESR). ESR ofrece separación de datos corporativos y de consumidores, seguridad mejorada y capacidades de administración y supervisión mejoradas.

Migración del estado de usuario: Cuando la sincronización no es suficiente, se utiliza la herramienta de migración del estado de usuario (USMT) para migrar archivos y configuraciones de un dispositivo a otro en entornos de Windows. La migración del estado de usuario implica la captura de la configuración y los datos del equipo de origen, seguida de la restauración en el equipo de destino.

Migración del estado de usuario en el escenario de reemplazo y actualización del equipo: La migración del estado de usuario puede ocurrir en diferentes fases de la implementación, ya sea en un escenario de reemplazo (equipos de origen y destino diferentes) o en un escenario de actualización (equipos de origen y destino iguales).

Movimiento de carpetas conocidas: El uso de OneDrive y el movimiento de carpetas conocidas permiten a los usuarios almacenar y sincronizar datos entre la nube y los dispositivos que utilizan. La configuración del movimiento de carpetas conocidas se puede habilitar mediante Directiva de grupo, lo que permite proteger las carpetas de escritorio, imágenes y documentos.

Integración de USMT con Configuration Manager: Configuration Manager ofrece componentes de USMT que se pueden utilizar para migrar la configuración de un dispositivo a otro o conservarla en el mismo dispositivo durante un proceso de recompilación. Se pueden crear paquetes USMT personalizados y se utiliza la secuencia de tareas de Configuration Manager para habilitar la captura y el restablecimiento de datos.

Plantillas de USMT: Las plantillas de USMT son archivos XML que controlan los datos que se recopilan durante la migración. Estos archivos se pueden personalizar para especificar qué datos se deben recopilar y se hacen referencia a ellos en la secuencia de tareas de Configuration Manager.

En resumen, la migración de datos durante la transición moderna implica la sincronización, captura y restauración de la configuración y los datos del usuario en nuevos dispositivos o entornos. La sincronización a través de Azure AD y ESR, junto con el uso de herramientas como USMT y Configuration Manager, facilita este proceso de migración.

## Unidad 7: Migración de cargas de trabajo al realizar la transición moderna
La migración de cargas de trabajo durante la transición a la administración moderna implica tomar decisiones sobre cómo aprovechar Endpoint Manager y sus diferentes soluciones. No existe una única opción correcta para realizar esta transición, ya que las organizaciones deben evaluar qué solución se adapta mejor a sus necesidades específicas. Microsoft respalda completamente Endpoint Manager, que combina las funcionalidades de Intune y Configuration Manager.

Una opción es migrar la administración de clientes a Intune. Esto implica mover todos los dispositivos cliente desde versiones heredadas del sistema operativo y gestionarlos completamente a través de la administración basada en la nube. Al eliminar la infraestructura local de Configuration Manager, se simplifican los esfuerzos de administración, especialmente para organizaciones más pequeñas. Este enfoque puede ser adecuado si las funcionalidades de configuración del sistema operativo proporcionadas por Autopilot cumplen con los requisitos de implementación, las aplicaciones son modernas y relativamente simples, no hay muchas aplicaciones heredadas y la implementación de la administración de configuración actual es sencilla. Los requisitos de administración del servidor pueden cumplirse con otras herramientas como Windows Admin Center.

Sin embargo, las organizaciones más grandes pueden optar por seguir utilizando Configuration Manager y aprovechar la administración conjunta de Endpoint Manager. Esto se debe a que estas organizaciones suelen tener una infraestructura más compleja, sistemas y aplicaciones heredados o requisitos para los que Configuration Manager está mejor preparado. Además, si una organización ha invertido mucho tiempo en la configuración existente de Configuration Manager, migrar completamente a Intune sería un esfuerzo significativo. En este caso, no se deben migrar las cargas de trabajo arbitrariamente, a menos que haya un claro beneficio al hacerlo.

Sin embargo, hay algunas cargas de trabajo en las que migrar puede ofrecer un claro beneficio. Por ejemplo, la implementación del sistema operativo a través de la administración de imágenes puede ser tediosa y lenta. Al adoptar Autopilot, que viene con la mayoría de los dispositivos nuevos con Windows 10 o Windows 11, las organizaciones pueden obtener beneficios inmediatos al reemplazar la implementación de imágenes. Las nuevas aplicaciones y aplicaciones como Office se pueden implementar fácilmente mediante Intune, mientras que las aplicaciones existentes y complejas pueden seguir gestionándose con Configuration Manager. La consola de administración de Endpoint Manager permite unificar la gestión del dispositivo y brinda la opción de elegir la tecnología subyacente para la entrega de las cargas de trabajo.






