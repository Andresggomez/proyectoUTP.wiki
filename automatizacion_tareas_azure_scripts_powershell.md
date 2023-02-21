# Automatización de tareas de Azure mediante scripts con PowerShell

## Introducción

La automatización de tareas mediante scripts de administración para optimizar el flujo de trabajo y reducir errores. Se presenta un caso de uso en el que se usan Azure Virtual Machines para probar el software de administración de las relaciones con el cliente (CRM). 

Se describe cómo la creación de una nueva máquina virtual para cada ciclo de pruebas puede resolver el problema de resultados incoherentes causados por cambios en la base de datos y los archivos de configuración. Luego, se introduce Azure PowerShell como herramienta para administrar recursos de Azure de manera interactiva y automatizar tareas mediante la escritura de scripts.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

- Decidir si Azure PowerShell es la herramienta adecuada para sus tareas de administración de Azure
- Instalar Azure PowerShell en Linux, macOS o Windows
- Conectarse a una suscripción de Azure con Azure PowerShell
- Crear recursos de Azure con Azure PowerShell

***
## Unidad 2
### Decisión sobre la idoneidad de Azure PowerShell para las tareas


En resumen, si necesita elegir una herramienta para administrar los recursos de Azure que se utilizarán en las pruebas del sistema de administración de las relaciones con el cliente (CRM), Azure proporciona tres opciones: Azure Portal, la CLI de Azure y Azure PowerShell. Todas ofrecen prácticamente el mismo nivel de control y son multiplataforma, pero se diferencian en la sintaxis, los requisitos de configuración y la compatibilidad con la automatización.

Azure Portal es una interfaz gráfica de usuario (GUI) que resulta conveniente para localizar y modificar recursos de su suscripción de Azure, pero no proporciona ninguna forma de automatizar tareas repetitivas. La CLI de Azure es un programa de línea de comandos multiplataforma para conectarse a Azure y ejecutar comandos administrativos en recursos de Azure. Puede usarlo de forma interactiva o usarlo con scripts para automatizar tareas. Azure PowerShell es un módulo que se agrega a PowerShell para conectarse a la suscripción de Azure y administrar recursos. Azure PowerShell requiere PowerShell para funcionar y se puede usar en modo interactivo o en modo de scripting.

Al elegir una herramienta administrativa, se deben tener en cuenta factores como la automatización, la curva de aprendizaje y el conjunto de aptitudes del equipo. Si necesita automatizar tareas repetitivas o complejas, Azure PowerShell y la CLI de Azure admiten la automatización, pero Azure Portal no. Si necesita completar una tarea rápidamente sin aprender nuevos comandos o sintaxis, Azure Portal no requiere el aprendizaje de sintaxis o la memorización de comandos. Si su equipo tiene experiencia en el uso de PowerShell, Azure PowerShell puede ser la mejor opción.

***
## Unidad 3
###Instale PowerShell.

Supongamos que ha elegido Azure PowerShell como solución de automatización. Los administradores prefieren ejecutar sus scripts localmente en lugar de en Azure Cloud Shell. El equipo usa máquinas que ejecutan Windows, macOS y Linux. Es preciso que la CLI de Azure funcione en todos los dispositivos.

¿Qué hay que instalar?
Repasaremos las instrucciones de instalación en la siguiente unidad, pero veamos los dos componentes que constituyen Azure PowerShell.

Producto base de PowerShell Hay dos variantes: Windows PowerShell y PowerShell 7.x, que se pueden instalar en Windows, macOS y Linux.
Módulo Azure Az de PowerShell. Este módulo adicional debe estar instalado para agregar los comandos específicos de Azure a PowerShell.

***
## Unidad 4
###

[Creación de un recurso de Azure mediante scripts en Azure PowerShell](https://learn.microsoft.com/es-es/training/modules/automate-azure-tasks-with-powershell/5-create-resource-interactively?pivots=windows)

***

## Unidad 6
###Creación y guardado de scripts en Azure PowerShell

El artículo habla sobre la importancia de la automatización en las organizaciones para reducir costos y evitar errores en tareas complejas o repetitivas. Se utiliza el ejemplo de la creación de máquinas virtuales en Azure y se explica cómo se puede escribir un script de PowerShell para automatizar el proceso de creación de máquinas virtuales en varios grupos de recursos diferentes. También se define lo que es un script de PowerShell y se da una breve explicación sobre su estructura y cómo se puede escribir y guardar en un archivo con cualquier editor de texto.
