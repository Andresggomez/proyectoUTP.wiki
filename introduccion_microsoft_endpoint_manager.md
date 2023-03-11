# Introducción a Microsoft Endpoint Manager

## Introducción

Microsoft Endpoint Manager es la infraestructura estratégica para administrar y proteger los dispositivos, aplicaciones y datos de su organización. Además, Microsoft Endpoint Manager permite garantizar que los usuarios finales tengan la mejor experiencia en cuanto a productividad. En este módulo se ayuda a explicar los puntos de conexión que necesita proteger, así como los productos y servicios que engloba Microsoft Endpoint Manager.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Obtener información acerca de qué son los puntos de conexión y qué puede hacer Microsoft Endpoint Manager por usted y su organización.
* Obtener información sobre los diferentes productos, servicios y capacidades que engloba Microsoft Endpoint Manager.
***

## Unidad 2
### ¿Qué es el Administrador de puntos de conexión de Microsoft?
El Administrador de puntos de conexión de Microsoft es una plataforma integrada de administración que permite proteger y supervisar todos los puntos de conexión de una organización, incluyendo dispositivos móviles, equipos de escritorio, servidores, dispositivos insertados y aplicaciones. Al utilizar Microsoft Endpoint Manager se logran varios objetivos, como proteger los datos de la organización, garantizar el uso adecuado de las credenciales, salvaguardar dispositivos y aplicaciones, ofrecer una buena experiencia a los nuevos miembros, aplicar reglas de seguridad, configurar y proteger los dispositivos, y asegurar que los servicios corporativos están disponibles en todos los dispositivos utilizados por los usuarios finales. 

La consola de Microsoft Endpoint Manager integra Microsoft Intune, Microsoft Endpoint Configuration Manager, Análisis de escritorio y Windows Autopilot para mantener protegidos los dispositivos, las aplicaciones y los datos en la nube y locales. Si una organización ya utiliza Microsoft Intune o Microsoft Endpoint Configuration Manager, ya dispone de Microsoft Endpoint Manager, ya que estos servicios son ahora un sistema de administración integrado.

***
Acción | Descripción
-- | --
Proteger los datos | Garantiza la seguridad de los datos a los que acceden los usuarios de la organización.
Credenciales adecuadas | Asegura que la organización utiliza las credenciales adecuadas para acceder a los datos de la empresa y compartirlos.
Salvaguardar dispositivos y aplicaciones | Protege los dispositivos y aplicaciones que acceden a los recursos de la organización.
Buena experiencia de incorporación | Cerciora que los nuevos miembros de la organización tienen una experiencia de incorporación muy buena.
Aplicación de reglas de seguridad | Confirma que las reglas de seguridad se aplican en función de los requisitos de la organización.
Configuración y protección de dispositivos | Verifica que todos los miembros de la organización tienen un dispositivo configurado y protegido.
Disponibilidad de servicios corporativos | Asegura que todos los servicios corporativos están fácilmente disponibles para los usuarios finales en todos los dispositivos que usan.
Mejor experiencia de usuario | Cerciora que los usuarios finales obtienen la mejor experiencia posible en función de la compatibilidad de primera clase con todos los productos que necesitan usar.
***

## Unidad 3 
### Descripción de Microsoft Intune
Microsoft Intune es una herramienta de administración de dispositivos y aplicaciones que forma parte de Microsoft Endpoint Manager. Es una solución en la nube que ofrece la administración de dispositivos móviles (MDM), la administración de aplicaciones móviles (MAM) y la administración de equipos en la nube para la organización.

Intune permite proteger la organización controlando las características y parámetros de configuración en dispositivos Android, Android Enterprise, iOS/iPadOS, macOS y Windows 10/11. También se integra con Azure Active Directory (Azure AD) para la identidad y el control de acceso, y con Azure Information Protection y otros productos para la protección frente a amenazas avanzadas para la protección de datos.

Al utilizar Intune junto con Microsoft 365, los empleados pueden ser productivos en todos sus dispositivos sin comprometer la información de la organización. Si se tiene una infraestructura local, como Exchange o Active Directory, se pueden utilizar conectores de Intune para conectarse a servicios externos.

En resumen, Microsoft Intune es una solución completa para la administración de dispositivos móviles y de equipos en la nube, con una gran integración con otras soluciones de seguridad de Microsoft. Además, al formar parte del conjunto Enterprise Mobility + Security (EMS) de Microsoft, se asegura una protección completa para la organización.
***

## Unidad 4
### Descripción de Microsoft Endpoint Configuration Manager
Microsoft Endpoint Configuration Manager es una solución líder en el mercado para la administración de equipos, ya sea en redes locales o en internet. Es utilizado para administrar servidores, escritorios y dispositivos portátiles. Para una integración completa con la nube de Microsoft 365, se debe asociar la implementación de Configuration Manager a la nube. Con esta integración, se puede utilizar junto a Intune, Azure AD, ATP de Microsoft Defender y otros servicios en la nube. 

Configuration Manager permite la implementación de aplicaciones, actualizaciones de software y sistemas operativos, además de configurar sitios y clientes. También es posible ejecutar y supervisar tareas de administración. Esta solución es compatible con versiones de Windows y macOS, y puede administrar dispositivos virtuales en entornos como Hyper-V y Virtual Machines (VM) en Azure. Si se ejecuta un servidor como una máquina virtual en Azure, se puede instalar el cliente de Configuration Manager en ese dispositivo.
***

## Unidad 5
### Más información sobre Asociación a la nube
En resumen, la asociación a la nube permite usar Microsoft Intune y Microsoft Endpoint Configuration Manager desde Microsoft Endpoint Manager. La asociación del inquilino es el primer paso, que registra el inquilino de Intune en su implementación de Configuration Manager, lo que permite tomar medidas desde Microsoft Endpoint Manager. 

La administración conjunta es el segundo paso, que administra simultáneamente dispositivos Windows 10/11 mediante Configuration Manager y Microsoft Intune. Esto combina su inversión de Configuration Manager y Active Directory local existente con la nube mediante Intune, Azure AD y otros servicios en la nube de Microsoft 365. Hay dos caminos principales para lograr la administración conjunta, que son clientes de Configuration Manager existentes y nuevos dispositivos basados en Internet. 

Al inscribir los clientes de Configuration Manager en la administración conjunta, se obtiene acceso condicional con cumplimiento de dispositivos, acciones remotas basadas en Intune, visibilidad centralizada del estado del dispositivo, vínculo de usuarios, dispositivos y aplicaciones con Azure Active Directory (Azure AD) y aprovisionamiento moderno con Windows Autopilot.
***

## Unidad 6
### Descripción de Análisis de escritorio
El Análisis de escritorio es un servicio de la nube que se integra con Configuration Manager para ayudar a actualizar dispositivos. Proporciona información detallada sobre las aplicaciones y dispositivos de la organización, identifica incidencias de compatibilidad con las actualizaciones de Windows 10/11, sugiere mitigaciones y crea grupos piloto que representan todo el estado de la aplicación y el controlador en un conjunto mínimo de dispositivos. Con Análisis de escritorio y Configuration Manager, es posible crear un inventario de aplicaciones, evaluar la compatibilidad de aplicaciones, identificar incidencias de compatibilidad y recibir sugerencias de mitigación, crear grupos piloto y desplegar Windows 10/11 en dispositivos piloto y administrados por producción.
***

## Unidad 7
### Más información sobre Análisis de puntos de conexión
El Análisis de puntos de conexión es una herramienta que busca mejorar la productividad de los usuarios y reducir los costos de soporte técnico al proporcionar información sobre el funcionamiento de la organización y la calidad de la experiencia entregada a los usuarios finales. Con esta herramienta, es posible identificar problemas de configuración o hardware que puedan ralentizar los dispositivos, recibir recomendaciones para corregirlos y realizar cambios de manera proactiva sin interrumpir a los usuarios ni generar solicitudes de soporte técnico. Además, forma parte de la Puntuación de productividad de Microsoft, la cual proporciona información y recomendaciones para mejorar la experiencia tecnológica global y la productividad de la organización.
***

## Unidad 8
### Descripción de Windows Autopilot
Windows Autopilot simplifica el proceso de inscripción de dispositivos en Intune, permitiendo a los empleados configurar dispositivos nuevos para la empresa con solo unos clics. También se puede utilizar para restablecer, reasignar y recuperar dispositivos. 

Al aprovechar los servicios basados en la nube, se pueden unir automáticamente dispositivos a Azure AD, inscribir automáticamente dispositivos en servicios MDM, como Microsoft Intune, restringir derechos en el equipo, asignar dispositivos automáticamente a grupos de configuración y personalizar el contenido de la Configuración rápida (OOBE) para que sea específico de la organización. 

Windows Autopilot reduce el tiempo que TI dedica a implementar, administrar y retirar dispositivos, reduce la infraestructura necesaria para mantener los dispositivos y maximiza la facilidad de uso para todos los tipos de usuarios finales. Desde la perspectiva del usuario, solo se necesitan algunas operaciones sencillas para que el dispositivo esté listo para usarse, y todo lo demás está automatizado.
***


## ¿Como puedo relacionar Azure endpoint con la defensa en profundidad, que detalles faltarían para abarcar cada aspecto de la defensa en profundidad?

> Azure Endpoint Manager puede ser utilizado como una capa adicional en la estrategia de defensa en profundidad de una organización. A través de sus funciones de administración y protección de los puntos de conexión, Endpoint Manager puede ayudar a garantizar que los dispositivos y aplicaciones de la organización estén protegidos contra amenazas de seguridad.

Sin embargo, para lograr una defensa en profundidad completa, se necesitan múltiples capas de protección en diferentes niveles de la infraestructura. Algunas capas que podrían faltar al utilizar solo Endpoint Manager incluyen:

**Seguridad de la red:** Endpoint Manager no proporciona protección a nivel de red, por lo que se necesitarán medidas adicionales, como cortafuegos y detección de intrusiones, para proteger la red de la organización.

**Protección contra amenazas avanzadas:** Endpoint Manager proporciona una sólida protección contra amenazas comunes, pero puede ser necesario utilizar soluciones adicionales para protegerse contra amenazas avanzadas, como el malware sofisticado y los ataques de día cero.

**Protección de datos:** Endpoint Manager puede proteger los datos a nivel de dispositivo, pero se necesitan medidas adicionales, como el cifrado de datos y la gestión de derechos de información, para proteger los datos de la organización a nivel de archivo y de sistema.

**Cumplimiento regulatorio:** Endpoint Manager puede ayudar a garantizar el cumplimiento de algunas normas de seguridad, pero se necesitarán medidas adicionales para cumplir con regulaciones específicas de la industria.

Por lo tanto, al utilizar Azure Endpoint Manager como una capa de protección adicional en la estrategia de defensa en profundidad de una organización, se deben tener en cuenta estas capas adicionales y complementar Endpoint Manager con soluciones adicionales en caso de ser necesario.

## ¿Que capas adicionales quedan sin protección de la defensa en profundidad solo usando Azure endpoint y como podría solucionar cada aspecto de cada nivel de la defensa en profundidad?

> Es importante destacar que la defensa en profundidad es un enfoque que utiliza múltiples capas de seguridad para proteger los sistemas y datos de una organización. Si bien Azure Endpoint proporciona una capa importante de protección, existen otras capas adicionales que no estarían completamente protegidas solo con su implementación.

### Algunas capas adicionales que podrían quedar sin protección si se utiliza solo Azure Endpoint incluyen:

**Capa de protección de red:** Azure Endpoint se centra en la protección de los endpoints, pero no ofrece una protección completa de la red. Para proteger completamente la red, se pueden implementar firewalls y gateways de seguridad de red, así como soluciones de prevención de intrusiones y detección de amenazas.

**Capa de protección de la aplicación:** Azure Endpoint no ofrece una protección completa de las aplicaciones. Es necesario utilizar herramientas de seguridad de aplicaciones, como firewalls de aplicaciones web y soluciones de detección de vulnerabilidades, para proteger las aplicaciones.

**Capa de protección de la identidad:** Azure Endpoint no ofrece una protección completa de la identidad. Para proteger completamente la identidad, se deben implementar medidas de autenticación y autorización, como la autenticación multifactor y la gestión de accesos y privilegios.

**Para abordar estas capas adicionales de seguridad, se pueden implementar soluciones adicionales en Azure o utilizar herramientas de seguridad de terceros para mejorar la protección. Algunas soluciones adicionales de Azure que pueden ayudar a proteger estas capas incluyen:**

**Azure Firewall:** una solución de firewall de red que puede proteger la red de una organización y limitar el tráfico no autorizado.

**Azure Application Gateway:** una solución que proporciona protección de nivel de aplicación y equilibrio de carga para aplicaciones web.

**Azure Active Directory:** una solución de gestión de identidades y accesos que puede ayudar a proteger la identidad de los usuarios y restringir el acceso a los recursos.

En resumen, aunque Azure Endpoint proporciona una capa importante de protección, se deben implementar múltiples capas de seguridad para garantizar una defensa en profundidad completa. Es importante evaluar los riesgos y necesidades de seguridad específicos de cada organización para determinar qué soluciones adicionales son necesarias para proteger completamente los sistemas y datos.
***

## ¿Que aspectos del modelo de confianza cero se soluciona con Azure endpoint ?
> Azure Endpoint ofrece soluciones que se alinean con el modelo de confianza cero, también conocido como Zero Trust. Este modelo se basa en la idea de que no se debe confiar en nada y, por lo tanto, se debe verificar todo.

**Algunos de los aspectos del modelo de confianza cero que se solucionan con Azure Endpoint son:**

**Autenticación:** Con Azure Endpoint, se puede verificar la identidad de cada usuario y dispositivo que intenta acceder a los recursos de la organización. Esto se logra mediante la autenticación multifactor y otras medidas de seguridad.

**Autorización:** Azure Endpoint utiliza políticas de acceso granulares para permitir que los usuarios y dispositivos solo accedan a los recursos que necesitan para hacer su trabajo.

**Control de acceso:** Con Azure Endpoint, se pueden establecer controles de acceso basados en el contexto y la identidad del usuario y del dispositivo. Esto ayuda a garantizar que solo se permita el acceso a los recursos a usuarios y dispositivos de confianza.

**Visibilidad:** Azure Endpoint proporciona visibilidad completa de todos los dispositivos y usuarios que intentan acceder a los recursos de la organización. Esto permite a los administradores detectar y responder rápidamente a cualquier actividad sospechosa.

**Análisis de comportamiento:** Con Azure Endpoint, se pueden aplicar técnicas de análisis de comportamiento para detectar patrones de actividad inusuales que puedan indicar una amenaza. Esto ayuda a proteger los recursos de la organización contra ataques cibernéticos.

En resumen, Azure Endpoint ayuda a implementar un modelo de confianza cero al proporcionar una protección avanzada contra amenazas cibernéticas y una mayor visibilidad y control sobre el acceso a los recursos de la organización.

***

## ¿Se puede satisfacer completamente con Azure endpoint el modelo de confianza cero, y como lograrlo con las diferentes herramienta?

> Azure Endpoint no puede satisfacer completamente el modelo de confianza cero por sí solo, ya que la implementación de un modelo de confianza cero implica una variedad de medidas de seguridad y herramientas para proteger los recursos de una organización. Sin embargo, Azure Endpoint proporciona varias herramientas y soluciones que pueden ayudar a implementar algunos de los aspectos clave del modelo de confianza cero. A continuación, se presenta una tabla resumen con los temas y las soluciones de Azure Endpoint relacionados con el modelo de confianza cero:

***
Tema | Solución de Azure Endpoint
-- | --
Autenticación y autorización | Azure Active Directory, Azure AD Identity Protection
Control de acceso | Azure AD Conditional Access
Seguridad del dispositivo | Microsoft Endpoint Manager, Microsoft Defender for Endpoint
Gestión de identidades y accesos | Azure AD Privileged Identity Management
Seguridad de la red | Azure Firewall, Azure Virtual Network
Visibilidad y monitorización | Azure Security Center, Azure Monitor
***

Es importante destacar que cada organización debe evaluar sus necesidades de seguridad únicas y determinar qué herramientas y soluciones son necesarias para implementar un modelo de confianza cero efectivo. Azure Endpoint puede ser un componente importante de la estrategia general de seguridad de una organización, pero es solo una pieza del rompecabezas.

***

## ¿Que aspectos de modelo de confianza cero no se satisfacen con una herramienta como Azure endpoint?
> Aunque Azure Endpoint es una herramienta poderosa de seguridad que ofrece varias características para implementar un modelo de confianza cero, aún existen algunos aspectos que no se satisfacen por completo. A continuación se presentan algunos de estos aspectos y posibles soluciones:

**Identidad verificada:** Un modelo de confianza cero requiere que la identidad del usuario se verifique antes de que se le otorgue acceso a los recursos. Aunque Azure Endpoint puede ayudar a autenticar a los usuarios, no garantiza que su identidad sea verificada de manera efectiva. Una posible solución podría ser implementar la autenticación multifactor (MFA) para agregar una capa adicional de seguridad al proceso de autenticación.

**Acceso granular:** Para implementar un modelo de confianza cero, es importante otorgar acceso granular a los usuarios a los recursos en función de sus necesidades comerciales. Aunque Azure Endpoint ofrece algunas funciones de control de acceso, como la asignación de roles, no es tan flexible como algunas soluciones dedicadas de control de acceso. Una posible solución podría ser complementar Azure Endpoint con una herramienta dedicada de control de acceso.

**Seguridad de extremo a extremo:** Un modelo de confianza cero debe asegurar que los datos estén seguros en todo momento, desde el dispositivo del usuario hasta el recurso al que se está accediendo. Azure Endpoint solo ofrece seguridad en el extremo del servidor, lo que significa que la seguridad del dispositivo del usuario no está cubierta. Una posible solución podría ser complementar Azure Endpoint con una herramienta dedicada de seguridad de dispositivos de usuario.

**Monitoreo continuo:** Un modelo de confianza cero requiere monitoreo continuo para detectar y responder a cualquier actividad sospechosa en tiempo real. Aunque Azure Endpoint ofrece algunos servicios de monitoreo, puede ser difícil obtener una visibilidad completa de todo el entorno de TI. Una posible solución podría ser complementar Azure Endpoint con una herramienta dedicada de detección de amenazas y respuesta (EDR).

En resumen, aunque Azure Endpoint es una herramienta poderosa de seguridad, aún existen algunos aspectos del modelo de confianza cero que no se satisfacen completamente. Sin embargo, es posible complementar Azure Endpoint con otras herramientas para abordar estas limitaciones y crear un entorno de seguridad más completo.
***


