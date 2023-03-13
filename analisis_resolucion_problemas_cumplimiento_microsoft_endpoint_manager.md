# Análisis y resolución de problemas de cumplimiento de Microsoft Endpoint Manager 


## Introducción
El artículo habla sobre cómo Microsoft Intune puede ser utilizado para administrar dispositivos y aplicaciones en una empresa. Se menciona la importancia de comprobar el estado de los dispositivos y aplicaciones y se presentan diferentes problemas que deben ser resueltos por los administradores. Microsoft Endpoint Manager ofrece herramientas, informes y recursos para ayudar a resolver estos problemas y confirmar el estado de la solución Microsoft Enterprise Mobility + Security.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Describir qué es el estado de inquilino de Intune
* Revisar el panel de estado de servicios
* Describir el portal de solución de problemas
* Revisar informes de Intune
* Entender los análisis de puntos de conexión
* Describir el estado de los conectores
* Describir el estado de un cliente con administración conjunta
***

## Unidad 2
### Estado de inquilino de Intune
El Estado de inquilino de Microsoft Intune es un centro donde se pueden ver detalles importantes y actuales sobre el inquilino de una organización, que es una instancia dedicada de Azure AD que se recibe al suscribirse a Microsoft Intune. La página proporciona información de un vistazo sobre el inquilino, como el nombre y la ubicación, la entidad de MDM y el número de versión del servicio de inquilinos. 

Además, se puede consultar el número total de usuarios finales con una licencia en uso y disponibles. El número de versión del servicio es un vínculo que abre el artículo Novedades de Intune en Microsoft Docs, donde se puede obtener información sobre las últimas características y actualizaciones del servicio. Azure AD almacena información sobre los estados de asignación de licencias para los usuarios y la suscripción a Intune está hospedada en un inquilino de Azure AD.
***

## Unidad 3
### Revisión del estado de servicios de Intune
La revisión del estado de servicios de Intune nos permite ver los detalles de los incidentes y noticias que afectan a nuestro inquilino. Podemos ver los incidentes activos y los avisos en la sección Estado del servicio de Intune en la pestaña Service health and message center. Esta sección muestra solamente los incidentes que afectan a nuestro inquilino y no es necesario desplazarse al panel de estado de servicios de Microsoft 365 o al centro de mensajes. Además, en el Centro de mensajes de Intune podemos ver las comunicaciones informativas del equipo de servicio de Intune, como los cambios recientes o próximos en el servicio.
***

## Unidad 4
### Carga de trabajo Solución de problemas + soporte
El panel Solución de problemas de Intune permite a los administradores y operadores de soporte técnico ver información de los usuarios y solucionar problemas relacionados con Intune. También muestra problemas de inscripción del usuario y sugerencias de corrección. Los operadores de soporte técnico pueden ser asignados a grupos de usuarios y utilizar este panel para resolver problemas. Cuando los usuarios contactan al soporte técnico, se introduce su nombre y se muestran datos útiles, como el estado del usuario, asignaciones, problemas de cumplimiento, problemas de dispositivo y errores de instalación de aplicaciones.
***

## Unidad 5
### Informes de Intune
Los informes de Intune permiten supervisar el estado y la actividad de los puntos de conexión en toda la organización, proporcionando datos sobre el cumplimiento, el estado y las tendencias de los dispositivos. Se organizan en áreas de enfoque operativo, organizativo, histórico y especialista, y existen informes disponibles para dispositivos no conformes, malware detectado, actualizaciones de características y más. La plataforma de informes proporciona una experiencia coherente y completa, con funciones de búsqueda, paginación, rendimiento y exportación.
***

## Unidad 6
### Análisis de puntos de conexión
Endpoint Analytics es una solución que se enfoca en mejorar la productividad del usuario final y reducir los costos de soporte técnico de TI, proporcionando información sobre la experiencia del usuario. Esto ayuda a optimizar la experiencia del usuario con soporte técnico proactivo y detectar regresiones en la experiencia del usuario. Se centra en tres aspectos: recomendaciones de software, scripting de corrección proactiva y rendimiento de inicio. Los problemas de la experiencia del usuario pueden deberse a hardware heredado, configuraciones de software que no están optimizadas para la experiencia del usuario final y problemas causados por actualizaciones y cambios de configuración.

## Unidad 7
### Revisión del estado de los conectores
El panel Estado de inquilino en Intune permite a los usuarios ver el estado de todos los conectores disponibles, que son conexiones establecidas con servicios externos. El estado de los conectores se basa en la última hora de sincronización realizada correctamente o en la marca de tiempo de expiración del certificado o credencial requeridos para establecer la conexión. La lista de conectores se muestra en orden de incorrecto a correcto, y los usuarios pueden seleccionar un conector para ver detalles y opciones de configuración.
***

## Unidad 8
### Estado de clientes con administración conjunta
La administración conjunta combina la capacidad de Intune para comunicarse con dispositivos incluso cuando no están en la red, con la capacidad de Configuration Manager para informar del 98% de los clientes en buen estado. Esto permite detectar, evaluar y proporcionar visibilidad en todos los clientes en tiempo real, y también agrega la compatibilidad necesaria para las actualizaciones de cumplimiento a través de todos los clientes conectados. La utilidad CCMeval supervisa y corrige automáticamente el estado del cliente, pero esta capacidad se basa en un dispositivo que se encuentra física o virtualmente en la red interna. 

La administración conjunta soluciona este problema y proporciona información de marca de tiempo para la validez de los datos, lo que indica si los dispositivos están en buen estado, pueden conectarse, pueden instalar aplicaciones o pueden actualizar a las compilaciones necesarias del SO.
***