# Implementación de la infraestructura de Azure mediante plantillas de ARM de JSON

## Introducción

En este módulo se introduce el uso de las plantillas de Azure Resource Manager (ARM), que permiten especificar la infraestructura de un proyecto de forma declarativa y reutilizable a través de archivos JSON. Se destaca que el uso de estas plantillas permite mantener un control de versiones y asegurar coherencia y flexibilidad en las implementaciones de infraestructura para diferentes entornos.

Se presenta la estructura básica de una plantilla de ARM y se recomienda crear e implementar una plantilla en Azure.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

- Ha implementado una plantilla de ARM de JSON mediante Visual Studio Code.
- Declarar recursos y dotar de flexibilidad a la plantilla mediante la adición de parámetros y salidas.

***

## Unidad 2
### Exploración de la estructura de plantillas de Azure Resource Manager

Las plantillas de ARM son archivos de notación de objetos JavaScript que describen la infraestructura y la configuración de la implementación. Estas plantillas usan una sintaxis declarativa en lugar de la sintaxis imperativa. Al usar estas plantillas, se pueden automatizar las implementaciones y utilizar el procedimiento de infraestructura como código (IaC). 

Las plantillas de ARM son idempotentes y organizan la implementación de los recursos para que se creen en el orden correcto, lo que resulta en una implementación más rápida que con scripts. Además, Resource Manager también tiene validación integrada para asegurarse de que la implementación se realice correctamente. 

Estas plantillas se pueden integrar en herramientas de integración continua e implementación continua, como Azure Pipelines. Para implementar una plantilla de ARM localmente, es necesario tener Azure PowerShell o la CLI de Azure instalado. 
El comando : ```az deployment group create``` de la CLI de Azure o el comando ```New-AzResourceGroupDeployment``` de Azure PowerShell son los comandos utilizados para iniciar una implementación de plantilla en el grupo de recursos.

***

## Unidad 3
### Creación de una plantilla de ARM

1. Abra Visual Studio Code y cree un archivo denominado azuredeploy.json.

2. La extensión de plantilla de ARM de Visual Studio Code viene configurada con fragmentos de código que le ayudarán a desarrollar plantillas. Para empezar, agregará una plantilla en blanco. En la primera línea del archivo, escriba arm.

3. VS Code muestra automáticamente varias opciones posibles que comienzan por arm!. Seleccione la plantilla de Azure Resource Manager (ARM). VS Code procesa automáticamente los esquemas y lenguajes de la plantilla.

```
{
    "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {},
    "functions": [],
    "variables": {},
    "resources": [],
    "outputs": {}
  }
```

### Adición de un recurso a la plantilla de ARM

En la tarea anterior, ha aprendido a crear una plantilla en blanco y a implementarla. Ahora está listo para implementar un recurso real. En esta tarea, agregará un recurso de cuenta de Azure Storage a la plantilla de ARM mediante un fragmento de código de la extensión Herramientas de Azure Resource Manager para Visual Studio Code.

1. En el archivo azuredeploy.json de Visual Studio Code, coloque el cursor entre los corchetes del bloque de recursos "resources":[],.

2. Escriba storage dentro de los corchetes. Aparece una lista de fragmentos de código relacionados. Seleccione arm-storage.

Los valores que se deben editar se resaltan en la nueva sección del archivo y se puede navegar por ellos mediante la tecla Tabulador.

Observe que los atributos tags y location están rellenados. El atributo location usa una función para establecer la ubicación del recurso en la del grupo de recursos. Obtendrá información sobre etiquetas y funciones en el módulo siguiente.

3. Cambie los valores name y displayName del recurso por algo único (por ejemplo, learnexercise12321). Este nombre debe ser único en todo Azure, por lo que debe elegir algo que sea único para usted.

4. Cambie el valor name de sku de Premium_LRS a Standard_LRS. Cambie el valor de tier a Estándar. Observe que Visual Studio Code proporciona las opciones adecuadas para los valores de atributo en IntelliSense. Elimine el valor predeterminado, incluidas las comillas, y escriba las comillas para ver este trabajo.

5. La ubicación del recurso se establece en la del grupo de recursos donde se implementará. Mantenga este valor predeterminado.

6. Guarde el archivo.

***

## Unidad 4
### Adición de flexibilidad a la plantilla de Azure Resource Manager mediante parámetros y salidas

En la unidad anterior, se creó una plantilla de Azure Resource Manager (ARM) y se agregó una cuenta de Azure Storage. Sin embargo, se identificó que el nombre y la SKU de la cuenta de almacenamiento estaban codificados de forma rígida, lo que limitaba la reutilización de la plantilla para implementaciones con diferentes nombres o tipos de cuenta de almacenamiento. 

Para resolver este problema, se pueden utilizar parámetros de plantilla de ARM para personalizar la implementación y permitir el suministro de valores adaptados a un entorno determinado. Al agregar un parámetro para la SKU de la cuenta de almacenamiento en la sección "parameters" de la plantilla, se pueden especificar valores diferentes al implementar los recursos y así reutilizar la plantilla para implementaciones con diferentes tipos de cuenta de almacenamiento. La sección "parameters" está limitada a 256 parámetros por plantilla y se pueden utilizar funciones de plantilla en las definiciones de parámetros.

**Las propiedades disponibles para un parámetro son las siguientes:**

```
"parameters": {
  "<parameter-name>": {
    "type": "<type-of-parameter-value>",
    "defaultValue": "<default-value-of-parameter>",
    "allowedValues": [
      "<array-of-allowed-values>"
    ],
    "minValue": <minimum-value-for-int>,
    "maxValue": <maximum-value-for-int>,
    "minLength": <minimum-length-for-string-or-array>,
    "maxLength": <maximum-length-for-string-or-array-parameters>,
    "metadata": {
      "description": "<description-of-the-parameter>"
    }
  }
}
```

**Los tipos permitidos de parámetros son los siguientes:**
 - string
 - secureString
 - integers
 - boolean
 - object
 - secureObject
 - array

Es recomendable utilizar parámetros en las plantillas para configuraciones que varían según el entorno, como la SKU, el tamaño o la capacidad, y para nombres de recursos que se desean especificar para facilitar la identificación o cumplir con convenciones de nomenclatura internas. 

Es importante proporcionar una descripción para cada parámetro y usar valores predeterminados siempre que sea posible. Nunca se deben codificar de forma rígida los nombres de usuario, las contraseñas o los secretos en las plantillas, y siempre se deben usar parámetros con el tipo secureString o secureObject para datos confidenciales. 

La sección parameters de la plantilla de ARM es donde se especifican los parámetros que se pueden utilizar al implementar los recursos, y está limitada a 256 parámetros por plantilla. También se puede proporcionar un valor predeterminado para cada parámetro que se utilizará si no se especifica ningún valor durante la ejecución.

***



