# Generación de informes de inventario y cumplimiento

## Introducción
Microsoft Intune proporciona varias opciones diferentes para crear y ver informes. Tanto EndPoint Configuration Manager como Intune proporcionan informes predefinidos. También puede crear informes personalizados mediante servicios como Intune Data Warehouse y herramientas como Power BI.

### Objetivos: Al finalizar este módulo, podrá hacer lo siguiente

* Generación de informes de inventario e informes de cumplimiento mediante Microsoft Intune
* Notificación y supervisión del cumplimiento de los dispositivos
* Creación de informes personalizados mediante Intune Data Warehouse
* Uso de Microsoft Graph API para crear informes personalizados

## Unidad 2: Informe del inventario de dispositivos inscritos en Intune
El informe del inventario de dispositivos inscritos en Intune no está disponible en el nodo Informes del centro de administración de Microsoft Intune, pero se pueden realizar informes de todos los dispositivos y aplicaciones a través de la pestaña Dispositivos y aplicaciones. 

Para crear y descargar un informe de dispositivos, se debe seleccionar Dispositivos y Todos los dispositivos, luego seleccionar la opción Columnas y elegir los campos que se quieren incluir en el informe, luego seleccionar la opción Filtro y establecer cualquier otro criterio que se desee establecer como filtro. En la vista Todos los dispositivos, se debe seleccionar Exportar y se generará y descargará un informe con todos los dispositivos en el inventario de hardware en el equipo como archivo comprimido de valores separados por comas (.csv). 

Para realizar un informe de aplicaciones, se debe seleccionar Aplicaciones y Todas las aplicaciones, seleccionar la opción Columnas y elegir los campos que se quieren incluir en el informe, luego seleccionar la opción Filtro y establecer cualquier otro criterio que se desee establecer como filtro. En la vista Todas las aplicaciones, se debe seleccionar Exportar y se generará y descargará un informe en el equipo como archivo comprimido de valores separados por comas (.csv). 

También se pueden descargar registros de auditoría de Intune que proporcionan un documento de las actividades que generan cambios en Microsoft Intune. Los pasos para ver y descargar registros de auditoría son idénticos a los de la generación de informes de hardware y aplicaciones descritos anteriormente. Los registros de auditoría se pueden acceder en el centro de administración de Microsoft Intune en Administración de inquilinos>Registros de auditoría. La auditoría está habilitada de forma predeterminada para todos los clientes y no se puede deshabilitar.

## Unidad 3: Supervisión e informe del cumplimiento de dispositivos 
Intune proporciona herramientas para supervisar y notificar el cumplimiento de dispositivos, lo que permite a los administradores enfocarse en situaciones específicas y tomar medidas. Hay tres tipos de informes disponibles en Intune: el informe de resumen del cumplimiento de dispositivos, el informe de cumplimiento de dispositivos y el informe de tendencias de cumplimiento de dispositivos.

El informe de resumen del cumplimiento de dispositivos proporciona una vista general de los informes para identificar las métricas agregadas. Para acceder a este informe, inicie sesión en el Centro de administración de Microsoft Intune y seleccione Informes>Cumplimiento del dispositivo. Los administradores también pueden acceder al informe de cumplimiento de dispositivos para ver el desglose completo de los registros en una visualización de las métricas agregadas. Este informe se puede generar aplicando filtros para el estado de cumplimiento, el sistema operativo y el tipo de propiedad.

El informe de tendencias de cumplimiento de dispositivos muestra la tendencia de los estados de cumplimiento de los dispositivos durante un período de tiempo. Estos datos son útiles para tomar decisiones de inversión futuras, impulsar la mejora de los procesos o promover la investigación de posibles anomalías. Para acceder a este informe, inicie sesión en el Centro de administración de Microsoft Intune y seleccione Informes>Cumplimiento del dispositivo y, a continuación, la opción Tendencias de cumplimiento de dispositivos.

En general, estos informes permiten a los administradores supervisar y notificar el cumplimiento de dispositivos, lo que les permite tomar medidas oportunas para mejorar la seguridad y la eficiencia de su entorno.

## Unidad 4: Generación de informes de inventario de Intune personalizados

Resumen:

El Data Warehouse de Intune se puede utilizar para generar informes personalizados del entorno móvil de una empresa. Proporciona acceso a más información que el Centro de administración de Microsoft Intune, incluyendo datos históricos y actualizados diariamente mediante el estándar OData.

Para acceder al Data Warehouse, se requiere un usuario con privilegios adecuados, y se pueden utilizar herramientas como Power BI Desktop o la aplicación Intune Compliance de Power BI para crear informes personalizados. También es posible cargar los datos en Power BI mediante la vinculación de OData y seleccionando las tablas necesarias para los informes.

Los informes personalizados pueden incluir tendencias de inscripción y cumplimiento de dispositivos, desglose de las versiones de las aplicaciones y el sistema operativo, y tendencias de los usuarios que se inscriben en Intune para optimizar las compras de licencias.

## Unidad 5: Acceso a Intune mediante Microsoft Graph API
El acceso a la información del inquilino de Intune se puede realizar mediante la Microsoft Graph API para Intune, que permite realizar las mismas operaciones que están disponibles en Azure Portal. Microsoft Graph se utiliza para el acceso programático a los datos en la nube y, por lo tanto, para la creación de scripts de automatización, pero también se puede utilizar para extraer datos de Intune y operar más con ellos en herramientas de análisis o informes. 

Graph API para Intune admite implementaciones independientes en escenarios de administración de dispositivos móviles (MDM), y se puede usar para combinar información de otros servicios e Intune y crear aplicaciones enriquecidas entre servicios para profesionales de TI o usuarios finales. Se proporciona un ejemplo de cómo determinar si una aplicación está instalada en el dispositivo de un usuario. Además, el Explorador de Microsoft Graph es una herramienta que permite realizar solicitudes y recibir respuestas en Microsoft Graph, lo que facilita la tarea de generación de consultas en Graph para Intune. Antes de usar el Explorador de Microsoft Graph o ejecutar scripts en Microsoft Graph API, se deben asignar permisos en Azure AD al usuario que ejecuta la herramienta y especificar los ámbitos de permiso necesarios.