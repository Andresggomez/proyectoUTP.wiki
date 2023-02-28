# Administración de características avanzadas de AD DS


## Introducción

Obtenga información acerca de las tareas avanzadas de administración de Azure Active Directory Domain Services (AD DS), incluida la creación de relaciones de confianza, la implementación de bosques de entorno administrativo de seguridad mejorada (ESAE), la supervisión y la solución de problemas de replicación de AD DS y la creación de particiones personalizadas de AD DS.

### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Identificar el propósito, los tipos y el proceso de creación de relaciones de confianza.
- Describir el propósito y el proceso de implementación de bosques de ESAE.
- Supervisar la replicación de AD DS y solucionar sus problemas.
- Identificar el propósito y el proceso de creación de particiones de AD DS personalizadas.

## Unidad 2
### Creación de relaciones de confianza

LDAP (Protocolo ligero de acceso a directorios) es un protocolo de red utilizado para acceder y mantener información de directorio. LDAP se utiliza comúnmente para buscar y autenticar usuarios y dispositivos en una red.

Los directorios son bases de datos jerárquicas que contienen información sobre usuarios, grupos, dispositivos y otros recursos en una red. LDAP proporciona una forma estandarizada de acceder a estos directorios, lo que lo hace útil para la gestión centralizada de identidades y accesos.

LDAP utiliza un modelo cliente-servidor, en el que los clientes envían solicitudes al servidor para buscar o actualizar información en el directorio. Las solicitudes y respuestas de LDAP se basan en el formato de mensajes del protocolo X.500, pero LDAP es una versión más simple y ligera que se utiliza en la mayoría de los casos.

En resumen, LDAP es un protocolo utilizado para acceder y gestionar información de directorio en una red. Es una herramienta importante para la gestión centralizada de identidades y accesos en grandes organizaciones.
***

## Unidad 3
### Implementación de bosques de ESAE

El modelo de bosque de ESAE es un enfoque arquitectónico en el que un bosque de Active Directory administrativo dedicado hospeda cuentas con privilegios, grupos con privilegios y estaciones de trabajo con privilegios de acceso. Este bosque de ESAE se configura con una relación de confianza unidireccional con un bosque de producción. Los bosques de ESAE tienen varias ventajas, como la posibilidad de bloquear cuentas de usuario estándar sin privilegios para que no puedan iniciar sesión en los hosts del bosque de ESAE y solo puedan utilizarse para iniciar sesión en los hosts del bosque de producción, la característica de autenticación selectiva que permite limitar la exposición de credenciales y la mejora sustancial de la seguridad de los bosques de producción existentes sin necesidad de recompilar completamente el entorno de producción.

El principio de origen limpio es otro aspecto importante de la seguridad que implica asegurarse de que todas las cuentas de seguridad y estaciones de trabajo que se usan sean de confianza. En el contexto de los bosques de ESAE, esto significa proteger el bosque de ESAE para asegurarse de que los controladores de dominio de ESAE se ejecuten en un tejido de virtualización seguro y que se utilicen tecnologías de seguridad como Device Guard, Credential Guard y BitLocker. El principio de origen limpio también se aplica a los soportes de instalación. Si los soportes de instalación están infectados, todo el software y los sistemas operativos que se implementan desde esos soportes de instalación no son de confianza y corren el riesgo de ser controlados por el hacker.
***

## Unidad 4
### Supervisión y solución de problemas de AD DS

La supervisión y la solución de problemas en Active Directory Domain Services (AD DS) son habilidades importantes para los profesionales de TI que quieren garantizar la estabilidad y disponibilidad de un entorno de AD DS. Los problemas de rendimiento y operativos son comunes en los entornos de AD DS y pueden ser causados por una insuficiencia de recursos del sistema, como la CPU, el subsistema de disco, la memoria y la red. Las herramientas de supervisión de Windows Server, como el Administrador de tareas, el Monitor de recursos, el Visor de eventos y el Monitor de rendimiento, son útiles para supervisar y analizar el rendimiento en tiempo real y en el pasado. 

Los contadores específicos, como Security System-Wide Statistics\Kerberos Authentications/sec y Security System-Wide Statistics\NTLM Authentications, son útiles para supervisar las autenticaciones.La replicación de AD DS también debe ser supervisada y analizada en caso de problemas. 

El Monitor de rendimiento puede usarse para capturar y analizar contadores del agente de replicación de directorios (DRA). Las herramientas adicionales, como Repadmin.exe y Dcdiag.exe, son útiles para la creación de informes de replicación y análisis. Repadmin.exe es una herramienta de línea de comandos que permite notificar el estado de replicación en cada controlador de dominio y administrar la topología de replicación.

***

## Unidad 5
### Creación de particiones de AD DS personalizadas

En resumen, las particiones de AD DS son unidades de replicación en la base de datos de Active Directory que contienen diferentes tipos de datos, como información de configuración, esquema, dominios y aplicaciones. 

Para crear y administrar particiones personalizadas de AD DS, se utiliza la herramienta de línea de comandos NtdsUtil.exe. En el proceso de creación de una partición personalizada, se debe crear primero un entorno de AD DS y luego utilizar herramientas de línea de comandos para crear la partición, comprobar su existencia y eliminarla si es necesario. Las particiones personalizadas son útiles para almacenar datos específicos de aplicaciones y tener un mayor control sobre la replicación de los datos en la base de datos de AD DS.
***
