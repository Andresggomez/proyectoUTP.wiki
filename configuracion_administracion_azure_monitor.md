# Configuración y administración de Azure Monitor


## Introducción

Azure Monitor es un recurso clave para vigilar el rendimiento de todos los recursos de Azure y desencadenar alertas si hay algún tipo de problema. Supervisar los sistemas y actualizarlos según sea necesario es tan importante como la configuración segura inicial.

### Escenario
Un ingeniero de seguridad usa Azure Monitor para ver todos los recursos de Azure implementados en una organización; trabajará en tareas como las siguientes:

1. Configure Azure Monitor para ver las métricas y los registros.
2. Configurar alertas y responder ante ellas.
1. Revisar la configuración de diagnóstico y otras características.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Configurar y supervisar Azure Sentinel
* Definir las métricas y los registros de los que quiera realizar un seguimiento para las aplicaciones de Azure
* Conectar orígenes de datos a Log Analytics y configurar el servicio
* Crear y supervisar alertas asociadas a la seguridad de las soluciones
***

## Unidad 2
### Explorar Azure Monitor

Azure Monitor es una solución de supervisión de Azure que recopila datos de métricas y registros de diferentes recursos de Azure. En la página de información general de cada recurso, se pueden ver gráficos de métricas de rendimiento y analizar los datos recopilados mediante consultas de registros. Azure Monitor también permite enviar datos de supervisión a soluciones externas de SIEM mediante Microsoft Defender for Cloud y Azure Event Hubs. 

Los datos de seguridad expuestos de Microsoft Defender for Cloud a una SIEM constan de alertas de seguridad, las cuales se pueden ver en Microsoft Defender for Cloud. Azure Event Hubs es una plataforma de streaming y un servicio de ingesta de eventos que se utiliza para transmitir datos de registro de Azure Monitor a una instancia de Microsoft Sentinel o a un SIEM de asociado y herramientas de supervisión. 

Hay diferentes niveles de datos de supervisión en el entorno de Azure, desde datos de supervisión de aplicaciones hasta datos de supervisión de recursos de Azure, y cada uno se recopila de diferentes maneras mediante la instrumentación del código o la instalación de agentes de supervisión.
***

## Unidad 3
### Configuración y supervisión de métricas y registros
El módulo "Configuración y supervisión de métricas y registros" de Azure Monitor describe los dos tipos fundamentales de datos que se pueden recopilar: métricas y registros.

Las métricas son valores numéricos que describen aspectos del sistema en un momento dado. Se recopilan en intervalos regulares y se pueden usar para análisis, visualización, alertas, automatización, exportación, recuperación y archivo. El Explorador de métricas de Azure Monitor permite analizar los datos de forma interactiva y anclar los gráficos a un panel para verlos con otras visualizaciones. Los datos de métricas se pueden almacenar en registros para combinarlos con otros datos de supervisión.

Los registros de Azure Monitor contienen diferentes tipos de datos organizados en registros, con diferentes conjuntos de propiedades. Pueden contener valores numéricos, pero normalmente contienen datos de texto con descripciones detalladas. Los registros se diferencian de las métricas en que varían en cuanto a su estructura y a menudo no se recopilan a intervalos regulares. Los eventos son un tipo común de entrada de registro que proporciona un contexto completo en sí mismo. Los registros se pueden usar para análisis, visualización, alertas, recuperación y archivo. Log Analytics en Azure Portal y la consola de análisis de Application Insights se pueden usar para escribir consultas de registro y analizar interactivamente los datos. Los resultados de la consulta se pueden anclar a un panel de Azure, exportar a Power BI o Grafana y usar para alertas.
***

## Unidad 4
### Habilitación de Log Analytics
El módulo de Habilitación de Log Analytics describe cómo Log Analytics es una herramienta importante en la supervisión de los entornos locales y en la nube en Microsoft Azure. Log Analytics se utiliza para escribir consultas de registros y analizar sus resultados de forma interactiva. Además, las consultas de registro también se utilizan en otras áreas de Azure Monitor, como reglas de alerta, paneles, vistas, exportaciones, PowerShell y la API de registros de Azure Monitor. 

El área de trabajo de Log Analytics es el centro de Log Analytics, que recopila datos en el área de trabajo desde los orígenes conectados mediante la configuración de orígenes de datos y la incorporación de soluciones a la suscripción. Para recopilar datos de recursos de Azure de la suscripción, equipos locales supervisados por System Center Operations Manager, colecciones de dispositivos de Configuration Manager y datos de diagnóstico o de registro de Azure Storage, se debe crear un área de trabajo de Log Analytics.
***

## Unidad 5
### Administración de orígenes conectados para el análisis de registros
La Administración de Orígenes Conectados para el Análisis de Registros es una función desarrollada por Azure Monitor para recopilar y gestionar datos de supervisión del sistema operativo de diferentes orígenes, incluyendo máquinas virtuales de cualquier nube, máquinas del entorno local y máquinas supervisadas por System Center Operations Manager.

El agente de Log Analytics se utiliza para enviar los datos recopilados de estos orígenes al área de trabajo de Log Analytics de Azure Monitor, así como cualquier registro o métrica definidos en una solución de supervisión. Además, el agente de Log Analytics admite otros servicios en Azure Monitor, como Azure Monitor para VM, Microsoft Defender for Cloud y Azure Automation.

En comparación con el agente Azure Diagnostics Extension de Azure Monitor, el agente de Log Analytics puede utilizarse con máquinas virtuales de Azure, otras nubes y del entorno local. Mientras que Azure Diagnostics Extension solo se puede utilizar con máquinas virtuales de Azure. Además, Azure Diagnostics Extension envía datos a Azure Storage, a las métricas de Azure Monitor (solo en Windows) y a Event Hubs. En cambio, el agente de Log Analytics recopila los datos en los registros de Azure Monitor.

El agente de Log Analytics envía los datos recopilados al área de trabajo de Log Analytics de Azure Monitor. El agente de Windows puede hospedarse en diferentes sitios para enviar datos a varias áreas de trabajo y grupos de administración de System Center Operations Manager. Por otro lado, el agente de Linux solo puede enviar datos a un único destino.

Además de la conectividad con Azure Monitor, el agente de Log Analytics también admite otros servicios como Azure Automation para hospedar el rol de Hybrid Runbook Worker, Change Tracking, Update Management y Microsoft Defender for Cloud.

En resumen, la Administración de Orígenes Conectados para el Análisis de Registros es una función útil para recopilar y gestionar datos de supervisión del sistema operativo de diferentes orígenes. El agente de Log Analytics es una herramienta importante que admite diferentes servicios en Azure Monitor, lo que permite la integración de diferentes soluciones de supervisión en la nube.

## Unidad 6
### Habilitación de las alertas de Azure Monitor
Azure Monitor es una herramienta de supervisión que ofrece características de métricas, registro y análisis, así como alertas para responder proactivamente a situaciones críticas. Las alertas de Azure Monitor informan de manera proactiva sobre estados críticos e intentan aplicar acciones correctivas. Las reglas de alertas basadas en métricas proporcionan avisos casi en tiempo real que se generan en función de unos valores numéricos, mientras que las reglas basadas en registros permiten aplicar una lógica compleja entre datos de diversos orígenes.

Las reglas de alertas de Azure Monitor utilizan grupos de acciones, que contienen diferentes conjuntos de destinatarios y acciones que pueden compartirse entre varias reglas. En función de los requisitos, los grupos de acciones pueden realizar diferentes acciones, como utilizar webhooks para que las alertas inicien acciones externas o se integren con las herramientas de administración de servicios de TI.

Para crear una regla de alertas, se necesitan los siguientes atributos clave: el recurso de destino, que define el ámbito y las señales disponibles para las alertas; la señal, que emite el recurso de destino y puede ser de diferentes tipos, como métricas, registros de actividad, Application Insights y registros; los criterios, que son una combinación de señales y lógica aplicadas en un recurso de destino; el nombre y la descripción de la alerta; la gravedad de la alerta, que puede tener un valor entre 0 y 4, y la acción específica que se lleva a cabo al desencadenarse la alerta.

Se pueden alertar sobre métricas y registros, incluyendo valores de métrica, consultas de búsqueda de registros, eventos del registro de actividad, estado de la plataforma Azure subyacente y pruebas de disponibilidad del sitio web. Con la consolidación de los servicios de alertas aún en proceso, hay algunas funcionalidades de alertas que aún no están en el nuevo sistema de alertas, como el estado del servicio y las pruebas de disponibilidad web de Application Insights.
***

## Unidad 7
### Configuración de propiedades para el registro de diagnóstico
Los registros de diagnóstico de Azure Monitor proporcionan datos enriquecidos sobre el funcionamiento de los servicios de Azure, y hay dos tipos de registros: registros de inquilino y registros de recurso. 

Los registros de diagnóstico difieren del registro de actividad y de los registros de diagnóstico del nivel de sistema operativo invitado. Puede configurar los registros de diagnóstico en Azure Portal y usarlos para guardarlos en una cuenta de almacenamiento para auditoría o inspección manual, transmitirlos a centros de eventos para su ingestión por un servicio de terceros o una solución de análisis personalizado, o analizarlos con Azure Monitor. La transmisión de registros de diagnóstico se puede habilitar mediante programación, el portal o las API REST de Azure Monitor, y se especifica un espacio de nombres de Event Hubs y las categorías de registro y métricas que se desea enviar al espacio de nombres.
***


