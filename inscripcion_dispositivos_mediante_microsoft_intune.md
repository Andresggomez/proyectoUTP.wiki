# Inscripción de dispositivos mediante Microsoft Intune

En este módulo se introduce la administración de dispositivos a través de Intune. Se aprende cómo instalar y configurar Intune para administrar dispositivos Windows, Android e iOS. Se aborda el proceso de inscripción de dispositivos y se presentan consideraciones para facilitar este proceso. Finalmente, se proporciona una introducción a la comprobación del inventario de dispositivos en Intune mediante Graph API y Power BI.

### Objetivos: Después de este módulo, podrá hacer lo siguiente:

* Preparar Microsoft Intune para la inscripción de dispositivos.
* Configurar Microsoft Intune para la inscripción automática.
* Explicar cómo inscribir dispositivos Windows, Android e iOS en Intune.
* Explicar cuándo y cómo usar Intune Administrador de inscripción.
* Comprender cómo supervisar y realizar acciones remotas en dispositivos inscritos.

## Unidad 2: Administración de dispositivos móviles con Intune
En este módulo se aprende sobre la administración de dispositivos móviles con Intune. El acceso a la administración se realiza a través del centro de administración de Intune, el cual ofrece todas las funcionalidades necesarias, incluyendo la administración de usuarios y grupos. Además, el Portal de empresa de Intune está disponible como una aplicación web y como una aplicación para dispositivos móviles. 

El ciclo de vida de administración de dispositivos móviles consta de cuatro fases: Inscripción, Configuración, Protección y Retiro. Durante estas fases se llevan a cabo tareas como el registro de dispositivos, la configuración de políticas de seguridad, la supervisión de la conformidad de dispositivos y la eliminación de datos.

## Unidad 3: Habilitación de la administración de dispositivos móviles
La administración de dispositivos móviles (MDM) es esencial para proteger los recursos y los datos de la organización, y permite administrar dispositivos móviles como teléfonos inteligentes, tabletas, portátiles y equipos de escritorio. Para habilitar la inscripción de dispositivos móviles, es necesario establecer la entidad de MDM dentro de la configuración de Intune. 

Además, para administrar dispositivos iOS y macOS, se requiere un certificado push MDM de Apple que debe configurarse en Intune y generarse con una cuenta autorizada por la organización, nunca con un id. de Apple personal. Es importante destacar que la administración moderna se centra en una solución unificada para todos los dispositivos, por lo que el factor de forma de un dispositivo no debe ser determinante al decidir si administrar el dispositivo mediante MDM.

## Unidad 4: Explicación de las consideraciones para la inscripción de dispositivos
La inscripción de dispositivos es la forma preferida de administrar dispositivos Windows y otros sistemas operativos como los que se utilizan en los teléfonos y los equipos Mac. Hay varias formas de inscribir dispositivos Windows, entre ellas, el uso de la directiva de grupo para inscribir dispositivos en MDM, la configuración de la integración entre Azure AD y MDM, y la inscripción manual de dispositivos en MDM mediante una aplicación de Configuración, paquetes de aprovisionamiento o la aplicación Portal de empresa. 

Solo los dispositivos Windows pueden inscribirse automáticamente en MDM, mientras que los dispositivos de Android e iOS deben inscribirse manualmente mediante la aplicación Portal de empresa. Además, para la comunicación segura con MDM, los dispositivos de iPhone, iPad y macOS requieren un certificado de notificación de inserción de Apple (APN). La aplicación Portal de empresa está disponible de forma gratuita en la Google Play Store y la App Store de Apple. Intune admite varios dispositivos móviles y equipos, como Windows 10/11, PC en la nube Windows 10/11 en Windows 365, Windows RT 8.1 y 8.1, iOS/iPadOS 13.0 y superiores, macOS X 10.15 y superiores, y Android 6.0 y superiores. 

Los usuarios pueden instalar la aplicación Portal de empresa para inscribir y quitar dispositivos, instalar aplicaciones publicadas y acceder al soporte técnico de TI. Las restricciones de inscripción pueden incluir un número máximo de dispositivos que un usuario puede inscribir, la versión mínima y máxima del sistema operativo, y la restricción de inscripción de dispositivos personales. Además, puede configurar los términos y condiciones y las opciones de inscripción de dispositivos.

## Unidad 5: Administración de la directiva de inscripción corporativa
Intune es un servicio basado en la nube de Microsoft que permite a los administradores de TI administrar los dispositivos móviles y de escritorio de sus organizaciones. Para administrar los dispositivos con Intune, se recomienda agregar uno o varios nombres de dominio personalizados a su suscripción en lugar del nombre de dominio proporcionado por defecto.

Para agregar un dominio personalizado, inicie sesión en el Centro de administración de Microsoft 365 y seleccione Configurar > Dominios. A continuación, seleccione Agregar dominio, escriba el nombre de su dominio personalizado y siga las instrucciones para comprobar el dominio y crear el registro TXT en su proveedor de host DNS.

Una vez que se ha configurado Intune, los usuarios pueden inscribir sus dispositivos Windows iniciando sesión con su cuenta profesional o educativa. Los administradores pueden simplificar la inscripción mediante la habilitación de la inscripción automática, la configuración del registro CNAME o la habilitación de la inscripción masiva.

La inscripción automática permite a los usuarios inscribir sus dispositivos Windows en Intune, mientras que el registro CNAME es un tipo de registro DNS que redirige las solicitudes de inscripción a los servidores de Intune. Por último, la inscripción masiva permite a los administradores de TI crear perfiles de configuración para aplicar configuraciones y políticas específicas a dispositivos móviles.

## Unidad 6: Inscripción de dispositivos Windows en Intune
En resumen, la inscripción de dispositivos en Intune es importante para mejorar la seguridad y la administración de dispositivos en una organización. Una vez que un dispositivo está inscrito en Intune, puede recibir directivas y perfiles personalizados que satisfagan las necesidades específicas de la organización.

La inscripción de dispositivos personales en Intune puede ser especialmente útil para las organizaciones que permiten a los empleados usar sus propios dispositivos para fines laborales. Con Intune, se puede garantizar que estos dispositivos estén configurados y protegidos correctamente sin tomar el control total del dispositivo ni acceder a los datos personales.

Existen diferentes métodos para inscribir dispositivos Windows en Intune, como la adición de una cuenta profesional o educativa, la inscripción solo en MDM, la unión a Azure AD, la administración conjunta de Configuration Manager y la inscripción masiva. Cada método de inscripción tiene diferentes comportamientos y requisitos de configuración.

Por ejemplo, el método de inscripción de una cuenta profesional o educativa une el dispositivo a Azure AD y, si se tienen las licencias adecuadas, también inscribe el dispositivo en Intune. El método de inscripción solo en MDM solo inscribe el dispositivo en Intune y no lo une a Azure AD.

La unión a Azure AD se puede realizar durante la configuración rápida (OOBE) o mediante el uso de Autopilot en el modo de implementación controlada por el usuario o el modo autoimplementable. La administración conjunta de Configuration Manager permite administrar dispositivos Windows 10 y móviles mediante Intune y Configuration Manager.

En general, la inscripción de dispositivos Windows en Intune es una herramienta eficaz para la administración y la protección de los dispositivos, lo que permite a las organizaciones mantener el control sobre sus dispositivos y proteger sus datos.

## Unidad 7: Inscribir dispositivos Android en Intune
El artículo explica cómo inscribir dispositivos Android en Intune para permitir la administración de dispositivos personales para la empresa (BYOD). Primero, se deben cumplir los requisitos previos y asignar las licencias a los usuarios antes de descargar la aplicación Portal de empresa de Intune desde Google Play Store. Los usuarios deben seguir las instrucciones de inscripción que se les proporcionan en la aplicación Portal de empresa.

Además, la administración de Android Enterprise facilita la definición del ámbito de administración de un dispositivo específico, lo que es útil para equilibrar la información que administra el departamento de TI y la que administra el usuario o el propietario del dispositivo. Se proporcionan tres opciones para la administración de Android Enterprise: perfil de trabajo, dedicado y totalmente administrado. Para configurar Android Enterprise, es necesario conectar la cuenta de inquilino de Intune a la cuenta de Google Play administrada y configurar un perfil de inscripción en función del método de administración que se use.


## Unidad 8: Inscripción de dispositivos iOS en Intune
El texto anterior describe los diferentes métodos que se pueden utilizar para inscribir dispositivos iOS en Intune, dependiendo de si son dispositivos personales o propiedad de la empresa. Para dispositivos personales, los usuarios pueden descargar la aplicación Portal de empresa de Intune desde la App Store y seguir las instrucciones de inscripción. 

Para dispositivos de propiedad de la empresa, Intune admite diferentes métodos de inscripción, como el Programa de Inscripción de Dispositivos (DEP) de Apple, Apple School Manager, Apple Configurator y la inscripción directa de Apple Configurator. El uso de DEP permite la inscripción "de forma inalámbrica" de los dispositivos en la administración, sin la necesidad de una configuración manual. En general, el texto ofrece una guía detallada para la inscripción de dispositivos iOS en Intune.

## Unidad 9: Exploración del administrador de inscripciones de dispositivos
El Administrador de Inscripción de Dispositivos (DEM) es una cuenta de usuario especial de Microsoft Intune que permite la inscripción de hasta 1,000 dispositivos móviles. Esta cuenta es útil en escenarios donde los dispositivos se inscriben y preparan antes de entregárselos a los usuarios. Los usuarios deben existir en el Portal de Azure para agregarlos como administradores de inscripción de dispositivos, pero para lograr una seguridad óptima, el usuario DEM no debe ser también un administrador de Intune. 

Los dispositivos inscritos con una cuenta DEM no tienen acceso por usuario, lo que significa que el dispositivo no puede acceder a los datos de la empresa ni al correo electrónico. Los dispositivos inscritos también tienen ciertas limitaciones, como la imposibilidad de usar algunas opciones de configuración en dispositivos iOS, y un límite máximo de 10 dispositivos Android for Work por cada cuenta DEM. Sin embargo, los dispositivos pueden instalar aplicaciones de PCV si tienen licencias de dispositivo y no se necesita una licencia de dispositivo de Intune para usar DEM. En general, el DEM es una herramienta útil para las organizaciones que necesitan administrar un gran número de dispositivos móviles con una sola cuenta de usuario.

## Unidad 10: Supervisión de la inscripción de dispositivos
El resumen trata sobre la supervisión de la inscripción de dispositivos en Microsoft Intune. Como administrador de Intune, es importante asegurarse de que los dispositivos administrados proporcionen los recursos que necesitan los usuarios para hacer su trabajo y de proteger esos datos de posibles riesgos.

En la vista de dispositivos del Centro de administración de Microsoft Intune, se puede ver información detallada sobre los dispositivos individuales y lo que se puede hacer con ellos, como ver detalles de hardware, aplicaciones instaladas, estado de la directiva de cumplimiento, etc. También hay informes relacionados con el estado de los dispositivos, como errores de inscripción y inscripciones de usuario incompletas, que permiten actualizar los documentos de incorporación para ayudar a los usuarios a completar la inscripción.

Para dispositivos unidos al dominio pero no inscritos en Intune, se pueden ver en el Azure Portal en la sección de Dispositivos de Azure Active Directory. Además, la configuración del dispositivo permite definir qué usuarios pueden unir dispositivos a Azure AD y qué usuarios pueden registrar dispositivos personales, mientras que Enterprise State Roaming define qué grupos pueden sincronizar la configuración y los datos de las aplicaciones entre dispositivos.

Por último, los registros de auditoría registran todas las actividades que generaron cambios en Microsoft Intune y se pueden revisar para la mayoría de las cargas de trabajo de Intune, lo que incluye crear, actualizar, eliminar y asignar. Los registros de auditoría se pueden filtrar en función de varios criterios o se pueden recuperar hasta un año de eventos de auditoría mediante Graph API.


## Unidad 11: Administración remota de dispositivos
La administración remota de dispositivos permite a los administradores de TI controlar dispositivos desde una ubicación centralizada. El Centro de administración de Microsoft Intune permite a los usuarios ver información detallada sobre los dispositivos administrados, incluido el hardware y las aplicaciones instaladas, y realizar acciones remotas en el dispositivo, como retirar, borrar, bloquear o reiniciar un dispositivo. Los administradores también pueden usar el Centro de administración para examinar los dispositivos, actualizar la inteligencia de seguridad de Windows Defender y rotar las claves de BitLocker, entre otras acciones. Además, pueden supervisar la propiedad del dispositivo y la conformidad de los dispositivos. La administración remota de dispositivos es útil para mantener la seguridad y la eficiencia de los dispositivos en una organización.


Intune permite administrar fácilmente dispositivos Windows, Android e iOS mediante el centro de administración de Microsoft Intune. El Portal de empresa de Intune es accesible en varias plataformas y se usa para administrar automáticamente la inscripción de dispositivos y para acceder a las aplicaciones publicadas por los administradores. La administración de dispositivos móviles es un estándar del sector para administrar dispositivos móviles, como teléfonos inteligentes, tabletas, portátiles y equipos de escritorio, y se puede usar en lugar de métodos de administración más tradicionales, como directivas de grupo.

Intune admite varios dispositivos móviles y equipos, que se pueden restringir o permitir mediante la definición de dispositivos permitidos. Con el uso de la directiva de seguridad en Microsoft 365 o una directiva de acceso condicional en Intune, los administradores pueden restringir el acceso a los recursos y aplicaciones de la empresa solo a los usuarios que inscritos para Intune. Los dispositivos propiedad de la empresa de los usuarios se pueden configurar para la inscripción automática en Intune además de proporcionar a los usuarios la opción de inscribir sus dispositivos personales para administración de Intune (BYOD). La cuenta del administrador de inscripción de dispositivos proporciona una manera sencilla de preparar y configurar varios dispositivos inscritos a la vez.
