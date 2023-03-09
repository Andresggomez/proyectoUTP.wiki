# Configuración y administración de la seguridad de bases de datos SQL

## Introducción

Las bases de datos son los lugares más comunes para almacenar y procesar datos. La seguridad de la base de datos y los datos que incluye es necesaria para mantener seguras las soluciones de Azure. Con el cifrado de datos, el enmascaramiento de datos, los firewalls y la auditoría, puede proteger la base de datos de casi cualquier ataque.

### Escenario
Un ingeniero de seguridad usa características de Azure como Microsoft Defender for Cloud para SQL a fin de proteger datos valiosos. Trabajará en tareas como las siguientes:

1. Diseñar una implementación segura de base de datos SQL, incluida la autenticación, los firewalls y la auditoría.
2. Cifrar los datos de la base de datos y mientras están en tránsito.
3. Use Microsoft Defender for Cloud para SQL para mantener los datos seguros.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Configurar qué usuarios y aplicaciones tienen acceso a las bases de datos SQL.
* Bloquear el acceso a los servidores mediante firewalls.
* Detectar, clasificar y auditar el uso de los datos.
* Cifrar y proteger los datos mientras están almacenados en la base de datos.
***

## Unidad 2
### Habilitación de la autenticación de bases de datos SQL
Este artículo explica la importancia de la autenticación en bases de datos seguras, como la autenticación de SQL y la autenticación de Azure Active Directory. La autenticación de SQL implica el uso de una cuenta de usuario y una contraseña asociada para establecer una conexión con la base de datos. Por otro lado, la autenticación de Azure Active Directory permite a los usuarios enviar un nombre de cuenta de usuario y solicitar que el servicio use la información de credenciales almacenada en Azure Active Directory.

Además, se describe la diferencia entre inicios de sesión y usuarios en Azure SQL, donde una cuenta de usuario puede estar asociada a un inicio de sesión que está almacenado en la base de datos maestra o puede ser un nombre de usuario que está almacenado en una base de datos individual.

La autorización para acceder a los datos y realizar diversas acciones se administra con roles de base de datos y permisos explícitos. Se recomienda conceder a los usuarios los privilegios mínimos necesarios y utilizar una cuenta dedicada para autenticarse a fin de limitar los permisos concedidos a la aplicación y reducir los riesgos de actividad malintencionada.

En resumen, se recomienda usar la autenticación de Azure Active Directory para administrar identidades de usuarios de base de datos de forma centralizada y como alternativa a la autenticación de SQL Server.
***

## Unidad 3
### Configuración de firewalls de base de datos SQL
Para ayudar a proteger los datos, los firewalls de base de datos SQL impiden todo acceso al servidor de bases de datos, excepto a aquellos equipos a los que se haya concedido permiso. Para conceder acceso de forma selectiva a una de las bases de datos de Azure SQL Database, se deben crear reglas de nivel de base de datos para la base de datos necesaria. Además de las reglas de IP, el firewall también administra reglas de red virtual.

Cuando un equipo intenta conectarse al servidor de bases de datos desde Internet, el firewall comprueba primero la dirección IP de origen de la solicitud con las reglas de firewall de IP de nivel de base de datos para la base de datos que solicita la conexión. Si la dirección IP de la solicitud se encuentra dentro de uno de los intervalos especificados en las reglas de firewall de IP de nivel de base de datos, se concede la conexión a la base de datos SQL que contiene la regla. Si la dirección IP de la solicitud no está dentro de uno de los intervalos especificados en las reglas de firewall de IP de nivel de base de datos, el firewall comprueba las reglas de firewall de IP de nivel de servidor. Si la dirección IP de la solicitud está comprendida en uno de los intervalos especificados en las reglas de firewall de IP de nivel de servidor, se concede la conexión.

Para permitir que las aplicaciones de Azure se conecten a Azure SQL Database, las conexiones de Azure deben estar habilitadas. Las reglas de firewall de IP de nivel de servidor permiten a los clientes acceder a toda la Azure SQL Database, es decir, todas las bases de datos dentro del mismo servidor de base de datos SQL. Estas reglas se almacenan en la base de datos maestra.
***

## Unidad 4
### Habilitación y supervisión de la auditoría de bases de datos
La auditoría de bases de datos en Azure SQL Database y Azure Synapse Analytics realiza un seguimiento de eventos de base de datos y los escribe en un registro de auditoría en la cuenta de Azure Storage, el área de trabajo de Log Analytics o Event Hubs. 

La auditoría puede ayudar a mantener el cumplimiento de normativas, comprender la actividad de las bases de datos y conocer las discrepancias y anomalías que pueden indicar problemas en el negocio o infracciones de seguridad sospechosas. La configuración de la auditoría se puede hacer a nivel de servidor o de base de datos, y la directiva de servidor se aplica a todas las bases de datos existentes y recién creadas. 

Además, la auditoría se puede habilitar en la base de datos o el almacenamiento de datos sin cambiar los valores de configuración de la auditoría de servidor. La auditoría también proporciona informes preconfigurados y un panel para informar sobre la actividad de la base de datos y analizar los resultados.

## Unidad 5
### Implementación de la detección y clasificación de datos
El tema anterior trata sobre la implementación de la detección y clasificación de datos en Azure SQL Database, una funcionalidad avanzada que permite detectar, clasificar, etiquetar e informar sobre los datos confidenciales de las bases de datos. Esta funcionalidad puede ayudar a las organizaciones a cumplir con los estándares de privacidad de datos y los requisitos de cumplimiento normativo, así como a controlar el acceso y mejorar la seguridad de las bases de datos que contienen información altamente confidencial.

La clasificación de los datos permite a las organizaciones encontrar optimizaciones de almacenamiento que podrían no ser posibles cuando todos los datos tienen asignado el mismo valor. La clasificación (o categorización) de los datos almacenados por confidencialidad e impacto de negocio permite a las organizaciones determinar los riesgos inherentes a los datos. Una vez clasificados los datos, las organizaciones pueden administrarlos de manera que reflejen su valor interno, en lugar de tratarlos todos de la misma forma.

La clasificación de datos puede ofrecer ventajas como la eficiencia del cumplimiento, mejores formas de administrar los recursos de la organización y una migración a la nube más sencilla. Sin embargo, cuando las organizaciones deciden pasar a la nube, deben contemplar las reglas de clasificación de datos relativas a la retención de datos.

Los datos se encuentran en uno de estos tres estados: en reposo, en proceso y en tránsito. Los tres estados requieren soluciones técnicas únicas de clasificación de datos, pero los principios aplicados deben ser los mismos en todos ellos. Los datos clasificados como confidenciales deben mantenerse confidenciales cuando están en reposo, en proceso o en tránsito.

Los datos pueden ser además estructurados o no estructurados. Los procesos típicos de clasificación de los datos estructurados que se encuentran en bases de datos y hojas de cálculo son de menor complejidad, y se dedica menos tiempo a administrarlos en comparación con los datos no estructurados, como documentos, código fuente y correos electrónicos. Por lo general, las organizaciones tendrán más datos no estructurados que estructurados.

Es importante que las organizaciones administren la confidencialidad de los datos, independientemente de si los datos están estructurados o no estructurados. Cuando se implementa correctamente, la clasificación de datos ayuda a garantizar que los datos confidenciales o sensibles se administren con mayor supervisión que los recursos de datos considerados como de distribución pública.

Por último, el cifrado de datos en reposo es un paso obligatorio en lo que respecta a la privacidad de los datos, el cumplimiento y la soberanía de los datos. Se recomienda cifrar los discos para ayudar a proteger los datos y utilizar el cifrado para mitigar los riesgos relacionados con el acceso no autorizado a los datos. Azure Disk Encryption permite a los administradores de TI cifrar discos de infraestructura como servicio (IaaS) de Windows y discos de máquina virtual IaaS de Linux, y Azure Storage y Azure SQL Database cifran los datos en reposo de forma predeterminada. Azure Key Vault se puede utilizar para mantener el control de las claves que se usan para acceder a los datos y cifrarlos.
***

## Unidad 6
### Exploración de la evaluación de vulnerabilidad
La evaluación de vulnerabilidades de SQL es un servicio que permite detectar, realizar un seguimiento y corregir posibles puntos vulnerables en la base de datos para mejorar su seguridad de manera proactiva. Esta evaluación forma parte del paquete de funcionalidades avanzadas de seguridad de SQL llamado Advanced Data Security, y se puede acceder a ella y administrarla a través del portal central de este paquete.

El servicio de evaluación de vulnerabilidades utiliza una base de conocimiento de reglas para identificar vulnerabilidades de seguridad en la base de datos. Estas reglas se basan en los procedimientos recomendados de Microsoft y se centran en los problemas de seguridad que presentan mayores riesgos para la base de datos y sus datos. También cumplen con los requisitos de cumplimiento de los organismos reguladores.

Una vez que se completa la evaluación, el informe del examen se muestra automáticamente en Azure Portal y presenta una visión general del estado de seguridad, que incluye el número de problemas encontrados y sus respectivos niveles de gravedad. También incluye una instantánea de la configuración relacionada con la seguridad, como las entidades de seguridad y los roles de base de datos y sus permisos asociados.

Es posible personalizar un informe de evaluación de la seguridad estableciendo una línea de base aceptable de las configuraciones de permisos, las características y la configuración de la base de datos. Al revisar los resultados de la evaluación, se pueden marcar los resultados específicos como una línea de base aceptable en el entorno, y la evaluación de vulnerabilidades solo notificará las desviaciones con respecto a esa línea de base. De esta manera, se puede centrar la atención en los problemas relevantes.
***

## Unidad 7
### Habilitación de Defender para SQL (Advanced Threat Protection)
Microsoft Defender for Cloud para SQL, anteriormente conocido como Advanced Threat Protection (ATP), es una herramienta que permite detectar actividades anómalas que puedan indicar intentos inusuales y potencialmente peligrosos de acceder a bases de datos o de aprovecharse de ellas. ATP puede identificar posibles vulnerabilidades a la inyección SQL, acceso desde ubicaciones o aplicaciones inusuales, entidades de seguridad desconocidas y credenciales SQL por fuerza bruta.

ATP forma parte de la oferta de Advanced Data Security (ADS) de Microsoft y se puede acceder y administrar a través del portal central de ADS en SQL. Proporciona una capa adicional de seguridad para detectar y responder a posibles amenazas mediante alertas de seguridad sobre actividades inusuales.

Las alertas de ATP incluyen vulnerabilidad a la inyección SQL, potencial inyección de código SQL, acceso desde una ubicación inusual, acceso desde un centro de datos de Azure inusual, acceso desde una entidad de seguridad desconocida, acceso desde una aplicación potencialmente dañina y credenciales de SQL por fuerza bruta.

ATP se integra con Microsoft Defender for Cloud para detectar amenazas potenciales y responder a ellas a medida que se producen. De esta manera, ATP proporciona una mayor seguridad para las bases de datos y ayuda a prevenir ataques maliciosos.
***

## Unidad 8
### Configuración del enmascaramiento de datos dinámicos
El enmascaramiento dinámico de datos es una característica de protección de datos en SQL Database que oculta información confidencial en el conjunto de resultados de una consulta, sin modificar los datos de la base de datos en sí. Permite a los usuarios designar la cantidad de datos confidenciales que se revelarán con un impacto mínimo en el nivel de aplicación.

Para configurar una directiva de enmascaramiento dinámico de datos en Azure Portal, se selecciona la operación de enmascaramiento dinámico de datos en la hoja de configuración de SQL Database. La directiva de enmascaramiento dinámico de datos incluye la exclusión de usuarios de SQL del enmascaramiento, un conjunto de reglas que definen los campos designados para el enmascaramiento y la función de enmascaramiento que se va a usar, así como un conjunto de métodos que controlan la exposición de datos para diferentes escenarios.

El motor de recomendaciones de DDM (Dynamic Data Masking) marca determinados campos de la base de datos como campos potencialmente confidenciales que pueden ser buenos candidatos para el enmascaramiento. En la hoja de Enmascaramiento de datos dinámicos del portal, se pueden revisar las columnas recomendadas para la base de datos y agregar una máscara a una o más columnas para aplicar una máscara a estos campos. Cabe destacar que esta característica no se puede establecer mediante el portal para Azure Synapse.

En resumen, el enmascaramiento dinámico de datos es una herramienta importante para proteger los datos confidenciales en una base de datos. Permite a los usuarios controlar la exposición de datos a través de la configuración de reglas y funciones de enmascaramiento, y también proporciona recomendaciones sobre qué campos de la base de datos deben ser enmascarados.
***

## Unidad 9
### Implementar cifrado de datos transparente
El cifrado de datos transparente (TDE) es una herramienta que protege los datos en reposo en Azure SQL Database, Instancia administrada de Azure SQL y SQL de Synapse en Azure Synapse Analytics. TDE realiza cifrado y descifrado de la base de datos en tiempo real, copias de seguridad asociadas y archivos de registro de transacciones sin necesidad de cambiar la aplicación. TDE cifra todo el almacenamiento de una base de datos completa mediante una clave simétrica llamada clave de cifrado de base de datos (DEK). 

El protector de TDE es un certificado administrado por el servicio o una clave asimétrica almacenada en Azure Key Vault (cifrado de datos transparentes administrado por el cliente). En el caso de Azure SQL Database y Azure Synapse, el protector de TDE se establece en el nivel de servidor con SQL Server lógico y lo heredan todas las bases de datos asociadas a dicho servidor. En el caso de Instancia administrada de Azure SQL Database, el protector de TDE se establece en el nivel de instancia y lo heredan todas las bases de datos cifradas que se encuentran en dicha instancia. Microsoft también ofrece TDE administrado por el cliente (BYOK), donde el protector de TDE es una clave asimétrica administrada por el cliente almacenada en una instancia de Azure Key Vault que es propiedad del cliente y que este administra. 

El cifrado de datos transparente con integración de Azure Key Vault permite a los usuarios controlar la administración de claves, incluyendo rotaciones de claves, permisos del almacén de claves y copias de seguridad de claves. Key Vault ofrece una administración centralizada de claves, aprovecha los módulos de seguridad de hardware, y permite la separación de obligaciones entre la administración de las claves y de los datos.
***

## Unidad 10
### Implementar características de Always Encrypted
Always Encrypted es una característica de Azure SQL Database y SQL Server que permite cifrar información confidencial, como números de tarjetas de crédito o números de identificación nacionales, dentro de aplicaciones cliente sin revelar las claves de cifrado al motor de base de datos. Esto ofrece una separación entre los usuarios que poseen los datos y los que administran los datos, asegurando que los administradores de bases de datos u otros usuarios con altos privilegios pero no autorizados no puedan acceder a los datos cifrados.

Always Encrypted realiza cifrado transparente en las aplicaciones mediante un controlador instalado en el equipo cliente que cifra y descifra automáticamente la información confidencial en la aplicación cliente. Además, Always Encrypted admite dos tipos de cifrado: cifrado aleatorio y cifrado determinista. El cifrado determinista permite búsquedas de puntos, combinaciones de igualdad, agrupaciones e indexación en columnas cifradas, mientras que el cifrado aleatorio es más seguro pero evita estas operaciones.

Se pueden utilizar diferentes escenarios de uso con Always Encrypted, como clientes locales con datos en Azure o clientes y datos en Azure. En el primero, un cliente tiene una aplicación cliente local en su ubicación de la empresa que trabaja sobre la información confidencial almacenada en una base de datos hospedada en Azure. El cliente utiliza Always Encrypted y almacena claves de Always Encrypted en un almacén de claves de confianza hospedado localmente para asegurarse de que los administradores de la nube de Microsoft no tienen acceso a datos confidenciales. En el segundo, un cliente tiene una aplicación cliente hospedada en Microsoft Azure que trabaja sobre la información confidencial almacenada en una base de datos hospedada en Azure. Aunque Always Encrypted no proporciona un aislamiento completo de los datos ante los administradores de la nube, el cliente se beneficia de la reducción del área expuesta de ataque de seguridad, ya que los datos siempre se cifran en la base de datos.
***

## Unidad 11
### Implementación de Always Encrypted
Always Encrypted es una técnica de cifrado que protege los datos en reposo en una base de datos SQL Server. La implementación implica la generación de claves maestras y de cifrado de columna, la creación de metadatos clave y la configuración de propiedades de cifrado para las columnas seleccionadas o el cifrado de los datos en esas columnas. Las claves se almacenan en almacenes de claves de confianza externos, como el almacén de claves de Azure o el almacén de certificados de Windows. Para acceder a los datos cifrados, se requiere un controlador de cliente habilitado para Always Encrypted que colabora con el motor de base de datos para cifrar y descifrar los datos. El controlador interactúa con un proveedor de almacén de claves maestras de columna para acceder a las claves necesarias.
