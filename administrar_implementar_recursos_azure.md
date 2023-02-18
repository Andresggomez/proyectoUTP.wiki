# Descripción de las características y herramientas para administrar e implementar recursos de Azure

## Introducción

En este módulo, se presentarán características y herramientas para administrar e implementar recursos de Azure. Obtendrá información sobre Azure Portal (una interfaz gráfica para administrar recursos de Azure), la línea de comandos y las herramientas de scripting que ayudan a implementar o configurar recursos. También obtendrá información sobre los servicios de Azure que le ayudan a administrar el entorno local y multinube desde Azure.

Objetivos de aprendizaje
Después de completar este módulo, podrá:

 - Describir Azure Portal
 - Describir Azure Cloud Shell, incluida la CLI de Azure y Azure PowerShell
 - Describir el propósito de Azure Arc
 - Describir las plantillas de Azure Resource Manager (ARM) y Azure ARM

***

## Unidad 2

En resumen, Azure proporciona varias herramientas para interactuar con el entorno de Azure, incluyendo Azure Portal, Azure PowerShell, y la interfaz de la línea de comandos (CLI) de Azure. 

Azure Portal es una consola unificada basada en web que permite administrar la suscripción de Azure mediante una interfaz gráfica de usuario. Azure Cloud Shell es una herramienta de Shell basada en explorador que permite crear, configurar y administrar recursos de Azure mediante un Shell que admite tanto Azure PowerShell como la CLI de Azure. 

Azure PowerShell y la CLI de Azure son Shells que permiten a los desarrolladores y a los profesionales de TI y DevOps ejecutar comandos para llamar a la API de REST de Azure para realizar las tareas de administración en Azure. Ambos pueden ser instalados en plataformas Windows, Linux y Mac, y la elección entre uno y otro depende básicamente del lenguaje con el que el usuario esté más familiarizado.

***

## Unidad 3

Azure Arc es una plataforma de administración local y multinube que permite extender la administración y supervisión de Azure a las configuraciones híbridas y de varias nubes. Con Azure Arc, se puede administrar todo el entorno de manera centralizada, incluso los recursos que no son de Azure, como servidores, clústeres de Kubernetes, servicios de datos de Azure, SQL Server y máquinas virtuales. 

Esta plataforma ofrece una capa de abstracción para configuraciones híbridas y de varias nubes, lo que permite usar los servicios y funcionalidades de administración de Azure, incluso si los recursos se encuentran fuera de Azure. 

Azure Arc permite seguir usando ITOps tradicionales al tiempo que se incorporan procedimientos de DevOps para admitir en el entorno patrones nuevos y nativos de nube. Además, con Azure Arc, se pueden configurar ubicaciones personalizadas para habilitar clústeres de Kubernetes y extensiones de clúster.

***

## Unidad 4 

Azure Resource Manager (ARM) es un servicio de Azure que permite administrar y desplegar recursos en la nube de forma declarativa a través de plantillas. Las plantillas de ARM son archivos JSON que definen los recursos que se quieren implementar en Azure y permiten gestionar la infraestructura como código.

Al usar plantillas de ARM, se pueden implementar recursos en paralelo y se garantiza que se creen y se conecten correctamente. Además, las plantillas de ARM son repetibles y orquestadas, lo que significa que se pueden implementar en varios entornos de desarrollo y pruebas y que Azure Resource Manager se encarga de la ordenación de los recursos. Las plantillas de ARM también son modulares y extensibles, lo que permite agregar scripts de PowerShell o Bash para configurar recursos durante la implementación.

En resumen, las ventajas de utilizar Azure Resource Manager y las plantillas de ARM son una gestión más sencilla de los recursos de Azure, una implementación repetible y coherente de la infraestructura, la orquestación de la implementación de recursos interdependientes, la modularidad y la extensibilidad.

