# Configuración y supervisión de Microsoft Sentinel


## Introducción

En el mundo de hoy, siempre existe la posibilidad de que alguien piratee su sistema. ¿Qué se hace actualmente para buscar y evaluar una infracción de seguridad? Microsoft Sentinel es una herramienta que le ayuda a localizar una infracción de seguridad y realizar un seguimiento de lo que hizo el intruso al acceder a sus sistemas.

### Escenario
Un ingeniero de seguridad usa Microsoft Sentinel para detectar y realizar un seguimiento de una infracción de seguridad. Usted trabajará en tareas como:

1. Configurar Microsoft Sentinel.
2. Creación de consultas para encontrar infracciones de seguridad.
3. Realización de un seguimiento de incidentes con investigación y búsqueda.

### Objetivos de aprendizaje. En este módulo, aprenderá a:
* Explicación de qué es Microsoft Sentinel y cómo se usa
* Implementación de Azure Sentinel
* Conectar datos a Microsoft Sentinel, como registros de Azure, Azure AD y otros
* Seguimiento de incidentes mediante libros, cuadernos de estrategias y técnicas de búsqueda
***

## Unidad 2
### Habilitación de Microsoft Sentinel
Microsoft Sentinel es una solución de Administración de eventos e información de seguridad (SIEM) y Respuesta automatizada de orquestación de seguridad (SOAR) que ofrece análisis de seguridad inteligente e inteligencia frente a amenazas en toda la empresa. Es una herramienta importante para los equipos de operaciones de seguridad, que están desbordados por un gran volumen de alertas y dedican demasiado tiempo a tareas como la configuración de infraestructura y su mantenimiento. 

Microsoft Sentinel ofrece velocidad y escala en la nube casi ilimitadas para satisfacer las necesidades de seguridad de una empresa. Se integra con la solución Microsoft 365 y correlaciona millones de señales de distintos productos para recopilar datos a escala de nube de todos los usuarios, dispositivos, aplicaciones y de toda la infraestructura. 

Microsoft Sentinel enriquece la investigación y detección al proporcionar tanto secuencias de la inteligencia sobre amenazas de Microsoft como secuencias de la inteligencia sobre amenazas externas. Además, permite la orquestación y automatización de tareas comunes integradas para responder a incidentes con rapidez. Microsoft Azure Sentinel se basa en la gama completa de servicios de Azure existentes y proporciona el flujo de inteligencia de amenazas de Microsoft y permite a los usuarios aportar su propia inteligencia de amenazas.
***

## Unidad 3
### Configuración de conexiones de datos a Sentinel
Microsoft Sentinel es una herramienta de seguridad que permite a los usuarios conectarse a diferentes orígenes de seguridad para proporcionar una integración en tiempo real. Esta herramienta tiene varios conectores para soluciones de Microsoft, así como para soluciones que no son de Microsoft. 

También admite diferentes métodos de conexión de datos, como la integración de servicio a servicio, soluciones externas mediante una API y soluciones externas mediante un agente. Para conectar un dispositivo externo a Microsoft Sentinel a través del agente, es necesario implementarlo en una máquina dedicada. Además, para utilizar esta herramienta, se necesita una suscripción de Azure y permisos de colaborador en la suscripción y en el grupo de recursos al que pertenece el área de trabajo. Es importante destacar que Microsoft Sentinel es un servicio de pago.

## Unidad 4
### Creación de libros para explorar datos de Sentinel
Después de conectar los orígenes de datos a Microsoft Sentinel, es posible supervisar los datos mediante la integración de Sentinel con los libros de Azure Monitor. Los libros son informes interactivos enriquecidos que combinan texto, consultas de análisis, métricas de Azure y parámetros para crear informes personalizados. Estos informes pueden ser útiles para explorar el uso de una aplicación, explicar el rendimiento de una característica, compartir resultados de experimentos o notificar el impacto de una interrupción del servicio. 

Los libros se guardan en un recurso de Application Insights y pueden ser compartidos con otros usuarios con acceso al recurso. Además, para reducir el ruido y minimizar el número de alertas que hay que revisar e investigar, Microsoft Azure Sentinel utiliza análisis para correlacionar las alertas con los incidentes, creando grupos de alertas relacionadas que se pueden investigar y resolver conjuntamente. También se proporcionan reglas de aprendizaje automático para buscar anomalías en los recursos y crear incidentes de seguridad de alta fidelidad.
***

## Unidad 5
### Habilitación de reglas para crear incidentes
Este artículo trata sobre cómo habilitar reglas para crear incidentes en Microsoft Sentinel a partir de alertas generadas por soluciones de seguridad de Microsoft como Microsoft Defender para Cloud Apps y Azure Advanced Threat Protection. Por defecto, todas las alertas generadas en un servicio se almacenan en la tabla Alerta de seguridad en Sentinel, y se pueden usar como cualquier otro dato sin procesar. 

Sin embargo, mediante el uso de reglas de análisis, se pueden filtrar las alertas específicas que deben generar automáticamente incidentes en tiempo real. Por ejemplo, se pueden crear reglas para que solo las alertas de alta gravedad generen incidentes en Sentinel. Es posible crear múltiples reglas por tipo de servicio de seguridad de Microsoft, y cada regla funciona como un filtro para evitar la creación de incidentes duplicados. Al conectar una solución de seguridad de Microsoft, se puede optar por permitir o no que las alertas generen automáticamente incidentes en Microsoft Sentinel.
***

## Unidad 6
### Configuración de cuadernos de estrategias
En resumen, la automatización y orquestación de seguridad con cuadernos de estrategias permite automatizar tareas comunes y simplificar la orquestación de seguridad. Se pueden crear cuadernos de estrategias con Azure Logic Apps y elegir de una galería de más de 200 conectores para servicios como Azure Functions, ServiceNow, Jira, Zendesk, solicitudes HTTP, Microsoft Teams, Slack, Windows Defender ATP y Cloud App Security. 

Los conectores permiten aplicar cualquier lógica personalizada en el código. Por ejemplo, se puede automatizar un flujo de trabajo para abrir un vale en ServiceNow cada vez que se detecta un evento determinado.
***

## Unidad 7
### Búsqueda e investigación de posibles infracciones
Microsoft Sentinel es una herramienta de seguridad que permite a los usuarios buscar e investigar posibles amenazas de seguridad. La herramienta ofrece herramientas de investigación profunda que permiten al usuario conocer el alcance de una posible amenaza de seguridad y encontrar la causa raíz. La herramienta también proporciona un gráfico de investigación que permite a los analistas hacer preguntas adecuadas para cada investigación y comprender el ámbito de una posible amenaza de seguridad. 

Además, Microsoft Sentinel ofrece herramientas de búsqueda y consulta, que permiten a los usuarios buscar de forma proactiva amenazas de seguridad en todos los orígenes de datos de la organización, antes de que se desencadene una alerta. Los usuarios pueden crear marcadores de los eventos interesantes para volver a ellos más tarde, compartirlos con otros usuarios y agruparlos con otros eventos correlacionados para crear un incidente de investigación convincente. También pueden usar cuadernos para automatizar la investigación. 

Las consultas integradas, el lenguaje de consulta eficaz con IntelliSense y la capacidad de consultar los datos almacenados son algunas de las funcionalidades que ofrece la herramienta de búsqueda de Microsoft Sentinel.
***
