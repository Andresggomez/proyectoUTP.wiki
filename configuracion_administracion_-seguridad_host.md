# Configuración y administración de la seguridad del host


## Introducción

Una vez que tenga la red y el perímetro seguros, debe bloquear los equipos host donde se ejecutan las aplicaciones. La instalación de actualizaciones, el uso de jump boxes para acceder únicamente a los servidores y el seguimiento de las recomendaciones de Microsoft Defender for Cloud son herramientas excelentes para mantener la seguridad de los hosts.

### Escenario
Un ingeniero de seguridad usa herramientas de seguridad de host como plantillas de estaciones de trabajo con privilegios de acceso y máquinas virtuales para proteger los equipos host de las aplicaciones; trabajará en tareas como las siguientes:

1. Implementación de Endpoint Protection.
2. Creación y uso una estación de trabajo con privilegios de acceso.
3. Configuración de herramientas de protección como el cifrado de disco y Windows Defender.

### Objetivos de aprendizaje de este módulo:

* Configuración e implementación de Endpoint Protection
* Implementación de una estrategia de acceso con privilegios para dispositivos y estaciones de trabajo con privilegios
* Protección de las máquinas virtuales y acceso a ellas
* Implementación de Windows Defender
* Práctica de la seguridad por capas mediante la revisión e implementación de Security Center y pruebas comparativas de seguridad
***

## Unidad 2
### Habilitación de Endpoint Protection
La Habilitación de Endpoint Protection es un proceso importante para proteger los sistemas informáticos que interactúan directamente con los usuarios. Estos sistemas se consideran sistemas de punto de conexión y deben protegerse para evitar que actúen como puertas de enlace para ataques de seguridad en los sistemas conectados en red de una organización.

El primer paso en este proceso es instalar antimalware para ayudar a identificar y quitar virus, spyware y otro software malintencionado. Puede instalar Microsoft Antimalware o una solución de Endpoint Protection de un partner de Microsoft.

El segundo paso es supervisar el estado del antimalware. Para hacer esto, debe integrar la solución antimalware con Microsoft Defender for Cloud para supervisar el estado de la protección antimalware. Security Center informa de esto en la hoja Incidencias de Endpoint Protection. Security Center resalta las incidencias, como las amenazas detectadas y si la protección es insuficiente, lo cual puede hacer vulnerables sus equipos y máquinas virtuales frente a amenazas de malware.

Si usa la información descrita en Incidencias de Endpoint Protection, puede preparar un plan para solucionar cualquier incidencia detectada. Microsoft Defender for Cloud notifica los siguientes problemas en relación con la protección de punto de conexión:

Endpoint Protection no está instalado en las máquinas virtuales de Azure: no hay ninguna solución antimalware compatible instalada en estas máquinas virtuales de Azure.

Endpoint Protection no instalado en los equipos que no son de Azure: no hay ningún antimalware compatible instalado en estos equipos que no son de Azure.
Incidencias de estado de Endpoint Protection: Firma sin actualizar, Sin protección en tiempo real, Sin generación de informes y Desconocido. Estos problemas pueden indicar que una solución antimalware está instalada, pero no se está ejecutando correctamente o no se está actualizando correctamente.
En resumen, la Habilitación de Endpoint Protection es esencial para proteger los sistemas de punto de conexión contra el malware y otras amenazas de seguridad. La integración con Microsoft Defender for Cloud y el monitoreo de las incidencias de Endpoint Protection son pasos clave en este proceso. Microsoft Defender for Cloud notifica sobre problemas como la falta de protección antimalware, la falta de actualizaciones de firma, la falta de protección en tiempo real y problemas de generación de informes. Al abordar estos problemas, puede ayudar a proteger sus sistemas y mantenerlos seguros.
***

## Unidad 3
### Definición de una estrategia para dispositivos con privilegios de acceso
La estrategia de seguridad para dispositivos con privilegios de acceso de Microsoft se enfoca en garantizar la seguridad desde el momento de la compra de un nuevo dispositivo, hasta su primer uso y más allá. Para ello, se recomienda comprar hardware de un OEM autorizado que admita Autopilot, lo que garantiza la implementación de un certificado raíz de confianza y tecnologías de seguridad como TPM 2.0, cifrado BitLocker de unidades, arranque seguro de UEFI, controladores y firmware distribuidos mediante Windows Update, virtualización y HVCI habilitados, Windows Hello, protección de E/S de DMA, Iniciar protección del sistema, Modo de espera moderno, entre otros.

Además, se establecen tres niveles de seguridad de dispositivos: Empresa, Especializado y con Privilegios, y se definen las medidas de seguridad que deben implementarse en cada nivel. En el nivel de Empresa, se permite la ejecución de cualquier aplicación y el examen de cualquier sitio web, mientras que en el nivel Especializado solo se permite la ejecución de aplicaciones aprobadas y no se permite la instalación de aplicaciones, pero se permite el correo electrónico y la exploración web sin controles de administrador. En el nivel con Privilegios, se restringe la ejecución de aplicaciones y se bloquea el examen, y solo se permite a los roles extremadamente confidenciales de operaciones de TI.

Por último, se presentan algunas medidas de seguridad comunes que se deben considerar implementar en función de las necesidades de los usuarios, como el uso de Microsoft Endpoint Manager (MEM) administrado, la denegación de la inscripción de dispositivos BYOD, la aplicación de la línea base de seguridad de MEM, el uso de Microsoft Defender para punto de conexión, la eliminación de derechos de administrador, el control de ejecución de aplicaciones con AppLocker, y la instalación de aplicaciones solo mediante MEM. En resumen, la estrategia de seguridad para dispositivos con privilegios de acceso de Microsoft se enfoca en garantizar la seguridad del dispositivo y la implementación de medidas de seguridad adecuadas para cada nivel de uso.
***

## Unidad 4
### Implementación de estaciones de trabajo con privilegios de acceso

Las estaciones de trabajo con privilegios de acceso (PAW) son sistemas protegidos y dedicados para tareas delicadas, que están separados de los dispositivos de uso diario para proporcionar una protección efectiva contra ataques de suplantación de identidad, vulnerabilidades de aplicaciones o del sistema operativo, y ataques de robo de credenciales. Las PAW se recomiendan para la administración de sistemas de identidad, servicios en la nube y tejido de nube privada, y para funciones empresariales de carácter delicado. Las estaciones de trabajo siempre deben ejecutar el sistema operativo más actualizado y seguro, como Windows 10 Enterprise, que incluye características de seguridad adicionales, como Credential Guard y Device Guard.

Para mitigar los riesgos de alto impacto y alta probabilidad de riesgo, los controles de seguridad de PAW se centran en minimizar los ataques a través de Internet, el riesgo de facilidad de uso, los riesgos del entorno, la alteración de la cadena de suministro y los ataques físicos. La metodología de arquitectura se basa en las protecciones encontradas en Credential Guard y Device Guard de Windows 10.

Las PAW son apropiadas para cuentas con acceso a recursos de alto valor, como privilegios administrativos y trabajadores que administran información confidencial. El uso de una PAW puede proporcionar protección para las tareas y personal que trabajan con información confidencial. Además, se recomienda la implementación de una Jump Box para permitir la gestión de acceso remoto a la PAW. La protección del acceso con privilegios es un primer paso crítico para establecer controles de seguridad para los recursos empresariales de una organización moderna.
***

## Unidad 5
### Crear plantillas de máquina virtual
Azure Resource Manager es el servicio de implementación y administración de la suscripción de Azure. La API de Resource Manager controla todas las solicitudes y proporciona características de control de acceso, auditoría y etiquetado. El proveedor de recursos es un servicio que proporciona recursos de Azure y una plantilla de Resource Manager es un archivo JSON que define uno o varios recursos para implementar en un grupo de recursos o una suscripción.

El artículo también destaca que se puede usar la plantilla Resource Manager para definir las máquinas virtuales y que se recomienda volver a implementar periódicamente las máquinas virtuales para forzar la implementación de un sistema operativo de la máquina virtual recién actualizado y con mayor seguridad.

En cuanto al diseño de plantillas, se menciona que es posible dividir los requisitos de implementación en un conjunto de plantillas seleccionadas, específicas para un propósito, y que se pueden reutilizar fácilmente para distintas soluciones. Para implementar una solución concreta, se debe crear una plantilla maestra que vincule todas las plantillas necesarias. También se puede implementar los distintos niveles en grupos de recursos independientes, aunque se pueden vincular los recursos a los recursos de otros grupos.
***

## Unidad 6
### Habilitación y protección de la administración de acceso remoto
En este tema se explica cómo conectar y proteger el acceso remoto a las máquinas virtuales (VM) en Azure. Para conectarse a una máquina virtual basada en Windows se utiliza el Protocolo de Escritorio Remoto (RDP) y para conectarse a una máquina virtual basada en Linux se necesita un cliente de protocolo Secure Shell (SSH). 

Azure Bastion es un servicio PaaS que proporciona una conectividad RDP/SSH segura e ininterrumpida a las máquinas virtuales directamente en Azure Portal a través de TLS, sin la necesidad de una dirección IP pública. Además, con Azure Bastion, las máquinas virtuales están protegidas contra la exploración de puertos y las vulnerabilidades de seguridad de día cero. Azure Bastion se implementa en una red virtual y admite el emparejamiento de red virtual, y puede contarse a la máquina virtual directamente desde Azure Portal.
***

## Unidad 7
### Configurar administración de actualizaciones
Azure Update Management es un servicio que permite administrar las actualizaciones de los servidores Windows Server y Linux desde una sola ubicación para entornos locales y de Azure. El servicio está disponible sin costo adicional y se puede habilitar fácilmente para máquinas virtuales locales y de Azure. Para habilitar Update Management, se deben instalar el agente de Log Analytics para Windows o Linux en las máquinas virtuales. 

A través de la cuenta de Azure Automation, se pueden incorporar las máquinas virtuales, evaluar el estado de las actualizaciones disponibles, programar la instalación de las actualizaciones necesarias y revisar los resultados de la implementación. Además, Azure Update Management proporciona la capacidad de implementar revisiones basadas en clasificaciones o mediante listas de inclusión de actualizaciones para elegir exactamente qué revisiones se quieren implementar.
***

## Unidad 8
### Implementación del cifrado de disco
El cifrado de disco es una medida de seguridad importante para proteger los datos almacenados en máquinas virtuales. Azure Disk Encryption es una característica de Azure que usa BitLocker en Windows y DM-Crypt en Linux para proporcionar cifrado de volumen tanto a los discos de datos como a los del sistema operativo de las máquinas virtuales de Azure. Además, se integra con Azure Key Vault para controlar y administrar las claves de cifrado de disco y los secretos.

Azure Disk Encryption es resistente a zona y está disponible para las máquinas virtuales de Gen1 y Gen2, así como para las máquinas virtuales con almacenamiento Premium. Sin embargo, no está disponible para máquinas virtuales básicas o de la serie A, ni para aquellas con menos de 2 GB de memoria.

Es importante tener en cuenta los requisitos de configuración de los puntos de conexión de red, como la conexión a Azure Active Directory, el punto de conexión del almacén de claves y el punto de conexión de Azure Storage que hospeda el repositorio de extensiones de Azure y la cuenta de Azure Storage que hospeda los archivos del VHD. Además, la directiva de grupo debe estar correctamente configurada para permitir la utilización de Azure Disk Encryption, y Azure Key Vault y las máquinas virtuales deben residir en la misma región y suscripción de Azure.
***

## Unidad 9 
### Implementación y configuración de Windows Defender

El módulo "Implementación y configuración de Windows Defender" trata sobre las características de seguridad clave incluidas en Windows 10, Windows Server 2019 y Windows Server 2016. El primero de estos elementos es Credential Guard de Windows Defender, que utiliza la seguridad basada en la virtualización para aislar los secretos y proteger los hashes de contraseña de la Autenticación integrada de Windows, los vales de concesión de vales de autenticación Kerberos y las credenciales que las aplicaciones almacenan como credenciales de dominio. Al habilitar Credential Guard, se obtiene una mejora en la seguridad del hardware, una seguridad basada en la virtualización y una mejor protección contra las amenazas persistentes avanzadas.

Por otro lado, el módulo también aborda Device Guard de Windows Defender y el Control de aplicaciones de Microsoft Defender. La integridad del código configurable ahora se documenta como una tecnología independiente dentro de la pila de seguridad de Microsoft y se le da un nombre propio: Control de aplicaciones de Microsoft Defender. Esta característica es una línea de defensa crucial para ayudar a proteger a las empresas dado el panorama actual de amenazas. Se aleja del modelo de confianza de aplicaciones tradicional y establece una opción en la que las aplicaciones deben ganar confianza para ejecutarse. El Control de aplicaciones ayuda a mitigar las amenazas de malware basado en archivos ejecutables.
***

## Unidad 10
### Exploración de recomendaciones de Microsoft Defender for Cloud
Microsoft Defender for Cloud es una herramienta de seguridad que ayuda a detectar y responder a amenazas en los recursos de Azure, proporcionando mayor visibilidad y control sobre la seguridad de los mismos. Para proteger los datos de las máquinas virtuales en Azure, Security Center ofrece funcionalidades como la configuración de seguridad del sistema operativo, actualizaciones críticas faltantes, recomendaciones de Endpoint Protection, validación de cifrado de disco, evaluación y corrección de vulnerabilidades, detección de amenazas y establecimiento de directivas de seguridad.

Para habilitar estas funcionalidades, es necesario activar la recopilación de datos para que Microsoft Defender for Cloud pueda recopilar la información necesaria y proporcionar recomendaciones y alertas basadas en la directiva de seguridad configurada. Se deben establecer directivas de seguridad para cada suscripción o grupo de recursos de Azure, las cuales definen el conjunto de controles recomendados para los recursos. Security Center analiza el estado de seguridad de los recursos de Azure y cuando identifica vulnerabilidades potenciales, crea recomendaciones que guían en el proceso de configuración de los controles necesarios.

Además, Security Center emplea análisis de seguridad avanzados como inteligencia sobre amenazas integrada, análisis del comportamiento y detección de anomalías, lo que le permite detectar amenazas que serían imposibles de identificar a través de enfoques manuales y predecir la evolución de los ataques. Con estos análisis, Security Center puede interrumpir la cadena de eliminación de las amenazas, agregando la detección en distintas fases de la cadena de eliminación. Security Center también correlaciona las alertas y crea incidentes de seguridad para una mejor vista de qué alertas están relacionadas con un incidente de seguridad en particular.
***

## Unidad 11
### Protección de cargas de trabajo de Azure con pruebas comparativas de seguridad de Azure
El módulo de estudio trata sobre la Protección de cargas de trabajo de Azure con pruebas comparativas de seguridad de Azure. La prueba comparativa de seguridad de Azure incluye una colección de recomendaciones de seguridad de alto impacto que se aplican en el inquilino de Azure y en los servicios de Azure para ayudar a proteger los servicios que se usan en Azure. 

La guía CIS Microsoft Azure Foundations Security Benchmark proporciona instrucciones prescriptivas para establecer una configuración de línea de base segura para Azure. Esta guía se ha probado en los servicios de Azure mostrados a partir de marzo de 2018 y establece el nivel fundamental de seguridad para cualquier persona que adopte Azure. 

CIS tiene dos niveles de implementación y varias categorías de recomendaciones que se deben seguir para establecer una línea base de seguridad de la plataforma. Las recomendaciones no deben considerarse una lista exhaustiva de todas las configuraciones de seguridad y arquitecturas posibles, sino simplemente como un punto de partida. En total, se recomiendan 84 recomendaciones en diferentes grupos tecnológicos, como la administración de identidad y acceso, Microsoft Defender for Cloud, cuentas de almacenamiento, Azure SQL Database, registro y supervisión, redes, máquinas virtuales y otros.
***






