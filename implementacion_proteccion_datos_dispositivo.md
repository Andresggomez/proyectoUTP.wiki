# Implementación de la protección de datos del dispositivo

## Introducción
Una de las tareas clave para el administrador de escritorio moderno es administrar la protección de datos en todos los tipos de dispositivos, ademas Windows Information Protection (WIP) es un conjunto de tecnologías que protegen a su organización frente a pérdidas de datos accidentales o malintencionadas, sin cambios significativos en el entorno o las aplicaciones empresariales, en este modulo se describe cómo puede usar Intune para crear y administrar directivas de WIP que administran esta protección.

### Objetivos: Después de este módulo, podrá hacer lo siguiente

* Describir Windows Information Protection
* Planear el uso de Windows Information Protection
* Implementar y usar Windows Information Protection
* Describir el Sistema de cifrado de archivos (EFS)
* Describir BitLocker

## Unidad 2 : Exploración de Windows Information Protection

La exploración de Windows Information Protection (WIP) se centra en abordar los desafíos de proteger los datos en entornos empresariales modernos. La colaboración entre usuarios internos y externos, así como la proliferación de dispositivos BYOD, han aumentado el riesgo de pérdida accidental o malintencionada de datos.

Tradicionalmente, las empresas han utilizado sistemas de control de acceso basados en autenticación y autorización para proteger los datos. Sin embargo, estos sistemas no evitan que los usuarios autorizados compartan accidentalmente archivos o envíen datos en correos electrónicos, lo que ha llevado al desarrollo de sistemas de prevención de pérdida de datos (DLP).

Un sistema DLP detecta y controla automáticamente los datos que deben protegerse, utilizando reglas para identificar y clasificar los datos sensibles. Las aplicaciones de software, como Microsoft Exchange o Microsoft SharePoint, examinan los datos en busca de coincidencias con las reglas y aplican las acciones correspondientes. Sin embargo, el desafío radica en equilibrar la protección de datos sin obstaculizar el flujo de trabajo de los usuarios.

Para abordar la protección de datos fuera del entorno empresarial, se utilizan sistemas basados en Information Rights Management (IRM). Estos sistemas hacen que la protección sea parte inherente de los documentos, permitiendo a los empleados determinar el nivel de protección que se debe aplicar. Los sistemas IRM requieren la configuración de entornos de cliente y servidor, y las reglas de protección se procesan al abrir un documento en la aplicación cliente.

Sin embargo, ni los sistemas IRM ni los DLP son suficientes cuando un empleado sale de la organización con un dispositivo personal. En estos casos, la mejor opción es eliminar los datos de la organización del dispositivo personal. Los sistemas de protección implementados en la plataforma Microsoft 365 permiten crear reglas basadas en las aplicaciones que pueden acceder a los datos de la organización, lo que brinda un mayor control sobre la seguridad de los datos.

Azure Rights Management (Azure RMS) amplía la protección de los datos más allá del dispositivo de un usuario mediante la integración con WIP, que es parte de Azure Information Protection. Intune permite controlar las acciones de los usuarios con datos protegidos, incluso fuera del entorno organizativo.

En resumen, la exploración de Windows Information Protection se enfoca en abordar los desafíos de proteger los datos en entornos empresariales modernos. Los sistemas DLP y IRM ofrecen diferentes enfoques para proteger los datos y controlar su acceso, y la integración con otras soluciones, como Azure RMS y Microsoft 365, amplía la protección más allá de los dispositivos y el entorno organizativo.


## Unidad 3: Planeamiento de Windows Information Protection

El planeamiento del uso de Windows Information Protection (WIP) en una organización es crucial para abordar deficiencias en sistemas DLP e IRM, y también permite explorar enfoques innovadores para la administración de datos.

WIP ofrece diversas ventajas que ayudan a proteger los datos empresariales y abordar desafíos comunes, como:

Separación entre datos personales y corporativos: WIP evita que los usuarios tengan que elegir qué aplicación usar para cada tipo de dato, proporcionando una separación clara.

Protección adicional para aplicaciones de línea de negocio: Es posible agregar protección a las aplicaciones sin necesidad de modificarlas.

Capacidad de realizar un borrado selectivo: WIP permite eliminar los datos corporativos de un dispositivo sin afectar los datos personales.

Informes de auditoría: Proporciona la capacidad de realizar un seguimiento de problemas de directivas y acciones tomadas en respuesta a infracciones, así como generar informes sobre estos eventos.

Además, WIP se integra con sistemas de administración de dispositivos móviles como Intune y Endpoint Configuration Manager, ofreciendo las siguientes ventajas:

Cifrado de datos en un dispositivo: WIP cifra los datos corporativos en un dispositivo, incluso si este es de propiedad personal, al copiar o descargar datos de la organización desde SharePoint, Microsoft OneDrive u otras ubicaciones.

Control de aplicaciones con acceso a datos corporativos: Permite controlar qué aplicaciones tienen acceso a los datos de la organización, con funcionalidades más limitadas para aquellas que no están en la lista de aplicaciones permitidas.

Aplicaciones mejoradas para trabajar con datos personales y corporativos: Algunas aplicaciones, como Word, detectan automáticamente cuando un archivo contiene datos corporativos que deben estar protegidos por WIP, manteniendo dicha protección al guardar el archivo localmente o en medios extraíbles.

Prevención del uso de aplicaciones y servicios personales: Se evita el uso accidental de aplicaciones personales para almacenar datos de la organización, así como la copia de datos desde aplicaciones permitidas a redes sociales u otros servicios no autorizados.

Eliminación de datos corporativos en dispositivos perdidos, robados o de exempleados: Permite eliminar los datos de la organización y cancelar la inscripción de dispositivos en Intune, incluyendo dispositivos personales, especialmente en casos de pérdida, robo o cuando un empleado deja la organización. Esto no afecta a los datos personales del usuario.

En resumen, el planeamiento del uso de Windows Information Protection (WIP) en una organización permite abordar desafíos comunes en la protección de datos y explorar enfoques innovadores para la administración de datos, ofreciendo una separación clara entre datos personales y corporativos, protección adicional para aplicaciones y la capacidad de realizar borrados selectivos. Además, la integración con sistemas de administración de dispositivos móviles proporciona un mayor control y seguridad en diferentes escenarios.

## Unidad 4: Implementación y uso de Windows Information Protection
La implementación y uso de Windows Information Protection (WIP) implica cifrar automáticamente los datos de la organización en dispositivos locales y especificar las aplicaciones de confianza que pueden acceder y manipular esos datos. Al crear una directiva de WIP, se pueden establecer diferentes modos de protección para administrar el acceso a los datos.

**Los modos de protección de WIP incluyen:**

1. Bloquear u ocultar invalidaciones: Impide que los empleados realicen acciones de uso compartido de datos cuando la directiva las bloquee.

2. Permitir invalidaciones: Advierte a los empleados cuando realizan una acción potencialmente arriesgada, pero pueden optar por completarla. Se registra la acción en el registro de auditoría.

3. Silencioso: Similar al modo Permitir invalidaciones, pero solo registra las acciones que un empleado puede invalidar en el registro de auditoría. Las acciones bloqueadas siguen bloqueadas.

4. Desactivado: WIP está desactivado y no protege los datos.

**Para implementar una directiva de WIP utilizando Intune, se deben seguir los siguientes pasos:**

1. Iniciar sesión en el Centro de administración del Administrador de puntos de conexión de Microsoft.

2. Seleccionar Aplicaciones > Directivas de protección de aplicaciones.

3. Agregar una directiva y asignarle un nombre.

4. Seleccionar Windows 10 y versiones posteriores como plataforma.

5. Establecer las aplicaciones protegidas y las aplicaciones exentas.

6. Configurar la identidad corporativa para identificar los datos de la organización.

7. Definir el perímetro de red agregando límites de red que especifiquen dónde pueden encontrar y enviar datos corporativos las aplicaciones.

8. Cargar un certificado del Agente de recuperación de datos (DRA) para permitir el descifrado de datos en caso de pérdida o revocación de la clave de cifrado.

Además, es posible agregar aplicaciones permitidas y exentas, configurar la identidad corporativa, definir la red perimetral y ajustar otras configuraciones opcionales relacionadas con WIP, como revocar claves de cifrado al anular la inscripción, mostrar la superposición del icono de WIP, usar Azure RMS para WIP y usar Windows Hello para empresas como método de inicio de sesión.

En resumen, la implementación y uso de Windows Information Protection implica cifrar y proteger los datos de la organización en dispositivos locales, establecer políticas de acceso y configurar opciones adicionales para garantizar la seguridad de los datos corporativos.

## Unidad 5: Exploración del Sistema de cifrado de archivos en el cliente Windows
El Sistema de cifrado de archivos (EFS) es una herramienta de cifrado integrada en los sistemas Windows que permite cifrar y descifrar archivos de manera transparente. Utiliza algoritmos criptográficos avanzados y está integrado en el sistema de archivos NTFS. A través de la funcionalidad Windows Information Protection, también se puede simular en volúmenes que utilizan el sistema de archivos FAT32.

EFS utiliza criptografía de clave pública para cifrar archivos, obteniendo las claves del certificado EFS de un usuario. Estos certificados se pueden obtener de una entidad de certificación (CA) o generarse localmente en el sistema. La administración adecuada de los certificados es crucial para asegurar el acceso a los datos cifrados.

Es importante emitir un certificado para un Agente de recuperación de datos (DRA) antes de utilizar EFS en una organización. El DRA puede descifrar cualquier archivo cifrado de la organización en caso de que un usuario no pueda o no desee descifrarlo.

EFS funciona mediante el uso de una clave simétrica que se cifra con la clave pública del usuario y se almacena en el encabezado del archivo. La clave privada del usuario es necesaria para el descifrado del archivo. Si se pierde o daña la clave privada, es posible que no se pueda descifrar el archivo, a menos que se haya implementado un agente de recuperación de datos o se haya realizado una copia de seguridad del certificado.

Es importante tener en cuenta que los archivos cifrados por EFS no permanecen cifrados al atravesar la red, a menos que se utilicen protocolos como WebDAV o IPsec.

En Windows 10, se han agregado nuevas características a EFS, como la compatibilidad con el almacenamiento de claves privadas en tarjetas inteligentes, el Asistente para volver a especificar la clave del Sistema de cifrado de archivos para migrar certificados existentes, la configuración de directivas de grupo para controlar y configurar EFS de manera centralizada, y el cifrado por usuario de archivos sin conexión.

En caso de pérdida o robo de un dispositivo, se puede utilizar la función de borrado selectivo para revocar la clave de EFS y proteger los archivos almacenados en ese dispositivo.

En resumen, EFS es una herramienta integrada en Windows que permite el cifrado de archivos para proteger su confidencialidad. Sin embargo, es importante administrar adecuadamente los certificados y las claves privadas para asegurar el acceso a los datos cifrados.

## Unidad 6: Exploración de BitLocker

BitLocker es una característica de seguridad en Windows que proporciona protección para el sistema operativo y los datos almacenados en un volumen. Su objetivo principal es cifrar los datos para asegurar que permanezcan protegidos incluso si el equipo es perdido, robado o manipulado de manera inapropiada. BitLocker está diseñado para abordar las amenazas de robo de datos y exposición de equipos.

Proporciona dos funciones principales: protección de datos sin conexión y comprobación de integridad del sistema. En cuanto a la protección de datos sin conexión, BitLocker cifra todos los datos almacenados en el volumen del sistema operativo y los volúmenes de datos configurados, incluyendo el sistema operativo, los archivos de hibernación y paginación, aplicaciones y datos de la aplicación. También ofrece protección para aplicaciones de terceros al instalarlas en un volumen cifrado.

En cuanto a la comprobación de integridad del sistema, BitLocker utiliza un chip TPM (Trusted Platform Module) en la placa base del equipo para garantizar la integridad de los componentes de arranque utilizados por el sistema operativo en las etapas iniciales del proceso de inicio. Bloquea los volúmenes protegidos por BitLocker, lo que significa que permanecen protegidos incluso si alguien manipula el equipo cuando el sistema operativo no está en ejecución. Si se detecta alguna alteración, BitLocker bloquea el sistema y proporciona un proceso de recuperación sencillo.

Es importante destacar que BitLocker y EFS (Encrypting File System) son tecnologías de cifrado, pero con propósitos diferentes. BitLocker cifra volúmenes completos o discos, mientras que EFS se enfoca en proteger archivos y carpetas individuales. BitLocker no requiere certificados de usuario, protege el sistema operativo de modificaciones y cifra dispositivos de almacenamiento fijos. Por otro lado, EFS requiere certificados de usuario, no protege el sistema operativo de modificaciones y cifra archivos específicos.

Además, BitLocker To Go es una extensión de BitLocker que permite cifrar dispositivos de almacenamiento extraíbles como unidades flash USB. Los usuarios pueden activar BitLocker To Go desde el Explorador de archivos y elegir un método de desbloqueo, como contraseña o tarjeta inteligente.

Para una administración centralizada de BitLocker, Microsoft BitLocker Administration and Monitoring (MBAM) es una herramienta recomendada. MBAM facilita la administración y soporte de BitLocker y BitLocker To Go en toda la organización, permitiendo automatizar el proceso de cifrado, determinar el estado de cumplimiento, brindar informes y administración centralizada, y facilitar la recuperación de BitLocker.

En resumen, BitLocker es una herramienta de cifrado integrada en Windows que protege el sistema operativo y los datos almacenados en un volumen. Proporciona protección sin conexión, comprobación de integridad del sistema y es compatible con dispositivos de almacenamiento extraíbles a través de BitLocker To Go. MBAM ofrece una administración centralizada y funciones avanzadas para el despliegue y soporte de BitLocker en una organización.


