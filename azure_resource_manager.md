# Uso de Azure Resource Manager
## Introducción
**Escenario** : Su empresa está empezando a crear recursos en Azure. No hay ningún plan organizativo para estandarizar el trabajo. Ha habido varios casos en los que se han eliminado por accidente recursos críticos. Resulta difícil determinar a quién pertenece determinado recurso.

Debe usar grupos de recursos para organizar los recursos de Azure de la empresa.

### Objetivos de aprendizaje. En este módulo aprenderá a:

- Identificar las características y los casos de uso de Azure Resource Manager.
- Describir cada componente de Azure Resource Manager y su uso.
- Usar grupos de recursos para organizar sus recursos de Azure.
- Aplicar bloqueos de Azure Resource Manager.
- Mover recursos de Azure entre grupos, suscripciones y regiones.
- Quitar recursos y grupos de recursos.
- Aplicar los límites de recursos y llevar un seguimiento de ellos.

***

## Unidad 2
### Revisión de las ventajas de Azure Resource Manager
El texto habla sobre Azure Resource Manager, una herramienta de Microsoft Azure que permite trabajar con los recursos de una solución como un grupo, y así implementar, administrar y supervisar los recursos de forma coordinada. La herramienta utiliza plantillas declarativas que pueden funcionar en diferentes entornos, y proporciona funciones de seguridad, auditoría y etiquetado para administrar los recursos después de la implementación.

Azure Resource Manager ofrece una capa de administración coherente para realizar tareas mediante Azure PowerShell, la CLI de Azure, Azure Portal, API REST y los SDK de cliente. Además, se pueden definir dependencias entre recursos para implementarlos en el orden correcto, aplicar control de acceso a los servicios del grupo de recursos y etiquetar los recursos para organizarlos de manera lógica y facilitar la facturación.

Para sacar el máximo partido de Azure Resource Manager, se recomienda definir e implementar la infraestructura mediante la sintaxis declarativa de las plantillas, definir todos los pasos de implementación y configuración en la plantilla y organizar los recursos con el mismo ciclo de vida en un grupo de recursos.

***

## Unidad 3
### Revisión de la terminología de recursos de Azure

Este texto describe los conceptos básicos de Azure Resource Manager: recurso, grupo de recursos, proveedor de recursos, plantilla y sintaxis declarativa. Se explica que cada proveedor de recursos ofrece un conjunto de recursos y operaciones para trabajar con un servicio de Azure. Por ejemplo, el proveedor de recursos Microsoft.KeyVault ofrece un tipo de recurso denominado "almacenes" para almacenar claves y secretos. Además, se menciona que el nombre de un tipo de recurso tiene el formato {proveedor de recursos}/{tipo de recurso}, por ejemplo, Microsoft.KeyVault/vaults para el tipo de recurso almacén de claves.

***

## Unidad 4
### Crear grupos de recursos

Los recursos de Azure se pueden implementar en cualquier grupo de recursos existente o nuevo, y la implementación se realiza de manera incremental. Los grupos de recursos son colecciones lógicas de recursos que deben compartir el mismo ciclo de vida, y los recursos solo pueden existir en un grupo de recursos. Al crear un grupo de recursos, se debe proporcionar una ubicación para almacenar metadatos sobre los recursos. 

Los grupos de recursos pueden contener recursos de diferentes tipos y regiones, y se pueden agregar o quitar recursos y moverlos a otros grupos de recursos en cualquier momento. Además, un recurso puede interactuar con los recursos de otros grupos. Es importante tener en cuenta estas consideraciones al definir y utilizar grupos de recursos en Azure.

***

## Unidad 5
### Creación de bloqueos de Azure Resource Manager

Los bloqueos de Resource Manager en Azure permiten que las organizaciones eviten la eliminación accidental de recursos. Se pueden asociar con una suscripción, un grupo de recursos o un recurso, y los recursos secundarios heredan los bloqueos. Hay dos tipos de bloqueos: de solo lectura y de eliminación. Solo los roles Propietario y Administrador de acceso de usuario pueden crear o eliminar bloqueos de administración.

***

## Unidad 6
### Reorganización de recursos de Azure

A veces es necesario mover recursos a una nueva suscripción o a un nuevo grupo de recursos dentro de la misma suscripción en Azure. Durante la operación de movimiento, tanto el grupo de origen como el grupo de destino se bloquean, lo que significa que las operaciones de escritura y eliminación están bloqueadas en ambos grupos de recursos. Sin embargo, esto no significa que los recursos no estén disponibles. 

Hay algunas limitaciones en cuanto a los recursos que se pueden mover, las suscripciones y las regiones. Para mover los recursos, debe seleccionar el grupo de recursos que contiene los recursos a trasladar, luego seleccionar los recursos a trasladar y el grupo de recursos de destino. 

También es importante tener en cuenta que mover un servicio no significa que no existan restricciones, por lo que también deberá mover sus recursos dependientes.

***

## Unidad 7
### Eliminación de recursos y grupos de recursos

Tenga cuidado al eliminar un grupo de recursos. Al eliminar un grupo de recursos se eliminan todos los recursos contenidos en el mismo. Ese grupo de recursos podría contener recursos que dependen de recursos de otros grupos de recursos.

**Uso de PowerShell para eliminar grupos de recursos**
Para quitar un grupo de recursos, use _Remove-AzResourceGroup._ En este ejemplo, quitaremos el grupo de recursos ContosoRG01 de la suscripción. El cmdlet le pide confirmación y no devuelve ninguna salida.

```
Remove-AzResourceGroup -Name "ContosoRG01"
```

### Eliminación de recursos manual.

También puede eliminar recursos individuales de un grupo de recursos. Por ejemplo, aquí eliminaremos una red virtual. En lugar de hacerlo, puede mover el recurso a otro grupo de recursos.

***
## Unidad 8
### Determinación de los límites de recursos

Azure permite ver el uso de recursos con respecto a los límites. Esto resulta útil para realizar un seguimiento del uso actual y planear su uso futuro.

- Los límites mostrados son los límites de su suscripción.
- Hay un vínculo Solicitar aumento para cuando tenga que aumentar un límite predeterminado.
- Todos los recursos tienen un límite máximo enumerado en los [límites](https://learn.microsoft.com/es-es/azure/azure-subscription-service-limits?toc=%2fazure%2fnetworking%2ftoc.json) de Azure.
- No puede aumentar el límite si alcanzó el límite máximo.


