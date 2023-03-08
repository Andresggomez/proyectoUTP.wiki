# Configuración de las características de seguridad de una aplicación


## Introducción
La seguridad de la aplicación es una capa adicional de la estrategia de defensa en profundidad. Debe asegurarse de que la aplicación esté registrada, de forma que tenga una identidad única en Azure AD y, a continuación, puede administrar y controlar tanto el acceso a la aplicación como lo que esta puede hacer.

### Escenario
Un ingeniero de seguridad usa la seguridad de las aplicaciones para proteger el uso de la aplicación y evitar la pérdida de datos; se trabajará en tareas como las siguientes:

1. Registrar aplicaciones con Azure AD
2. Asignar permisos para la aplicación y los usuarios que accedan a ella
3. Usar certificados y secretos para proteger las operaciones y los datos

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Registrar una aplicación en Azure mediante el registro de aplicaciones
* Seleccionar y configurar los usuarios de Azure AD que pueden acceder a cada aplicación
* Configurar e implementar certificados de aplicación web
***

## Unidad 2
### Revisión de la Plataforma de identidad de Microsoft


## Unidad 3
### Exploración de escenarios de aplicación de Azure AD
La Plataforma de Identidad de Microsoft es una evolución de Azure Active Directory (Azure AD), que permite a los desarrolladores construir aplicaciones que inicien sesión de usuarios, obtengan tokens para llamar a API como Microsoft Graph o a API que los desarrolladores hayan creado. La plataforma ofrece un servicio de autenticación, bibliotecas de código abierto, registro y configuración de aplicaciones, documentación completa para desarrolladores, ejemplos de inicio rápido, tutoriales y guías paso a paso. 

La plataforma de identidad de Microsoft admite los protocolos estándar del sector como OAuth 2.0 y OpenID Connect. Con la versión 2.0 unificada, los desarrolladores pueden autenticar cualquier identidad de Microsoft en su aplicación. Se recomienda utilizar la Biblioteca de autenticación de Microsoft (MSAL) de código abierto para una experiencia de inicio de sesión único (SSO) para los usuarios y una alta confiabilidad y rendimiento. La plataforma de identidad de Microsoft admite cuentas profesionales y educativas, cuentas personales y clientes que traen su propio correo electrónico o identidad en redes sociales. Los desarrolladores pueden usar Azure Portal para registrar y configurar la aplicación y Microsoft Graph API para la configuración de aplicaciones mediante programación.
***

## Unidad 4
### Registro de una aplicación con el registro de aplicaciones
Para que una aplicación pueda obtener un token de la Plataforma de identidad de Microsoft, es necesario registrarla en el Azure Portal. El registro permite integrar la aplicación en la Plataforma de identidad de Microsoft y establecer la información necesaria para obtener tokens, como el identificador único asignado por la plataforma, el URI de redireccionamiento y la contraseña o claves públicas/privadas para la autenticación.

La mayoría de los desarrolladores utilizan bibliotecas de autenticación para administrar las interacciones de los tokens con la Plataforma de identidad de Microsoft, lo que les permite enfocarse en el desarrollo de la aplicación. Microsoft ofrece bibliotecas cliente de código abierto y middleware de servidor para este propósito.
***

## Unidad 5
### Configuración de permisos de Microsoft Graph
¿Qué es Microsoft Graph y cómo se utilizan los permisos en él?
Microsoft Graph es una API que proporciona acceso a datos y recursos de Microsoft 365, como usuarios, grupos, correo, calendarios, tareas y mucho más. Los permisos en Microsoft Graph controlan el acceso que las aplicaciones tienen a estos recursos. Hay dos tipos de permisos: permisos delegados y permisos de aplicación. 

Los permisos delegados se utilizan en aplicaciones en las que los usuarios han iniciado sesión, y los permisos de aplicación se utilizan en aplicaciones que se ejecutan sin la presencia de un usuario con la sesión iniciada. Los permisos efectivos de la aplicación son la intersección de los permisos delegados que se han concedido a la aplicación (a través de consentimiento) y los privilegios del usuario que ha iniciado sesión actualmente. 

En el caso de los permisos de aplicación, los permisos efectivos de la aplicación serán el nivel completo de privilegios que concede el permiso. Es importante comprender la diferencia entre los permisos delegados y de aplicación que se conceden a la aplicación y sus permisos efectivos al realizar llamadas a Microsoft Graph.
***

## Unidad 6
### Habilitar identidades administradas
Las Identidades Administradas para recursos de Azure resuelven el desafío de administrar credenciales de autenticación de servicios en la nube. Almacenadas en Azure Key Vault, estas credenciales pueden ser autenticadas a través de la identidad administrada, que se otorga automáticamente a los servicios de Azure en Azure Active Directory (AD). 

De esta forma, no es necesario incluir las credenciales en el código y, por lo tanto, se aumenta la seguridad. Hay dos tipos de identidades administradas: las asignadas por el sistema, que están vinculadas al ciclo de vida de la instancia de servicio en la que están habilitadas, y las asignadas por el usuario, que pueden asignarse a una o varias instancias de servicio. Las identidades administradas pueden ser usadas por el código para solicitar tokens de acceso a los servicios que admiten la autenticación de Azure AD. Además, la rotación de credenciales es manejada por el proveedor de recursos que hospeda el recurso de Azure.
***

## Unidad 7
### Azure App Services
Azure App Service es un servicio de alojamiento HTTP para aplicaciones web, API REST y back-ends para dispositivos móviles. Permite desarrollar en varios lenguajes y plataformas, y ofrece funciones como seguridad, escalado automático y administración automatizada. También cuenta con herramientas de DevOps para la implementación continua, la administración de paquetes y la gestión de dominios personalizados y certificados SSL/TLS. 

App Service es una plataforma completamente administrada para desarrolladores que ofrece varios beneficios, como la compatibilidad con contenedores Docker, la escalabilidad global con alta disponibilidad y la integración con Visual Studio y Visual Studio Code. Además, cuenta con características para móviles, API RESTful y código sin servidor. App Service es compatible con varios estándares de seguridad y cumplimiento, y se puede integrar con otros servicios de Azure. Es una excelente opción para alojar aplicaciones web y sitios web.
***

## Unidad 8
### Entorno de App Service
El Entorno de App Service es una función de Azure App Service que ofrece un entorno completamente aislado y dedicado para ejecutar aplicaciones a gran escala de forma segura. Este entorno puede hospedar aplicaciones web de Windows y Linux, contenedores de Docker, funciones y Logic Apps (estándar). Está diseñado para cargas de trabajo de aplicaciones que necesitan gran escala, aislamiento y acceso seguro a redes, alta utilización de memoria y muchas solicitudes por segundo.

Los entornos de App Service Environment se pueden crear en una o varias regiones de Azure y son adecuados para aplicaciones sin estado de escalado horizontal con un requisito de RPS elevado. Cada entorno de App Service Environment hospeda aplicaciones de un solo cliente y se realiza en una de sus redes virtuales. Los clientes tienen un mayor control sobre el tráfico de red entrante y saliente de la aplicación, y pueden establecer conexiones seguras de alta velocidad por redes virtuales a los recursos corporativos locales.

Los casos de uso de los entornos de App Service Environment incluyen aplicaciones de línea de negocio internas, aplicaciones que necesitan más de 30 instancias del plan de App Service, sistemas de un solo inquilino para satisfacer los requisitos internos de cumplimiento o seguridad, hospedaje de aplicaciones aisladas de red y aplicaciones de múltiples niveles.

Las aplicaciones se hospedan en planes de App Service, que se crean en una instancia de App Service Environment. Un plan de App Service es un perfil de aprovisionamiento para un host de aplicación, y a medida que se escala horizontalmente el plan de App Service, se crearán más hosts de aplicación con todas las aplicaciones de ese plan de App Service en cada host. Un entorno de App Service Environment puede tener hasta 200 instancias de un plan de App Service en todos los planes de App Service combinados. Si se implementa en hardware dedicado, el escalado en todos los planes de App Service se limita al número de núcleos de este tipo de entorno. Un entorno de App Service Environment implementado en hosts dedicados tiene 132 núcleos virtuales disponibles.
***

## Unidad 9
### Plan de Azure App Service
El Plan de Azure App Service es un conjunto de recursos de proceso para que una aplicación web se ejecute en Azure. Este plan define el sistema operativo, la región, el número y tamaño de las instancias de VM y el plan de tarifa. El plan de tarifa determina qué características de App Service se obtienen y cuánto se paga por el plan. Hay varias categorías de planes de tarifa, incluyendo proceso compartido y proceso dedicado. 

Los planes de proceso compartido son gratis y compartidos, mientras que los planes de proceso dedicado son Básico, Estándar, Premium, PremiumV2 y PremiumV3. Los planes aislados, como Aislado y AisladoV2, ejecutan máquinas virtuales de Azure dedicadas en redes virtuales de Azure dedicadas y proporcionan las máximas posibilidades de escalabilidad horizontal. Además, Azure Functions se puede ejecutar en un plan de App Service.


## Unidad 10
### Redes de App Service Environment
Las Redes de App Service Environment son una implementación de inquilino único de Azure App Service que hospeda diferentes tipos de aplicaciones en contenedores de Windows y Linux. Al instalar ASE, se elige una red virtual de Azure donde se implementará y todo el tráfico entrante y saliente de la aplicación estará dentro de la red virtual especificada. La subred donde se implementa ASE debe delegarse en Microsoft.Web/hostingEnvironments y debe estar vacía.

El tamaño de la subred puede afectar a los límites de escalado de las instancias del plan de App Service en ASE, por lo que es recomendable usar un espacio de direcciones /24 (256 direcciones) para la subred. Los contenedores de Windows usan una dirección IP adicional por aplicación para cada instancia de plan de App Service, por lo que el tamaño de la subred debe ajustarse en consecuencia. Si se usa una subred más pequeña, se pueden presentar limitaciones en el escalado horizontal de los planes de App Service en ASE o experimentar mayor latencia durante una carga de tráfico intensiva.

ASE tiene diferentes tipos de dirección, como la Red virtual de App Service Environment, la subred de App Service Environment, el sufijo del dominio, la IP virtual (VIP), la dirección de entrada y las direcciones de salida predeterminadas. A medida que se escala los planes de App Service en ASE, se utilizarán más direcciones de la subred y las direcciones específicas que utiliza cada aplicación en la subred pueden cambiar con el tiempo.
***

## Unidad 11
### Compatibilidad de zonas de disponibilidad con instancias de App Service Environment
Implementar Azure App Service Environment en zonas de disponibilidad y lograr resistencia y confiabilidad en las cargas de trabajo críticas. Cuando se configura la redundancia de zona, la plataforma distribuye automáticamente las instancias del plan de Azure App Service entre las tres zonas de la región seleccionada. 

Se requieren al menos 3 instancias de App Service y solo se pueden especificar las zonas de disponibilidad al crear una nueva instancia de App Service Environment. El tiempo de inactividad depende de cómo se haga la migración y se puede minimizar utilizando servicios como Application Gateway o Azure Traffic Manager. También se proporciona información sobre las opciones de migración de App Service Environment.
***

## Unidad 12
### Certificados de App Service Environment
Puedes crear un certificado administrado de App Service gratuito, comprar un certificado de App Service, importar un certificado de Key Vault, cargar un certificado privado o cargar un certificado público. Si decides usar un certificado privado, debes asegurarte de que cumple con los requisitos de App Service y asignar el dominio para el que deseas el certificado. Para un dominio raíz, es necesario que la aplicación sea accesible desde Internet para crear y renovar certificados. Los certificados cargados en una aplicación están almacenados en una unidad de implementación enlazada a la combinación de región y grupo de recursos del plan de App Service.
***