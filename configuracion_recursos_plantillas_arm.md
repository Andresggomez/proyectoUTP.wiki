# Configuración de recursos con plantillas de Resource Manager
## Introducción
**Escenario**
 : Su empresa debe asegurarse de que las implementaciones de máquinas virtuales sean coherentes en toda la organización.

Las plantillas de Resource Manager se usan para implementar recursos, incluidas las máquinas virtuales.


### Objetivos de aprendizaje
. En este módulo, aprenderá a lo siguiente:

- Mostrar una lista de las ventajas de las plantillas de Azure.
- Identificar los componentes del esquema de plantillas de Azure.
- Especificar los parámetros de las plantillas de Azure.
- Buscar y usar plantillas de inicio rápido de Azure.

***
## Unidad 2
### Revisión de las ventajas de las plantillas de Resource Manager

Una plantilla de Resource Manager es una definición precisa de todos los recursos de Resource Manager para una implementación. Permite implementaciones más rápidas y repetibles, mejora la coherencia, permite expresar implementaciones complejas, reduce tareas manuales y propensas a errores, fomenta la reutilización, se pueden vincular y simplifican la orquestación. 

Las plantillas son código, lo que significa que se pueden versionar, documentar y rastrear cambios a lo largo del tiempo.

*** 

## Unidad 3
### Exploración del esquema de plantillas de Resource Manager

Las plantillas de Resource Manager se escriben en JSON, lo que permite expresar los datos almacenados como un objeto (como una máquina virtual) en texto. Un documento JSON es, básicamente, una colección de pares clave-valor. Cada clave es una cadena, cuyo valor puede ser lo siguiente:

- Una cadena
- Un número
- Una expresión booleana.
- Una lista de valores.
- Un objeto (que es una colección de otros pares clave-valor).

Una plantilla de Resource Manager puede contener secciones que se expresen mediante la notación JSON, pero no están relacionadas con el propio lenguaje JSON:

```
{
    "$schema": "http://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion": "",
    "parameters": {},
    "variables": {},
    "functions": [],
    "resources": [],
    "outputs": {}
}
```
***
## Unidad 4
### Exploración de los parámetros de plantillas de Azure Resource Manager

En la sección de parámetros de la plantilla, especifique los valores que el usuario puede introducir al implementar los recursos. Las propiedades disponibles para un parámetro son:

```
"parameters": {
    "<parameter-name>" : {
        "type" : "<type-of-parameter-value>",
        "defaultValue": "<default-value-of-parameter>",
        "allowedValues": [ "<array-of-allowed-values>" ],
        "minValue": <minimum-value-for-int>,
        "maxValue": <maximum-value-for-int>,
        "minLength": <minimum-length-for-string-or-array>,
        "maxLength": <maximum-length-for-string-or-array-parameters>,
        "metadata": {
        "description": "<description-of-the parameter>"
        }
    }
}
```

Este es un ejemplo que ilustra dos parámetros, uno relacionado con un nombre de usuario de máquina virtual y el otro con su contraseña correspondiente:

```
"parameters": {
  "adminUsername": {
    "type": "string",
    "metadata": {
      "description": "Username for the Virtual Machine."
    }
  },
  "adminPassword": {
    "type": "securestring",
    "metadata": {
      "description": "Password for the Virtual Machine."
    }
  }
}
```

Está limitado a 256 parámetros en una plantilla. Puede reducir el número de parámetros mediante el uso de objetos que contienen varias propiedades.

***

## Unidad 5
### Consideración de las plantillas de Bicep

Azure Bicep es un lenguaje específico de dominio que se utiliza para implementar recursos de Azure mediante una sintaxis declarativa y brinda una sintaxis concisa, seguridad de tipos confiable y compatibilidad con la reutilización de código. Puede reemplazar el uso de JSON en las plantillas de ARM y proporciona mejoras en la sintaxis, módulos, administración automática de dependencias, validación de tipos e IntelliSense. Al implementar recursos en Azure, se envía la plantilla de Bicep a Resource Manager, que la convierte a una plantilla JSON mediante el proceso de transpilación.

***

## Unidad 6
### Revisión de plantillas de inicio rápido

Algunas plantillas proporcionan todo lo necesario para implementar la solución, mientras que otras pueden servir como punto de partida para la plantilla. Sea cual sea su caso, puede estudiar estas plantillas para saber cuál es la mejor forma de crear y estructurar sus propias plantillas.

- El archivo README.md proporciona información general de lo que hace la plantilla.
- El archivo azuredeploy.json define los recursos que se implementarán.
- El archivo azuredeploy.parameters.json proporciona los valores que necesita la plantilla.





