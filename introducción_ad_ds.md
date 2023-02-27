# Introducción a AD DS

## Introducción

Obtenga información sobre los aspectos básicos de Active Directory Domain Services (AD DS) en Windows Server, incluidos los bosques, los dominios, los sitios, los controladores de dominio, las unidades organizativas (UO), los usuarios y los grupos.

Después de completar este módulo, conocerá la estructura fundamental de AD DS y cómo se relacionan los usuarios, los grupos y las cuentas de servicio administradas de grupo, además de cómo se relacionan con las unidades organizativas.

### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Describir AD DS.
- Describir usuarios, grupos y equipos.
- Identificar y describir bosques y dominios de AD DS.
- Describir unidades organizativas.
- Administrar objetos y sus propiedades en AD DS.

## Unidad 2
### Definición de AD DS

AD DS (Active Directory Domain Services) es una tecnología de Microsoft que proporciona una base de datos jerárquica de objetos, como cuentas de usuario, equipos y grupos. AD DS es la base de las redes empresariales que ejecutan los sistemas operativos Windows, ya que ofrece un método para aplicar ajustes de configuración y seguridad a los objetos de una empresa.

Los componentes lógicos de AD DS incluyen particiones, esquemas, dominios, árboles de dominios, bosques, unidades organizativas y contenedores. Mientras que los componentes físicos incluyen controladores de dominio, almacenes de datos, servidores de catálogo global, controladores de dominio de solo lectura y sitios.

Comprender cómo funcionan conjuntamente los componentes de AD DS es esencial para administrar la infraestructura de forma eficaz y utilizar las opciones de AD DS para realizar acciones como la instalación, configuración y actualización de aplicaciones, administración de la infraestructura de seguridad, habilitación del servicio de acceso remoto y DirectAccess, emisión y administración de certificados digitales, entre otras.
***

## Unidad 3
### Definición de usuarios, grupos y equipos

Usuarios, grupos y equipos son objetos de AD DS (Active Directory Domain Services) que permiten administrar y controlar el acceso a los recursos de red.

Para crear **objetos de usuario en AD DS**, se debe proporcionar una cuenta de usuario que contenga toda la información necesaria para definir al usuario, como el nombre de usuario, la contraseña y pertenencias a grupos. Para la administración de los objetos de usuario, se pueden utilizar herramientas como el Centro de administración de Active Directory, Usuarios y equipos de Active Directory, Windows Admin Center, Windows PowerShell y la herramienta de línea de comandos dsadd.

Las **cuentas de servicio** se utilizan para iniciar y autenticar servicios que se ejecutan en el servidor que hospeda el programa y se pueden configurar para usar una cuenta basada en dominio ubicada en AD DS. Las cuentas de servicio administradas son una clase de objeto AD DS que permite la administración simplificada de contraseñas y SPN. Las cuentas de servicio administradas de grupo se utilizan para proporcionar la funcionalidad de cuenta de servicio administrada a los servicios que se ejecutan en más de un servidor.

**Los objetos de grupo** permiten asignar permisos y derechos a cuentas de usuario en redes empresariales grandes, lo que resulta más eficaz que asignar permisos a cuentas de usuario individuales. Antes de implementar grupos en una organización, es importante comprender su estructura, tipos y alcance.
***

## Unidad 4
### Definición de bosques y dominios de AD DS

Un **bosque de AD DS** es una colección de uno o varios árboles de dominios que comparten un esquema de directorio común y un catálogo global. Por otro lado, un **dominio de AD DS** es un contenedor lógico para administrar usuarios, equipos, grupos y otros objetos. El dominio raíz del bosque es el primer dominio creado y contiene objetos que no existen en otros dominios. Los objetos que se utilizan con más frecuencia son las cuentas de usuario, las cuentas de equipo y los grupos.

Un bosque de AD DS es un límite de seguridad y replicación, mientras que un dominio de AD DS es un límite de replicación y una unidad administrativa. AD DS utiliza un modelo de replicación de arquitectura multimaestro que permite a todos los controladores de dominio realizar cambios en los objetos del dominio.

## Unidad 5
### Definición de unidades organizativas

Las unidades organizativas son objetos contenedores en un dominio que se utilizan para agrupar y consolidar objetos de Active Directory, como usuarios, equipos y grupos. Además, permiten delegar el control administrativo de los objetos dentro de la unidad organizativa y aplicar directivas de grupo (GPO) a los objetos que contienen. Se pueden crear unidades organizativas con varias herramientas, como el Centro de administración de Active Directory, Usuarios y equipos de Active Directory, Windows Admin Center y Windows PowerShell.

Los contenedores genéricos son otros objetos contenedores que existen en Active Directory, como Usuarios y Equipos, pero tienen capacidades de administración limitadas en comparación con las unidades organizativas. La instalación de AD DS crea la unidad organizativa de controladores de dominio y varios objetos de contenedor genéricos de forma predeterminada.

El diseño de la jerarquía de unidades organizativas depende de las necesidades administrativas de la organización y puede estar basado en clasificaciones geográficas, funcionales, de recursos o de usuarios. Al diseñar una jerarquía de unidades organizativas, es importante considerar la capacidad de delegar el control administrativo y aplicar directivas de grupo de manera efectiva.
***

## Unidad 6
### Administración de objetos y sus propiedades en AD DS

La administración de Active Directory Domain Services (AD DS) es una tarea común realizada por los profesionales de TI, y existen varias herramientas para administrar AD DS. Estas herramientas incluyen el Centro de administración de Active Directory, que proporciona una GUI basada en Windows PowerShell, Windows Admin Center, que es una consola basada en Web, y las Herramientas de administración remota del servidor (RSAT), que es una colección de herramientas que permiten administrar roles y características de Windows Server de forma remota. 

Hay otras herramientas de administración de AD DS disponibles, como el Módulo de Active Directory para Windows PowerShell, Usuarios y equipos de Active Directory, Sitios y servicios de Active Directory, Dominios y confianzas de Active Directory y el complemento Esquema de Active Director
***



