# Administración de controladores de dominio de AD DS y roles de FSMO

## Introducción

Conozca las tareas esenciales de administración y mantenimiento de controladores de dominio de Microsoft Azure Active Directory Domain Services (Azure AD DS), como su implementación, copia de seguridad y recuperación y administración de esquemas. Descubra sobre las consideraciones de diseño en cuanto al número óptimo, los roles y la ubicación de los controladores de dominio.

### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Implementar y mantener controladores de dominio de AD DS
- Describir el rol de catálogo global de AD DS y sus consideraciones de selección de ubicación
- Describir los roles de maestro de operaciones de AD DS, sus consideraciones de selección de ubicación y sus tareas de administración
- Describir los esquemas de AD DS y sus tareas de administración
***

## Unidad 2
### Implementación de controladores de dominio de AD DS

Se explica cómo implementar controladores de dominio de AD DS. Para ello, se deben instalar los archivos binarios necesarios para implementar el rol de controlador de dominio, y configurar el rol de AD DS a través del Asistente para configuración de Servicios de dominio de Active Directory. Al hacerlo, se deben proporcionar respuestas a una serie de preguntas sobre el nombre del sistema de nombres de dominio (DNS) de AD DS, el nivel funcional del bosque y del dominio, la opción de instalar el rol de DNS y de hospedar el catálogo global, entre otras.

En el caso de una instalación Server Core de Windows Server, donde no hay una interfaz gráfica de usuario, se pueden usar métodos alternativos para instalar los archivos del rol de controlador de dominio e instalar el propio rol de controlador de dominio, como Windows Admin Center, el Administrador del servidor, Windows PowerShell o las Herramientas de administración remota del servidor (RSAT).

Por último, si se necesita agregar un controlador de dominio en una ubicación remota o sucursal con una conexión de red lenta, no confiable o costosa, se puede crear una copia de seguridad de AD DS y realizar esta copia en la ubicación remota seleccionando la opción "Instalar desde medios" al ejecutar el Administrador del servidor. De esta manera, se reduce la cantidad de tráfico que se mueve a través del vínculo de la red de área extensa (WAN).
***


## Unidad 3
### Mantenimiento de controladores de dominio de AD DS

El mantenimiento de controladores de dominio de Active Directory (AD DS) es fundamental para garantizar la continuidad empresarial de los servicios de autenticación. Es recomendable que un dominio de AD DS tenga al menos dos controladores de dominio por sitio, lo que asegura la disponibilidad y el rendimiento. 

La copia de seguridad y restauración de los objetos de AD DS es esencial para mantener la confiabilidad de los datos de Active Directory. La característica de la Papelera de reciclaje de AD DS permite restaurar los objetos eliminados sin tiempo de inactividad. 

Para realizar una restauración de AD DS, se debe tener acceso total a los archivos del controlador de dominio y reiniciarlo en modo DSRM. Se pueden realizar dos tipos de restauración: no autoritativa, que revierte el controlador de dominio a una fecha anterior conocida y restauración autoritativa, que reemplaza la versión actual de los objetos en la base de datos.
***

## Unidad 4
### Administración del rol de catálogo global AD DS

El rol de catálogo global en AD DS es esencial al expandir un entorno de Active Directory a otras ubicaciones. El catálogo global es una copia parcial de solo lectura que admite búsquedas de todos los objetos de un bosque. Dentro de un solo dominio, la base de datos de AD DS de cada controlador de dominio contiene toda la información sobre todos los objetos de ese dominio. Sin embargo, solo un subconjunto de esta información se replica en los servidores de catálogo global de otros dominios del bosque.

El catálogo global no contiene todos los atributos de cada objeto. En cambio, mantiene el subconjunto de atributos que es más probable que sean útiles en las búsquedas entre dominios. En un bosque de varios dominios, la búsqueda en el catálogo global puede ser útil en muchas situaciones, como cuando un servidor de Exchange Server busca la cuenta de un destinatario o cuando los usuarios inician sesión en sus cuentas de Active Directory.

En un único dominio, se debe configurar todos los controladores de dominio para que tengan una copia del catálogo global. En bosques de varios dominios y varios sitios, a veces puede tener sentido limitar el número de controladores de dominio que hospedan el rol de catálogo global para reducir el volumen del tráfico de replicación. No obstante, se debe tener en cuenta que esta situación introduce una dependencia de la conectividad a otros sitios cuando se realizan consultas de catálogo global.

***

## Unidad 5
### Administración de maestros de operaciones de AD DS

La Administración de Maestros de Operaciones de AD DS es el proceso utilizado por Active Directory Domain Services (AD DS) para copiar datos entre controladores de dominio y solucionar conflictos simultáneos. AD DS utiliza un modelo de administración distribuido que permite a varios usuarios y aplicaciones aplicar cambios a objetos AD DS en diferentes controladores de dominio al mismo tiempo.

Los Maestros de Operaciones son los roles encargados de realizar operaciones que no son adecuadas para modelos de arquitectura multimaestro y se dividen en cinco: Maestro de Esquema, Maestro de Nomenclatura de Dominios, Maestro de Infraestructura, Maestro de RID y Maestro Emulador de PDC. Cada bosque tiene un Maestro de Nomenclatura de Dominios y un Maestro de Esquema, y cada dominio de AD DS tiene un Maestro RID, un Maestro de Infraestructura y un Emulador de Controlador de Dominio Principal (PDC). 

Es importante tener en cuenta que determinadas operaciones solo las puede realizar un rol específico en un controlador de dominio determinado.
***

## Unidad 6
### Administración de esquemas de AD DS

Un esquema de AD DS es el componente que define todos los atributos y clases de objeto que AD DS utiliza para almacenar los datos. Los objetos se usan como unidades de almacenamiento y se definen mediante las clases y atributos del esquema. Las clases constan de reglas que definen los atributos obligatorios y opcionales que pueden tener los objetos. 

El esquema de AD DS solo puede ser modificado por miembros del grupo administradores de esquema en el dominio raíz del bosque AD DS y cualquier cambio en el esquema se replica en todos los controladores de dominio del bosque. Es importante realizar pruebas antes de implementar cualquier cambio en el esquema, ya que los cambios afectan a todos los controladores de dominio y aplicaciones que usan AD DS. Además, el esquema de AD DS no admite eliminaciones.

***