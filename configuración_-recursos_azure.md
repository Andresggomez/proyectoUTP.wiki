# Configuración de los recursos de Azure con herramientas

## Introducción

**Escenario
** : Los administradores de Azure usan herramientas para interactuar con el entorno en la nube y completar tareas como las siguientes:

 - Implementar decenas o cientos de recursos a la vez.
 - Configuración de servicios individuales mediante scripts.
 - Ver informes enriquecidos relativos al uso, el mantenimiento, los costos y mucho más.
 - Debe seleccionar y usar una opción de herramientas. 
    - Las opciones pueden ser:
        - Azure Portal
        - Azure PowerShell
        - CLI de Azure 
        - Azure Cloud Shell.

### Aptitudes evaluadas : 
Estas herramientas administrativas no se prueban directamente en el [Examen AZ-104: Microsoft Azure Administrator](https://learn.microsoft.com/es-es/learn/certifications/exams/az-104). Sin embargo, pueden usarse durante las pruebas basadas en el rendimiento.

### Objetivos de aprendizaje
. En este módulo, aprenderá a lo siguiente:

- Administrar recursos con Azure Portal.
- Administrar recursos con Azure Cloud Shell.
- Administrar recursos con Azure PowerShell.
- Administrar recursos con la CLI de Azure.
***

## Unidad 2

### Uso de Azure Portal

Azure Portal le permite crear, administrar y supervisar todos los elementos, desde aplicaciones web simples hasta aplicaciones complejas en la nube en una única consola unificada. Puede acceder al portal [hacer clik en este link](https://portal.azure.com/)

- Buscar recursos, servicios y documentos.
- Administrar recursos.
- Crear paneles y favoritos personalizados.
- Acceder a Cloud Shell.
- Recibir notificaciones.
- Vincula a la documentación de Azure.

***

## Unidad 3
### Uso de Azure Cloud Shell

Azure Cloud Shell es una herramienta interactiva en la nube para administrar recursos de Azure. Permite elegir entre una experiencia de Bash para usuarios de Linux y PowerShell para usuarios de Windows. Ofrece una experiencia de línea de comandos basada en explorador, con un editor de texto gráfico integrado y autenticación automática. 

Es temporal, se ejecuta en un host temporal y se asigna a un equipo por cuenta de usuario. También requiere un grupo de recursos, una cuenta de almacenamiento y un recurso compartido de archivos de Azure, y utiliza el mismo recurso compartido para Bash y PowerShell. Se establecen los permisos como usuario de Linux normal en Bash.

***

## Unidad 4
### Uso de Azure PowerShell

Azure PowerShell es un módulo que se agrega a Windows PowerShell o PowerShell Core, y permite la administración de recursos de Azure. Para utilizarlo, se emiten comandos específicos de Azure en PowerShell. Azure PowerShell está disponible tanto en Azure Cloud Shell como en una instalación local en diferentes sistemas operativos. 

También está disponible en modo interactivo o de scripting, y contiene cientos de cmdlets para controlar diferentes aspectos de los recursos de Azure, como grupos de recursos, almacenamiento, máquinas virtuales, Azure AD, contenedores y aprendizaje automático, entre otros. El módulo de Azure PowerShell se llama formalmente "Az".

***

## Unidad 5
### Uso de CLI de Azure

Guarde como marcador la [referencia de la CLI de Azure](https://learn.microsoft.com/es-es/cli/azure/).

La CLI de Azure es un programa de línea de comandos que permite conectarse a Azure y administrar recursos mediante comandos. Puede usarse en Linux, macOS y Windows y ejecutar comandos interactivamente o mediante scripts. La CLI de Azure es compatible con una gran cantidad de recursos, como grupos de recursos, almacenamiento, máquinas virtuales, Azure AD, contenedores y aprendizaje automático. 

Los comandos de la CLI están estructurados en grupos y subgrupos para cada servicio suministrado por Azure. Para encontrar comandos específicos, se puede usar el comando az find o el argumento --help para obtener información detallada sobre el comando y subgrupos disponibles.

***



