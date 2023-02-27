# Implementación de objetos de directiva de grupo


## Introducción

Aprenda a implementar los objetos de directiva de grupo (GPO) en Active Directory Domain Services (AD DS) para Windows Server.

### Objetivos de aprendizaje. Después de completar este módulo, podrá:

- Describir los objetos de directiva de grupo.
- Describir la herencia y el ámbito de los objetos de directiva de grupo.
- Describir los objetos de directiva de grupo basados en dominio.
- Crear y configurar objetos de directiva de grupo.
- Explicar el almacenamiento de objetos de directiva de grupo.
- Describir las plantillas administrativas y el almacén central.
***

## Unidad 2
### Definición de objetos de directiva de grupo (GPO)

Los objetos de directiva de grupo (GPO) son herramientas administrativas utilizadas en los sistemas operativos Windows que permiten definir la configuración de forma centralizada y, posteriormente, aplicarla a uno o varios usuarios o equipos de una organización. 

- La configuración de una directiva se define en un objeto GPO, que puede enfocarse a un dominio, un sitio o una unidad organizativa. 
- Las directivas de grupo son útiles para configurar valores que los usuarios no pueden configurar, para estandarizar los entornos de escritorio en todos los equipos de una organización, para proporcionar seguridad adicional, entre otros fines. 
- Una configuración de directiva individual define una configuración específica, por ejemplo, una configuración que impide que un usuario acceda a las herramientas de edición del registro. 
- Las configuraciones de directiva pueden afectar a un usuario (directivas de usuario) o a un equipo (directivas de equipo). 
- Los objetos GPO se crean en la Administración de directivas de grupo, y el Editor de administración de directivas de grupo permite modificar los valores de configuración de un GPO.

### Para definir una configuración de directiva:

1. En el Editor de administración de directivas de grupo, busque la configuración de la directiva y, después, presione Entrar. Se abre el cuadro de diálogo Propiedades de la configuración de directiva.
2. Cambie el estado de la directiva a Habilitada o Deshabilitada. La mayoría de las configuraciones de directiva pueden tener tres estados: No configurada, Habilitada y Deshabilitada.
3. Si es necesario, configure los valores adicionales y, cuando haya finalizado, seleccione Aceptar.

### Para crear un GPO en un dominio:

1. En Administración de directivas de grupo, haga clic con el botón derecho o acceda al menú contextual del contenedor Objetos de directiva de grupo y, a continuación, seleccione Nuevo.
2. Para modificar los valores de configuración de un GPO, haga clic con el botón derecho o acceda al menú contextual del GPO y, a continuación, seleccione Editar. Al hacerlo, se abre el complemento Editor de administración de directivas de grupo.


***

## Unidad 3
### Implementación del ámbito y la herencia de los GPO

Los GPO (Objetos de Política de Grupo) son configuraciones que definen la política y la configuración de seguridad para usuarios y equipos en una organización de Active Directory. Para que un GPO se aplique a los usuarios o equipos, es necesario delimitar su ámbito vinculándolo a una unidad organizativa, sitio o dominio.

Además, es posible restringir aún más su ámbito mediante el uso de filtros de seguridad o WMI. Los filtros de seguridad especifican los grupos de seguridad o los objetos de usuario o equipo a los que el GPO debe aplicarse o no, mientras que los filtros WMI utilizan las características del sistema, como la versión del sistema operativo o el espacio libre en disco, para especificar el ámbito.

Los GPO se procesan en un orden jerárquico, comenzando con los GPO locales y continuando con los GPO vinculados a un sitio, dominio y unidad organizativa. En caso de conflicto entre dos valores de configuración, prevalecerá la última directiva aplicada.

Es importante tener en cuenta que si un GPO está vinculado a varios contenedores, éstos seguirán procesándolo si sus vínculos están habilitados. También es posible deshabilitar la configuración de equipo o usuario de un GPO determinado, y deshabilitar el vínculo de un contenedor para bloquear la aplicación del GPO en un dominio o unidad organizativa determinados.
***

## Unidad 4
### Definición de GPO basados en dominio

Los objetos de directiva de grupo (GPO) basados en dominio en AD DS permiten administrar la configuración de los usuarios y equipos de un dominio de forma centralizada. Al instalar AD DS, Windows Server crea dos GPO predeterminados: la Directiva predeterminada de dominio y la Directiva predeterminada de controladores de dominio.

La Directiva predeterminada de dominio está vinculada al dominio y se aplica a todos los usuarios autenticados sin ningún filtro WMI. Contiene la configuración de directiva que especifica las directivas de protocolo de autenticación de Kerberos versión 5, bloqueo de cuenta y contraseña. No se deben agregar configuraciones de directiva no relacionadas a este GPO. Si necesita configurar otros valores para aplicarlos en su dominio de forma exhaustiva, cree GPO adicionales que se vinculen al dominio.

La Directiva predeterminada de controladores de dominio se vincula a la unidad organizativa de los controladores de dominio y solo afecta a los controladores de dominio o a otros objetos de equipo que se encuentren en la unidad organizativa de controladores de dominio (Domain Controllers). Debe modificar los GPO vinculados a la unidad organizativa de controladores de dominio para implementar las directivas de auditoría y para asignar los derechos de usuario requeridos en los controladores de dominio.
***

## Unidad 5
### Creación y configuración de un GPO basado en dominio

Un GPO (Group Policy Object) es una herramienta de administración de directivas de grupo en Windows Server que permite configurar y controlar la configuración de seguridad, escritorio, aplicación, software, redirección de carpetas y configuraciones de red en los equipos cliente. 

Los nodos de configuración del equipo y de usuario contienen configuraciones de directivas que se aplican cuando se inicia el sistema operativo y cuando un usuario inicia sesión en un equipo. Los GPO se administran mediante la Consola de administración de directivas de grupo y el Editor de administración de directivas de grupo, y los cmdlets de Windows PowerShell también se pueden usar para administrarlos. Entre los cmdlets se encuentran New-GPO, New-GPOLink, Get-GPInheritance y Set-GPInheritance. Las directivas de grupo pueden aplicarse a un sitio, dominio o unidad organizativa específicos.
***

## Unidad 6
### Definición del almacenamiento de GPO

El almacenamiento de GPO (Directiva de Grupo) consta de dos componentes: el contenedor de GPO y la plantilla de GPO. El contenedor de GPO se encuentra en Active Directory y almacena metadatos de GPO como el GUID (identificador único global), versión del GPO y la información sobre cuándo se creó el GPO y cuántas veces se han modificado las configuraciones de usuario y equipo. La plantilla de GPO es una colección de archivos almacenados en SYSVOL de cada controlador de dominio de la ruta %SystemRoot%\SYSVOL\Domain\Policies\GPOGUID, donde GPOGUID es el GUID del contenedor de GPO. La plantilla de GPO contiene la configuración de la directiva.

Los cambios en la configuración de un GPO se guardan en SYSVOL y se replican en otros controladores de dominio. Cada GPO tiene un número de versión que se almacena como atributo de contenedor de GPO y en un archivo de texto llamado Group Policy GPO.ini en la carpeta de plantillas de GPO. Durante la actualización de la directiva de grupo, el cliente de directiva de grupo detecta si el número de versión del contenedor de GPO ha cambiado y si lo ha hecho, informa a las extensiones del lado cliente de que el GPO se ha actualizado.

El contenedor de GPO se replica mediante el agente de replicación de directorios (DRA) y se replica en cuestión de segundos en todos los controladores de dominio de un sitio y se replica entre los sitios en función de la configuración de replicación correspondiente. La plantilla de GPO en SYSVOL se replica mediante la replicación del sistema de archivos distribuido (DFS-R). Es posible que el contenedor de GPO y la plantilla de GPO no estén sincronizados durante un breve período de tiempo. Si el GPO se replica en un controlador de dominio antes que en el contenedor de GPO, los clientes no serán notificados acerca del nuevo GPO hasta que el contenedor de GPO se haya replicado.

## Unidad 7
### Definición de las plantillas administrativas

Las plantillas administrativas son archivos que proporcionan valores de configuración que se pueden modificar para controlar el entorno de un sistema operativo y la experiencia del usuario. Hay dos conjuntos de plantillas administrativas: 

las de configuración relacionada con el equipo y las de configuración relacionada con el usuario. Al configurar los valores en el nodo Plantillas administrativas del GPO, se realizan modificaciones en el Registro. Las plantillas administrativas tienen subnodos que corresponden a áreas específicas del entorno, como los componentes de red, del sistema y de Windows. Además, existen archivos .admx y .adml que almacenan toda la configuración y las descripciones de lenguaje respectivamente, para que cada administrador pueda revisar las descripciones de la directiva en su propio idioma.

Las empresas basadas en dominios pueden crear un almacén central para los archivos .admx a fin de acceder a ellos de forma centralizada y asegurarse de que la configuración sea siempre la misma.
***


