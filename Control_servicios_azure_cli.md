# Control de los servicios de Azure con la CLI

## Introducción 

El Azure Portal es ideal para tareas únicas y para obtener información general sobre el estado de los recursos, pero para tareas repetitivas es recomendable utilizar la línea de comandos y scripts probados para ahorrar tiempo y evitar errores. En el contexto de una empresa que desarrolla aplicaciones web de Azure, se está probando una aplicación que genera previsiones de ventas a partir de diferentes fuentes de datos.

Para asegurar que las pruebas se realicen de manera consistente y con los mismos parámetros, se propone el uso de un conjunto de comandos de implementación estándar que se puedan automatizar y que funcionen de la misma manera en todos los equipos. En este módulo, se aprenderá cómo administrar los recursos de Azure utilizando la CLI de Azure, lo que permitirá una gestión más eficiente y automatizada de las pruebas y otros recursos de Azure en la empresa.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

- Instalar la CLI de Azure en Linux, macOS o Windows.
- Conectarse a una suscripción de Azure mediante la CLI de Azure
- Crear recursos de Azure mediante la CLI de Azure

***

## Unidad 2
### ¿Qué es la CLI de Azure?

La CLI de Azure es un programa de línea de comandos que permite a los administradores y desarrolladores conectarse a Azure y ejecutar comandos administrativos en recursos de Azure. Es compatible con Linux, macOS y Windows y permite a los usuarios ejecutar comandos a través del símbolo del sistema o un terminal, en lugar de hacerlo a través de un explorador web. La CLI de Azure proporciona herramientas multiplataforma para administrar recursos de Azure y puede ser instalada localmente en equipos Windows, Mac o Linux, o utilizada desde un explorador a través de Azure Cloud Shell. Es posible usar la CLI de Azure de forma interactiva o con scripts para automatizar tareas repetitivas.

Uso de la CLI de Azure en scripts
Si quiere usar los comandos de CLI de Azure en scripts, deberá tener en cuenta los problemas derivados del "shell" (o el entorno) utilizado para ejecutar el script. Por ejemplo, en un shell de Bash, usará esta sintaxis al establecer las variables:

Azure CLI

```
variable="value"
variable=integer
```

Si usa un entorno de PowerShell para ejecutar scripts de la CLI de Azure, usará esta sintaxis para las variables:

PowerShell

```
$variable="value"
$variable=integer
```
Debe instalar la CLI de Azure para poder usarla para administrar los recursos de Azure desde un equipo local. Los pasos de instalación varían para Windows, Linux y macOS, pero una vez instalada, los comandos son iguales en todas las plataformas.

***

## Unidad 3

### Windows Aquí instalará la CLI de Azure en Windows con el instalador MSI.

- Vaya a este [link](https://aka.ms/installazurecliwindows) y, en el cuadro de diálogo de seguridad del explorador, seleccioneEjecutar o Abrir archivo.
- En el instalador, acepte los términos de licencia y después seleccione Instalar.
- En el cuadro de diálogo Control de cuentas de usuario, seleccione Sí.

***

## Unidad 4
### Trabajo con la CLI de Azure

La CLI de Azure permite administrar casi todos los recursos de Azure, como grupos de recursos, almacenamiento, máquinas virtuales, Azure Active Directory, contenedores y aprendizaje automático. Los comandos de la CLI se estructuran en grupos y subgrupos, y se puede encontrar comandos específicos utilizando "az find". 

Para crear un recurso de Azure, se necesitan tres pasos: conectarse a la suscripción de Azure, crear el recurso y verificar que se ha creado correctamente. Para crear un grupo de recursos, se usa el comando "group create", y para verificar si se creó correctamente, se puede utilizar el subcomando "list".

***


