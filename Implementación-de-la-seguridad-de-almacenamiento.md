# Implementación de la seguridad de almacenamiento


## Introducción

Cada organización tiene datos. Estos datos deben protegerse en reposo, en tránsito y mientras se usan dentro de la aplicación. Azure proporciona un conjunto de características de seguridad para proteger los datos, independientemente de dónde se encuentran.

### Escenario
Un ingeniero de seguridad protegerá los datos dentro de bases de datos, recursos compartidos de archivos o cualquier lugar en el que resida. Usted trabajará en tareas como:

1. Bloquear el acceso al almacenamiento a usuarios y aplicaciones específicos.
2. Cifrar los datos donde se almacenan y mientras se mueven.
3. Usar identidades para proteger los datos cuando se accede a ellos y se usan.

Objetivos de aprendizaje
En este módulo, aprenderá a:

* Definición de la soberanía de datos y cómo se logra en Azure
* Configuración del acceso de Azure Storage de forma segura y administrada
* Cifrado de los datos mientras están en reposo y en tránsito
* Aplicación de reglas para la retención de datos

***

## Unidad 2
### Definición de la soberanía de datos
La soberanía de datos se refiere a que la información almacenada en formato digital está sujeta a las leyes del país o región en el que se encuentra. Es importante cumplir con las regulaciones de privacidad y evitar que los datos almacenados en el extranjero sean requeridos por el gobierno del país o región anfitriones. En Azure, los datos de los clientes se pueden replicar dentro de una ubicación geográfica seleccionada para mejorar la durabilidad de los datos durante un desastre importante del centro de datos. 

Azure tiene regiones emparejadas que permiten la continuidad empresarial y recuperación ante desastres entre ellas. Las ventajas de las regiones emparejadas de Azure incluyen aislamiento físico, replicación proporcionada por la plataforma, orden de recuperación de región, actualizaciones en secuencia y residencia de datos para cumplir los requisitos de jurisdicción de impuestos y aplicación de la ley. Microsoft también cumple con las leyes internacionales de protección de datos para las transferencias de datos de clientes a través de fronteras.
***

## Unidad 3
### Configuración del acceso a Azure Storage
En resumen, la configuración del acceso a Azure Storage requiere autorización para todas las solicitudes realizadas en los servicios de Blob, File, Queue o Table. Hay varias opciones para autorizar estas solicitudes, incluyendo Azure AD, que ofrece una integración con Azure Active Directory para autorización basada en identidades, lo que permite usar control de acceso basado en roles para conceder acceso a recursos de blobs y colas a usuarios, grupos o aplicaciones. 

La autorización de Azure AD DS para Azure Files también está disponible para un control más preciso sobre el acceso de un cliente a los recursos de Azure Files. Otras opciones incluyen clave compartida, que se basa en claves de acceso y otros parámetros para generar una cadena de firma cifrada, y firmas de acceso compartido (SAS), que son URI que conceden derechos de acceso restringidos a recursos de Azure Storage. También es posible habilitar el acceso anónimo a contenedores y blobs para acceso de solo lectura. Aunque se pueden seguir usando las opciones de clave compartida y SAS, se recomienda el uso de Azure AD para la autenticación y autorización del acceso a los datos de blobs y colas, ya que proporciona mayor seguridad y facilidad de uso.
***

## Unidad 4
### Implementación de firmas de acceso compartido
La implementación de firmas de acceso compartido es una práctica recomendada para proteger los datos almacenados en una cuenta de almacenamiento y para permitir que las aplicaciones de terceros externas accedan a los datos de forma segura. Hay varios tipos de firmas de acceso compartido que se pueden utilizar, dependiendo de los requisitos de acceso de la aplicación y de los recursos a los que se necesita acceder.

La firma de acceso compartido de nivel de servicio se puede utilizar para permitir el acceso a recursos específicos de una cuenta de almacenamiento, como la recuperación de una lista de archivos o la descarga de un archivo. Esta firma de acceso compartido tiene un alcance limitado y solo otorga acceso a los recursos especificados.

Por otro lado, la firma de acceso compartido de nivel de cuenta se puede utilizar para otorgar acceso a todo lo que puede permitir una firma de acceso compartido de nivel de servicio, así como a otros recursos y capacidades de la cuenta de almacenamiento. Esta firma de acceso compartido tiene un alcance más amplio y permite el acceso a todos los recursos y capacidades de la cuenta de almacenamiento.

La firma de acceso compartido de delegación de usuarios es un tipo más reciente de firma de acceso compartido que se puede utilizar para conceder acceso a contenedores y blobs en el servicio Blob de Azure. Esta firma de acceso compartido se protege con credenciales de Azure AD y solo es compatible con el servicio Blob.

Además, una SAS de servicio puede hacer referencia a una directiva de acceso almacenada que proporciona un nivel adicional de control sobre un conjunto de firmas, lo que permite la capacidad de modificar o revocar el acceso al recurso si es necesario.

En general, la firma de acceso compartido es una forma segura de permitir que las aplicaciones de terceros externas accedan a los datos almacenados en una cuenta de almacenamiento sin compartir claves de cuenta de almacenamiento. Al utilizar firmas de acceso compartido, se puede limitar el acceso a los recursos necesarios y controlar el intervalo de acceso de la aplicación, lo que reduce la necesidad de enrutar todos los datos a través de un servicio de proxy de front-end.
***

## Unidad 5
### Administración de la autenticación de almacenamiento de Azure AD

El almacenamiento de Azure permite la autorización de solicitudes a datos blob a través de Azure Active Directory (Azure AD). Esto se logra mediante el control de acceso basado en roles de Azure (Azure RBAC), que otorga permisos a una entidad de seguridad (usuario, grupo o entidad de servicio de aplicación). Azure AD autentica la entidad de seguridad y devuelve un token de OAuth 2.0, que se puede utilizar para autorizar la solicitud en el servicio Blob.

La autorización de Azure AD es más segura y fácil de usar que la autorización de clave compartida. Microsoft recomienda su uso siempre que sea posible para garantizar el acceso con los privilegios mínimos necesarios. La autorización con credenciales de Azure AD está disponible para todas las cuentas de almacenamiento de propósito general y de Blob Storage en todas las regiones públicas y nubes nacionales.

La autenticación con Azure AD implica un proceso de dos pasos: autenticación y autorización. En primer lugar, se autentica la identidad de la entidad de seguridad y se devuelve un token de OAuth 2.0. Después, el token se pasa como parte de una solicitud al servicio Blob y se utiliza para autorizar el acceso al recurso especificado. Se pueden asignar uno o varios roles de Azure a la entidad de seguridad para determinar los permisos que tiene.

Las aplicaciones nativas y web pueden también autorizar el acceso a Queue service de Azure con Azure AD. Es posible solicitar un token de acceso y usarlo para autorizar las solicitudes. En resumen, la autorización de Azure AD proporciona seguridad superior y facilidad de uso sobre la autorización de clave compartida en el almacenamiento de Azure.
***

## Unidad 6
### Implementación del cifrado del servicio de almacenamiento

El servicio de Azure Storage ofrece una amplia gama de funcionalidades de seguridad para garantizar la protección de los datos almacenados en la nube. Todos los datos, incluidos los metadatos, escritos en Azure Storage se cifran automáticamente con Storage Service Encryption (SSE). Además, Azure Active Directory (Azure AD) y el control de acceso basado en rol (RBAC) son compatibles con Azure Storage para las operaciones de administración de recursos y las operaciones de datos. También se pueden establecer otros mecanismos de cifrado, como el cifrado de los discos de datos y del sistema operativo utilizados por Azure Virtual Machines mediante Azure Disk Encryption, y proteger los datos en tránsito entre una aplicación y Azure mediante el cifrado de cliente, HTTPS o SMB 3.0.

El cifrado de Azure Storage está habilitado para todas las cuentas de almacenamiento nuevas y existentes, y no se puede deshabilitar. Las cuentas de almacenamiento se cifran independientemente de su nivel de rendimiento o del modelo de implementación. Todas las opciones de redundancia de Azure Storage admiten el cifrado y se cifran todas las copias de una cuenta de almacenamiento. También se cifran todos los recursos de Azure Storage, incluidos los blobs, los discos, los archivos, las colas y las tablas. Además, el cifrado no afecta al rendimiento de Azure Storage y no hay ningún costo adicional para el cifrado.

Puede confiar en las claves administradas por Microsoft para el cifrado de la cuenta de almacenamiento o administrar el cifrado con sus propias claves. Si opta por administrar el cifrado con sus propias claves, puede especificar una clave administrada por el cliente que se use para cifrar y descifrar todos los datos de la cuenta de almacenamiento o una clave proporcionada por el cliente en las operaciones de Blob Storage. Existen diferentes opciones para el almacenamiento de claves y la responsabilidad de la rotación de claves. El acceso a las claves varía según la opción seleccionada.
***

## Unidad 7
### Configuración de directivas de retención de datos de blobs
Azure Blob Storage permite a los usuarios almacenar datos críticos en un estado WORM (escribir una vez, leer muchas) mediante el almacenamiento inmutable. Durante el intervalo de retención especificado por el usuario, los datos no pueden ser borrados ni modificados. Se pueden crear y leer blobs durante este período, pero no modificarlos ni eliminarlos. Las directivas de retención con duración definida se aplican a todos los niveles de Blob Storage y los usuarios pueden configurarlas a nivel de contenedor.

Los usuarios pueden establecer directivas de suspensión legal si el intervalo de retención no se conoce. Se pueden crear y leer blobs durante este período, pero no modificarlos ni eliminarlos. Cada suspensión legal está asociada a una etiqueta definida por el usuario que se usa como identificación para categorizar y describir el propósito de la suspensión.

Los usuarios pueden configurar las directivas de retención con duración definida y las etiquetas de suspensión legal a nivel de contenedor. Se aplican a todos los blobs del contenedor, tanto a los nuevos como a los existentes. Todos los contenedores incluyen un registro de auditoría de directiva que muestra los comandos de retención con duración definida y las etiquetas de suspensión legal asociadas con el contenedor. El registro de actividad de Azure muestra un registro más completo de todas las actividades del plano de control, mientras que los registros de recursos de Azure muestran las operaciones del plano de datos.

Es importante tener en cuenta que un contenedor puede tener una suspensión legal y una directiva de retención con duración definida al mismo tiempo. Todos los blobs de ese contenedor permanecen en estado inmutable hasta que se eliminan todas las suspensiones legales, aunque haya expirado el período de retención efectivo. Por el contrario, un blob permanece en estado inmutable hasta que expire el período de retención vigente, aunque se hayan eliminado todas las suspensiones legales.
***

## Unidad 8
### Configuración de la autenticación de Azure Files
La autenticación basada en identidades en Azure Files permite el acceso a recursos compartidos de archivos de Azure mediante Active Directory Domain Services (AD DS) local y Azure Active Directory Domain Services (Azure AD DS). Esta autenticación se puede aplicar a nivel de recurso compartido, directorio o archivo mediante el modelo de control de acceso basado en rol (RBAC), que permite la asignación de permisos a usuarios o grupos en Azure AD. Además, Azure Files admite la conservación, la herencia y la aplicación de las listas de control de acceso de Windows (DACL) al copiar datos a través de SMB entre los recursos compartidos de archivos existentes y los de Azure. 

Entre las ventajas de la autenticación basada en identidades destacan la posibilidad de ampliar la experiencia de acceso a recursos compartidos de archivos basado en identidades a la nube, la aplicación de un control de acceso granular y la realización de copias de seguridad de las ACL junto con los datos. Para habilitar la autenticación basada en identidades, se debe configurar el entorno del dominio y unir las máquinas a un dominio. Cuando se intenta acceder a los datos de recursos compartidos de archivos de Azure, la solicitud se envía a Azure AD DS para autenticar la identidad y, si es correcta, se devuelve un token de Kerberos que se utiliza para autorizar la solicitud sin que los recursos compartidos de archivos de Azure conserven las credenciales de Azure AD DS.
***

## Unidad 9
### Habilitación de la propiedad obligatoria de transferencia segura
La propiedad "Se requiere transferencia segura" se puede configurar en una cuenta de almacenamiento de Azure para aceptar solicitudes de conexiones seguras solamente. Cuando se requiere una transferencia segura, todas las solicitudes que se originan en una conexión no segura son rechazadas. Se recomienda que siempre se requiera una transferencia segura para todas las cuentas de almacenamiento. Al requerir una transferencia segura, se debe realizar una llamada a una operación de API REST de Azure Storage a través de HTTPS, y se rechaza cualquier solicitud realizada a través de HTTP.

Si se establece la propiedad obligatoria de transferencia segura, se produce un error al establecer conexión con un recurso compartido de archivos de Azure a través de SMB sin cifrado. Esto incluye conexiones no seguras realizadas a través de SMB 2.1, SMB 3.0 sin cifrado o algunas versiones del cliente SMB de Linux. La propiedad obligatoria de transferencia segura está habilitada de forma predeterminada al crear una cuenta de almacenamiento. Sin embargo, Azure Storage no admite HTTPS para nombres de dominio personalizados, por lo que esta opción no se puede aplicar cuando se usa un nombre de dominio personalizado.
***


