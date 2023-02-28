# Implementación y administración de Servicios de certificados de Active Directory


## Introducción

Obtenga información sobre los conceptos y las tareas de administración de los Servicios de certificados de Active Directory (AD CS), incluidos los tipos de entidades de certificación (CA), el proceso de emisión y revocación de certificados y el establecimiento de confianzas de certificados.
***
### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Identificar el propósito de la PKI y los componentes de AD CS.
- Identifique los tipos de entidades de certificación de AD CS y el proceso de implementación.
- Administrar la inscripción de certificado.
- Administrar la revocación de certificados.
- Administrar las confianzas de certificados.

## Unidad 2
### Exploración de los aspectos básicos de PKI y AD CS

PKI es una tecnología de protección de datos y comunicaciones empresariales que se basa en la emisión y el intercambio de certificados digitales. Para implementar su propia infraestructura de certificación, puede usar el rol de Windows Server de AD CS, que proporciona los componentes necesarios para una solución PKI completa. 

Estos componentes incluyen una entidad de certificación para emitir y revocar certificados, así como servicios adicionales como la inscripción web de entidad de certificación, el servicio de respuesta en línea, el servicio de inscripción de dispositivos de red y el servicio web de inscripción de certificados y directivas de inscripción de certificados. AD CS le permite implementar su propia jerarquía de entidades de certificación para proteger los datos y las credenciales de identificación de usuarios y equipos dentro y fuera de su organización.
***

## Unidad 3
### Diseño e implementación de AD CS

AD CS (Active Directory Certificate Services) es una función de Windows Server que permite a una organización establecer su propia infraestructura de PKI (Public Key Infrastructure) para emitir y administrar certificados digitales. El diseño de la entidad de certificación interna es un paso importante en la implementación de AD CS.

Antes de implementar AD CS, es necesario diseñar la jerarquía de CA. Es recomendable crear una jerarquía de CA de dos niveles, con la CA raíz en el nivel superior y una CA emisora subordinada en el segundo nivel. En algunos casos, es posible utilizar una única CA raíz. Las jerarquías de CA con varias entidades de certificación de directivas o confianza entre certificados son más complejas.

AD CS permite implementar dos tipos de entidades de certificación: independiente y empresarial. Las entidades de certificación empresariales requieren AD DS para proporcionar funcionalidades adicionales, como la inscripción automática. Los usuarios pueden solicitar certificados a través de la inscripción manual, una inscripción web, una inscripción automática, una inscripción en nombre del usuario y los servicios web. La CA puede emitir certificados o denegar la emisión automáticamente, en función de una configuración personalizada.
***

## Unidad 4
### Administración de la inscripción de certificado

Se explica que un certificado es un archivo pequeño que contiene información sobre su propietario, incluyendo un par de claves (pública y privada) que se usan en procesos de validación de identidades, firmas digitales y cifrado. Además, se habla de las plantillas de certificado, que definen cómo los usuarios y dispositivos pueden solicitar y usar certificados. 

La CA utiliza AD DS para almacenar las plantillas que configura y proporciona plantillas para usuarios y equipos. Se pueden asignar permisos a las plantillas de certificado y se pueden aplicar otras modificaciones mediante la duplicación de plantillas predefinidas. Se describen las cuatro versiones de plantillas de certificado que admite la CA en AD CS de Windows Server 2019.
***

## Unidad 5
### Administración de revocación de certificados

La revocación de certificados es un proceso importante en la administración del ciclo de vida de los certificados para mitigar el riesgo de seguridad. Consiste en deshabilitar la validez de un certificado y publicar su huella digital en la CRL correspondiente. 

El proceso de revocación implica revocar el certificado, publicar una CRL y comprobar el estado de revocación de un certificado mediante la consulta de la CA emisora y la ubicación del CDP correspondiente. Los sistemas operativos modernos admiten esta funcionalidad a través de CryptoAPI. 

También se puede utilizar un servicio de Respondedor en línea para comprobar el estado de revocación de los certificados de manera más eficiente. Los clientes acceden a los Respondedores en línea para buscar las CRL y determinar el estado del certificado solicitado. Se pueden implementar varios Respondedores en línea para distribuir las solicitudes de revocación de CA.
***

## Unidad 6
### Administración de las confianzas de certificados

El uso de certificados es fundamental para proteger y validar la autenticidad y otras tareas relacionadas con la seguridad. Para que un certificado sea efectivo, cada usuario, dispositivo o aplicación que lo use debe confiar en la CA que lo emitió. 

Existen tres tipos de certificados: internos de una entidad de certificación organizativa, externos de una entidad de certificación pública y autofirmados. 

Para que los dispositivos de grupo de trabajo confíen en la CA raíz de la empresa, se puede obtener el certificado de la carpeta Entidades de certificación raíz de confianza en un equipo unido a un dominio e importarlo en la misma carpeta de los dispositivos. 

Los certificados y las confianzas de certificados se pueden administrar en Windows mediante varias herramientas, como Windows Admin Center, Microsoft Management Console y Windows PowerShell. 

También se puede crear un certificado autofirmado con fines de prueba utilizando el cmdlet de Windows PowerShell New-SelfSignedCertificate.
***