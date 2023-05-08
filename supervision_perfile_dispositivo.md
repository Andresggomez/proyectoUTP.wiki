# Supervisión de perfiles de dispositivo

## Introducción
En una organización, es común tener varios perfiles creados con distintos fines y algunos dispositivos pueden tener varios perfiles asignados en función de criterios específicos. Es importante que los administradores realicen un seguimiento de estas asignaciones y se aseguren de que se aplican con precisión. También es crucial identificar y resolver los conflictos que puedan surgir entre los perfiles. En este módulo, los estudiantes aprenderán a utilizar scripts de PowerShell dentro de directivas para automatizar acciones, ejecutarlas y supervisarlas en dispositivos.


### Objetivos: Después de este módulo, podrá hacer lo siguiente

* Supervisión de las asignaciones de perfiles
* Comprender cómo se sincronizan los perfiles y cómo forzar manualmente la sincronización
* Use PowerShell para ejecutar y supervisar scripts en dispositivos.

## Unidad 2: Supervisión de perfiles de dispositivo en Intune
Intune ofrece características para supervisar y administrar perfiles de configuración de dispositivos. 

Para ver los perfiles existentes, vaya a **Dispositivos>Monitor>Estado de la asignación**. Puede ver detalles de un perfil específico, incluyendo el estado de la asignación de dispositivos y usuarios. 

También puede cambiar las propiedades del perfil, asignaciones y ver el estado del dispositivo y del usuario. Para ver conflictos, vaya a Dispositivos>Todos los dispositivos y seleccione una configuración de directiva que cause un conflicto. A continuación, podrá ver todos los perfiles que contienen esa configuración y corregir el conflicto.


## Unidad 3: Administrar la sincronización de dispositivos en Intune
La sincronización de dispositivos en Intune es esencial para actualizarlos con las últimas directivas y acciones. La acción de Sincronizar dispositivo registra inmediatamente el dispositivo seleccionado en Intune y le asigna las acciones pendientes. Esto ayuda a validar y solucionar problemas de directivas sin tener que esperar al siguiente registro programado. 

Para sincronizar un dispositivo, seleccione el dispositivo en la lista de dispositivos administrados, seleccione "Más" y luego "Sincronizar". Para verificar el estado de la acción de sincronización, seleccione "Dispositivos", "Supervisar" y "Acciones de dispositivo".

Categoría de directiva | Descripción
-- | --
Directivas de configuración | Permiten administrar características y configuraciones de seguridad en dispositivos, incluyendo el acceso a los recursos de la empresa. Se crean a través de perfiles de dispositivo de Intune.
Directivas de cumplimiento | Definen reglas y valores de configuración que deben cumplirse en un dispositivo para que se considere conforme a las directivas de acceso condicional. También se usan para supervisar y corregir problemas de compatibilidad.
Directivas de acceso condicional | Ayudan a proteger el correo electrónico y otros servicios basados en condiciones específicas establecidas.
Directivas de inscripción de dispositivos corporativos | Permiten la inscripción de dispositivos iOS de empresa con el programa de inscripción de dispositivos (DEP) de Apple o la herramienta Apple Configurator.

Cuando se implementa una directiva o aplicación en Intune, el servicio comienza a notificar inmediatamente al dispositivo para que se conecte. Normalmente, este proceso tarda menos de cinco minutos. Si el dispositivo no se conecta para recibir la directiva después de la primera notificación, Intune realizará tres intentos adicionales. Si el dispositivo no puede recibir las notificaciones (por ejemplo, si está apagado o no está conectado a una red), obtendrá la directiva en la próxima conexión programada con el servicio Intune.

La frecuencia de inserción en el repositorio varía según la plataforma. Para iOS y macOS, la frecuencia de inserción en el repositorio es cada 6 horas, mientras que para Android y Windows 11 es cada 8 horas. Sin embargo, si el dispositivo se ha inscrito recientemente, la frecuencia de inserción en el repositorio es más frecuente. Por ejemplo, para iOS y macOS, la frecuencia de inserción en el repositorio es cada 15 minutos durante 6 horas y, después, cada 6 horas.

Además, los usuarios pueden abrir la aplicación del Portal de empresa y sincronizar el dispositivo para buscar la directiva inmediatamente en cualquier momento. Esto permite validar y solucionar problemas de directivas sin tener que esperar a la próxima conexión programada con el servicio Intune.

## Unidad 4 : Administración de dispositivos en Intune mediante scripts

La extensión de administración de Intune permite cargar scripts de PowerShell en dispositivos Windows y scripts de shell para dispositivos macOS. Estos scripts pueden proporcionar capacidades específicas para los dispositivos y pueden ejecutarse en función de las necesidades de la organización.

Para crear una directiva de un script de PowerShell para Windows, se deben seguir los siguientes pasos en el centro de administración de Microsoft Intune: seleccionar Dispositivos, luego Directiva, Scripts, Agregar y, por último, Windows 10 y versiones posteriores. En la configuración de script, se deben proporcionar la ubicación del script, las credenciales de inicio de sesión, la comprobación de firma del script y el tipo de host de PowerShell. Después, se deben configurar las etiquetas de ámbito y las asignaciones para el script.

Para crear una directiva de script de shell para macOS, se usan los mismos pasos que para crear una directiva de script de PowerShell, pero se debe seleccionar macOS después de elegir Agregar. En la configuración de script de macOS, se deben proporcionar la ubicación del script, las credenciales de inicio de sesión, la ocultación de notificaciones de scripts, la frecuencia de ejecución del script y el número máximo de reintentos en caso de error del script. Después, se deben configurar las etiquetas de ámbito y las asignaciones para el script.

Es importante tener en cuenta los requisitos previos para utilizar la extensión de administración de Intune, como la versión del sistema operativo y la inscripción automática de MDM en Azure AD. También se debe considerar la asignación del script a los grupos de seguridad de dispositivos o usuarios de Azure AD, según sea necesario.