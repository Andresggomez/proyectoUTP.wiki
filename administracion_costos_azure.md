# Descripción de la administración de costos en Azure

## Introducción

En este módulo, se presentarán los factores que afectan a los costos en Azure y las herramientas para ayudarle a predecir los costos potenciales y supervisar y controlar los costos. [Precios de Ancho de banda](https://azure.microsoft.com/es-es/pricing/details/bandwidth/).

Objetivos de aprendizaje
Después de completar este módulo, podrá:

 - Descripción de los factores que pueden afectar a los costos en Azure.
 - Comparación de la calculadora de precios de Azure y la calculadora del coste total de propiedad (TCO).
 - Descripción de la herramienta Azure Cost Management.
 - Descripción de la finalidad de las etiquetas.

***

## Unidad 2

¿Cuáles son algunos de los factores que afectan los costos en Azure?

Azure desplaza los costos de desarrollo del gasto de capital (CapEx) de la construcción y mantenimiento de la infraestructura y las instalaciones a un gasto operativo (OpEx) de alquiler de la infraestructura según la necesite, ya sea de proceso, de almacenamiento, redes, etc.

Los factores que afectan los costos en Azure incluyen el tipo de recurso, el consumo, el mantenimiento, la geografía, el tipo de suscripción y el Azure Marketplace. 

El tipo de recurso, la configuración del recurso y la región de Azure afectarán a cuánto cuesta un recurso. El pago por uso es el modelo de pago en la nube en el que paga por los recursos que usa durante un ciclo de facturación. 

Algunos servicios, incluidas las bases de datos, el proceso y el almacenamiento, proporcionan la opción de comprometerse con un nivel de uso y recibir un descuento. 

La infraestructura de Azure se distribuye de forma global, lo que le permite implementar los servicios de manera centralizada, acercarlos a los clientes o una solución intermedia. 

Los recursos de Azure pueden diferir en los costos de implementación en función de la región. 

El tráfico de red también se ve afectado por la geografía. 

Algunos tipos de suscripciones de Azure también incluyen provisiones de uso que afectan a los costos. 

Azure Marketplace le permite comprar soluciones y servicios basados en Azure de proveedores de terceros.

***

## Unidad 3

En resumen, las calculadoras de precios y de costo total de propiedad (TCO) de Azure son herramientas en línea que permiten estimar los gastos de usar Azure. 

La calculadora de precios se enfoca en proporcionar una estimación del costo de los recursos individuales o de una solución en Azure. Por otro lado, la calculadora de TCO está diseñada para ayudar a comparar los costos de ejecución de una infraestructura local con una infraestructura en la nube de Azure. 

Con la calculadora de TCO, se especifica la configuración de la infraestructura actual y se obtiene una estimación de la diferencia de costos para ejecutar el mismo entorno en el centro de datos actual o en Azure, tomando en cuenta supuestos como los costos de mano de obra de TI y de energía. 

***

## Unidad 6

Cost Management es un servicio de Azure que ayuda a controlar y gestionar los costos de los recursos de Azure, así como a evitar situaciones en las que se aprueban nuevos recursos accidentalmente. El análisis de costos es un subconjunto de Cost Management que proporciona una vista rápida de los costos de Azure. 

Las alertas de costos son una función clave de Cost Management, que le permite recibir notificaciones cuando el gasto alcanza o supera una cantidad definida en la condición de alerta del presupuesto. 

Las alertas de presupuesto, de crédito y de cuota de gasto de departamento son los tres tipos de alertas que se pueden generar. Además, puede establecer presupuestos basados en una suscripción, un grupo de recursos, un tipo de servicio u otros criterios, y automatizar la suspensión o modificación de recursos una vez que se haya alcanzado una condición del desencadenador.

***

## Unidad 7

Las etiquetas de recursos son una forma de organizar los recursos en la nube. Proporcionan información adicional o metadatos sobre los recursos que son útiles para la administración de recursos, la optimización y administración de costos, la administración de operaciones, la seguridad, la gobernanza y el cumplimiento normativo, y la automatización y optimización de cargas de trabajo. 

Las etiquetas se pueden administrar mediante varias herramientas, como Windows PowerShell, la CLI de Azure, plantillas de Azure Resource Manager, la API REST o Azure Portal. Además, Azure Policy se puede utilizar para aplicar reglas de etiquetado y convenciones. Las etiquetas no se heredan, lo que permite crear esquemas de etiquetado personalizados que cambien según el nivel de organización de los recursos.




