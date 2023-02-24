# Configuración de suscripciones

## Introducción

El acceso a los recursos y servicios de Azure se obtiene mediante suscripciones de Azure. El pago de los servicios se realiza mediante Microsoft Cost Management and Billing. Los administradores de Azure deben comprender cómo elegir las suscripciones de Azure que complementan las necesidades empresariales de la empresa. Los controladores financieros de la empresa deben saber cómo administrar los costos de los servicios de suscripción para la organización.

En este módulo, la empresa se va a trasladar a la plataforma en la nube de Azure. Como primer paso, debe identificar qué suscripciones de Azure son necesarias para admitir los escenarios de trabajo de la organización. Es responsable de obtener las suscripciones de Azure y de proporcionar información sobre cómo administrar eficazmente los costos del servicio.

### Objetivos de aprendizaje. En este módulo aprenderá a:

- Determinar la región correcta para buscar los servicios de Azure
- Revise las características y los casos de uso de las suscripciones de Azure.
- Obtener una suscripción de Azure.
- Comprender la facturación y las características de las distintas suscripciones de Azure
- Use Microsoft Cost Management and Billing para el análisis de costos.
- Descubra cuándo usar el etiquetado de recursos de Azure.
- Identificar formas de reducir los costos
***

## Unidad 2
### Identificación de regiones de Azure

El artículo describe cómo Microsoft Azure está organizado en regiones, que son áreas geográficas que contienen al menos un centro de datos de Azure y que se ponen a disposición de los usuarios finales. Azure cuenta con más de 60 regiones en más de 140 países, lo que proporciona flexibilidad y escala para acercar las aplicaciones a los usuarios. Además, la mayoría de las regiones de Azure se emparejan con otra región dentro de la misma geografía para crear un par regional, lo que ayuda a admitir la disponibilidad siempre activa de los recursos de Azure y reduce la probabilidad de que las interrupciones afecten simultáneamente a ambas regiones.

Se describen algunas consideraciones importantes sobre el uso de regiones y pares regionales en Azure, como el aislamiento físico, la replicación proporcionada por la plataforma, el orden de recuperación de las regiones, las actualizaciones secuenciales y la residencia de datos.

Se ofrecen algunos consejos para implementar regiones en una organización, como planificar las regiones en las que se quieren implementar los recursos, investigar la disponibilidad de regiones y servicios, identificar los servicios que no necesitan compatibilidad con regiones, considerar las excepciones al emparejamiento de regiones y aprovechar las ventajas de la residencia de datos que ofrecen los pares regionales.
***

## Unidad 3
### Implementación de suscripciones de Azure

Una suscripción de Azure es una unidad lógica de servicios de Azure que está vinculada a una cuenta de Azure y ayuda a organizar el acceso a los recursos de servicios en la nube de Azure y a controlar la facturación y el pago del uso de recursos. 

Al usar suscripciones, es importante considerar cuántas suscripciones necesita la organización para admitir los escenarios empresariales, los tipos de cuentas de Azure necesarias, la posibilidad de varias suscripciones y el uso de una suscripción de servicios compartidos dedicada. Además, todas las suscripciones de Azure se pueden asociar a una instancia de Azure AD para controlar el acceso a los recursos. 

***

## Unidad 4
### Obtención de una suscripción a Azure

Para usar Azure, debe tener una suscripción de Azure. Hay varias maneras de adquirir una suscripción de Azure. Puede obtener una suscripción de Azure como parte de un contrato Enterprise o mediante un revendedor o un partner de Microsoft. Los usuarios también pueden abrir una cuenta gratuita personal para obtener una suscripción de prueba.

Para obtener una suscripción de Azure, se pueden utilizar varias opciones como un contrato Enterprise, un revendedor de Microsoft, un partner de Microsoft o una cuenta gratuita personal. Es importante revisar cada opción y elegir la que mejor se adapte a las necesidades de la organización.
***

## Unidad 5
### Identificación del uso de la suscripción de Azure

Azure ofrece varias opciones de suscripción para satisfacer diferentes necesidades y requisitos, como la suscripción gratuita, la suscripción de pago por uso, el Contrato Enterprise y Azure for Students. 

Al elegir una suscripción, es importante considerar los escenarios empresariales y evaluar si la suscripción es adecuada para la organización. Una suscripción gratuita es una excelente manera de comenzar a usar Azure y viene con un crédito monetario para gastar en cualquier servicio durante los primeros 30 días.

La suscripción PAYG es adecuada para una amplia variedad de usuarios, mientras que el Contrato Enterprise está destinado a organizaciones de escala empresarial. Además, Azure for Students está disponible para estudiantes y viene con un crédito monetario que se puede usar durante los primeros 12 meses.
***

## Unidad 6
### Implementación de Microsoft Cost Management

Microsoft Cost Management es una herramienta que permite supervisar y controlar el gasto en Azure, así como optimizar el uso de los recursos de Azure. A través de análisis avanzados, informes y recomendaciones, el producto ayuda a las organizaciones a comprender sus gastos y a identificar anomalías de gastos.

Al usar Microsoft Cost Management, se deben tener en cuenta algunos aspectos importantes. En primer lugar, es recomendable aprovechar las características de análisis de costos para explorar y analizar los costos de la organización. Además, es importante establecer y mantener presupuestos para planificar y cumplir con las responsabilidades financieras de la organización. Las recomendaciones también son una herramienta útil para identificar recursos inactivos e infrautilizados y cambiar la forma en que se usan los recursos para ahorrar dinero.

Por último, se debe considerar la exportación de los datos de administración de costos para acceder o revisar los datos de administración de costos desde sistemas externos. La exportación programada diaria en formato CSV y el almacenamiento de los archivos de datos en el almacenamiento de Azure son opciones viables para acceder a los datos exportados desde el sistema externo.
***

## Unidad 7
### Aplicación de etiquetas de recursos

Las etiquetas de recursos de Azure son una forma de organizar los recursos de Azure de manera lógica por categorías. 
- Cada etiqueta de recurso consta de un nombre y un valor, y se pueden aplicar a un recurso o grupo de recursos. 
- Las etiquetas son útiles para ordenar, buscar, administrar y realizar análisis en los recursos de Azure.
- También se pueden crear etiquetas de recursos mediante programación con Azure PowerShell o la CLI de Azure.

Sin embargo, hay algunos aspectos a tener en cuenta al usar etiquetas de recursos, como que un recurso o grupo de recursos puede tener un máximo de 50 pares nombre-valor de etiqueta, y los recursos del grupo no heredan las etiquetas aplicadas al grupo de recursos. 
***

## Unidad 8
### Ahorro de gastos

Azure ofrece varias opciones para ahorrar costos en la organización, como Reservas, que permite pagar por adelantado uno o tres años de máquinas virtuales, capacidad de proceso de SQL Database, rendimiento de Azure Cosmos DB u otros recursos de Azure, obteniendo un descuento en los recursos utilizados. 

La Ventaja híbrida de Azure permite acceder a las ventajas de precios si se tiene una licencia que incluya Software Assurance. 
Los créditos de Azure permiten usar Azure sin cargo adicional para desarrollar y probar nuevas soluciones. 
Es importante comparar los precios entre regiones de Azure, ya que pueden variar, y usar los presupuestos para planificar y supervisar los gastos. Además, la Calculadora de precios proporciona estimaciones en todas las áreas de Azure.
***