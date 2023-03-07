# Implementación y protección de Azure Key Vault

## Introducción

Una organización necesita un lugar seguro para almacenar certificados y secretos. Azure Key Vault proporciona un almacén basado en la nube donde puede proteger el almacenamiento y acceder mediante programación a los secretos y certificados para proteger sus aplicaciones, identidades y datos.

### Escenario
Un ingeniero de seguridad usa Azure Key Vault para administrar certificados y secretos. Trabajará en tareas como:

1. Implementar y administrar un almacén de claves.
2. Diseñar una estrategia para administrar el almacén de claves con copias de seguridad, la rotación y otras protecciones.
3. Seleccionar el mejor almacén para sus necesidades empresariales.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Definir lo que es un almacén de claves y cómo protege certificados y secretos
* Implementar y configurar Azure Key Vault
* Proteger el acceso y la administración del almacén de claves
* Almacenar claves y secretos en el almacén de claves
* Explorar consideraciones de seguridad clave, como la rotación de claves y la copia de seguridad o recuperación
***

## Unidad 2
### Explorar Azure Key Vault
Azure Key Vault es un servicio de Azure que ayuda a proteger las claves criptográficas y los secretos que usan los servicios y aplicaciones en la nube. Ayuda a proteger y controlar el acceso a contraseñas, certificados, claves de API y otros secretos. Los desarrolladores pueden crear claves para desarrollo y prueba en minutos y, a continuación, migrarlas a claves de producción. 

Los administradores de seguridad pueden conceder (y revocar) permisos a las claves según sea necesario. Azure Key Vault también es un servicio que permite aprovisionar, administrar e implementar fácilmente certificados SSL y TLS públicos y privados para su uso con Azure y los recursos internos conectados. Key Vault se ofrece en dos niveles de servicio: Estándar y Premium. La principal diferencia entre Estándar y Premium es que Premium admite claves protegidas con módulos de seguridad de hardware validados por FIPS 140-2 nivel 2. 

Azure Key Vault es una solución de administración de claves y secretos diseñada para admitir secretos y claves de aplicación, no como almacenamiento para contraseñas de usuario. Se recomienda usar los roles predefinidos de RBAC para conceder acceso a usuarios, grupos y aplicaciones en un ámbito específico y controlar quién obtiene acceso al almacén de claves. También es importante asegurarse de que se pueden recuperar almacenes de claves u objetos de almacén de claves si se eliminan.
***

## Unidad 3
### Configuración del acceso a Key Vault
El acceso a Key Vault se divide en dos planos: el plano de administración y el plano de datos. Ambos planos requieren autenticación y autorización para el acceso. La autenticación se realiza a través de Azure AD, y la autorización se realiza mediante RBAC para el plano de administración y una directiva de acceso o RBAC para el plano de datos. 

Las aplicaciones pueden acceder a Key Vault en nombre de un usuario o mediante una identidad de aplicación. El modelo de un único mecanismo de autenticación para ambos planos tiene varias ventajas, incluyendo la capacidad de controlar centralmente el acceso a todos los almacenes de claves y la personalización de la autenticación mediante las opciones de Azure AD.
***

## Unidad 4
### Revisión de un ejemplo de Key Vault seguro
En este ejemplo, se utiliza una aplicación que necesita acceso a varios secretos y claves almacenados, como un certificado SSL, una clave de almacenamiento y un certificado de arranque para autenticarse con Azure AD. Para proteger estos secretos, se utiliza un almacén de claves y se definen tres roles: equipo de seguridad, desarrolladores y operadores, y auditores.

El equipo de seguridad es responsable de proteger adecuadamente los secretos y de crear instancias de Key Vault, agregar claves y secretos, establecer políticas de acceso y rotar periódicamente las claves y los secretos. Los desarrolladores y operadores solo tienen permisos de implementación de Key Vault y necesitan obtener referencias del equipo de seguridad para acceder a los secretos y claves mediante programación. Los auditores revisan los registros de Key Vault para confirmar el uso adecuado de los secretos y claves y el cumplimiento de los estándares de seguridad de datos.

En cuanto a los permisos de acceso, el equipo de seguridad tiene permisos de colaborador de almacén de claves y puede realizar todas las operaciones de clave y secretos, mientras que los desarrolladores y operadores no tienen permisos de datos y solo pueden capturar secretos desde un almacén de claves. Los auditores tienen permisos limitados y solo pueden listar claves y secretos para inspeccionar los atributos.

Además, cada rol necesita tener acceso a otros recursos, como máquinas virtuales y cuentas de almacenamiento, para implementar y auditar la aplicación de manera efectiva.

## Unidad 5
### Implementación y administración de certificados de Key Vault
En resumen, la compatibilidad con certificados de Key Vault permite la administración de los certificados x509 y habilita la creación, importación, almacenamiento seguro y la administración de certificados X509 sin la interacción con material de clave privada. Los propietarios de certificados pueden crear una directiva que indique a Key Vault cómo administrar el ciclo de vida de un certificado y proporcionar información de contacto para la notificación de eventos del ciclo de vida de expiración y renovación de certificados. La renovación automática con emisores seleccionados es posible.

Cuando se crea un certificado de Key Vault, se crea una clave direccionable y un secreto con el mismo nombre. La clave de Key Vault permite las operaciones de clave y el secreto de Key Vault permite la recuperación del valor del certificado como un secreto. Una directiva de certificado contiene información sobre cómo crear y administrar el ciclo de vida del certificado de Key Vault.

Para poder crear un emisor de certificado en una instancia de Key Vault, se deben completar correctamente los dos pasos de requisitos previos. Además, los contactos de certificados contienen información de contacto para enviar notificaciones desencadenadas por los eventos de vigencia del certificado.
***

## Unidad 6
### Creación de claves de Key Vault
En Key Vault, las claves criptográficas se representan como objetos JSON Web Key (JWK). Hay dos tipos de claves: claves débiles y claves rígidas. Las claves débiles son procesadas en software por Key Vault, pero se cifran en reposo mediante una clave del sistema que está en un módulo de seguridad de hardware (HSM). Los clientes pueden importar una clave RSA o EC existente o solicitar que Key Vault genere una. 

Por otro lado, las claves rígidas son procesadas en un HSM. Estas claves se protegen en uno de los espacios de seguridad de HSM de Key Vault, y los clientes pueden importar una clave RSA o EC, de forma temporal o exportándola desde un dispositivo HSM compatible, o solicitar que Key Vault genere una clave.

## Unidad 7
### Administración de claves administradas por el cliente
La administración de claves administradas por el cliente implica la configuración de una estrategia de rotación para los secretos almacenados en Key Vault, que se pueden rotar de varias maneras, ya sea de forma manual, programática o mediante un script de Azure Automation. Un ejemplo de uso de claves administradas por el cliente es el servicio de cifrado de Azure Storage, que usa Azure Key Vault para proporcionar almacenamiento seguro para claves criptográficas RSA con respaldo de dispositivos HSM validados por FIPS 140-2 nivel 2. 

Los clientes pueden generar o importar su clave RSA para Azure Key Vault y habilitar el cifrado de Azure Storage, lo que permite el control total de las claves que se usan para cifrar los datos, administrar y auditar su uso de claves para proteger los datos confidenciales. La rotación de claves se puede realizar según las directivas de cumplimiento y no da lugar a un nuevo cifrado de todos los datos. 

La revocación del acceso a las claves puede bloquear eficazmente el acceso a todos los blobs de la cuenta de almacenamiento. Los clientes pueden habilitar esta característica en cualquier cuenta de almacenamiento de Azure Resource Manager mediante Azure Portal, Azure PowerShell, la CLI de Azure o la API de proveedor de recursos de Microsoft Azure Storage.
***

## Unidad 8
### Habilitación de secretos de Key Vault
Key Vault es un servicio de Microsoft Azure que proporciona un almacenamiento seguro de secretos, como contraseñas y cadenas de conexión de base de datos. Los desarrolladores pueden utilizar las API de Key Vault para interactuar con los secretos, que se almacenan internamente como secuencias de octetos y se cifran automáticamente.

Los secretos de Key Vault pueden tener un campo contentType para especificar el tipo de contenido y ayudar a interpretar los datos secretos cuando se recuperan. Además, Key Vault puede administrar las claves de la cuenta de almacenamiento de Azure y controlar el acceso a la cuenta de almacenamiento mediante diferentes permisos.

Los clientes deben considerar la adopción de capas adicionales de protección de datos si la información es muy confidencial, como el cifrado de datos mediante una clave de protección independiente antes de su almacenamiento en Key Vault.
***

## Unidad 9
### Configuración de la rotación de claves
Este resumen describe la importancia de tener una estrategia de rotación de claves y secretos almacenados en el almacén de claves de Azure Key Vault. Se mencionan tres formas de rotar los valores: manualmente, mediante programación usando llamadas API y a través de un script de Azure Automation. 

También se muestra cómo Event Grid y las aplicaciones de funciones pueden automatizar el proceso de rotación. Además, se destaca que Key Vault publica un evento de "expiración cercana" en Event Grid 30 días antes de la fecha de expiración de un secreto, lo que permite a la aplicación de funciones generar una nueva contraseña aleatoria y crear una versión del secreto con la contraseña nueva en Key Vault. Por último, se menciona que la aplicación de funciones actualiza SQL Server con la nueva contraseña.
***

## Unidad 10
### Administración de características de seguridad y recuperación de Key Vault
Key Vault es un almacén seguro para claves, secretos y certificados, pero es importante tener una estrategia de seguridad y recuperación en caso de emergencia. Hay dos características principales para esto:

1. Eliminación temporal de Key Vault: Cuando se elimina un secreto de un almacén de claves sin protección contra la eliminación temporal, se elimina permanentemente. Sin embargo, la protección contra la eliminación temporal se puede habilitar para proteger los secretos de la eliminación accidental o malintencionada de un usuario.

2. Copia de seguridad de Key Vault: Puede realizar una copia de seguridad de secretos, claves y certificados almacenados en el almacén de claves. Esta copia de seguridad está diseñada para proporcionarle una copia sin conexión de todos los secretos en caso de que pierda el acceso al almacén de claves. Actualmente no hay manera de realizar una copia de seguridad de toda la instancia de Key Vault.
***