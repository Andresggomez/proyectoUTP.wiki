# Inscripción de dispositivos mediante Microsoft Configuration Manager

## Introducción


### Objetivos: Al finalizar este módulo, podrá hacer lo siguiente:

* Describir Microsoft Configuration Manager.
* Conocer las ventajas de administrar un cliente con Configuration Manager.
* Implementar el cliente de Configuration Manager.
* Supervisar el cliente de Configuration Manager.
* Administrar dispositivos de Configuration Manager.

## Unidad 2: Implementación del cliente de Microsoft Configuration Manager
En este artículo se destaca la importancia de la instalación del cliente de Microsoft Configuration Manager en un dispositivo Windows, ya que permite a los administradores de TI realizar un seguimiento del software y el hardware, y administrar e implementar aplicaciones de sistema operativo y LOB. También se mencionan las posibles ventajas para el usuario final, como un amplio catálogo de software de autoservicio y la capacidad de configurar las horas de trabajo para minimizar las interrupciones.

Se presentan varias opciones para implementar el cliente de Configuration Manager, como la inserción del cliente desde la consola de Configuration Manager, la implementación manual mediante archivos de origen de instalación y la implementación de SO. También se destaca Microsoft Intune como un método moderno para la administración conjunta que impulsa la instalación del cliente de Configuration Manager y registra el dispositivo con Cloud Management Gateway. En resumen, este artículo proporciona información útil para los administradores de TI que buscan implementar el cliente de Configuration Manager de manera efectiva en sus dispositivos Windows.

## Unidad 3: Supervisión del cliente de Microsoft Configuration Manager
La Supervisión del cliente de Microsoft Configuration Manager implica el monitoreo y administración de dispositivos con el cliente de Configuration Manager instalado desde la consola de Configuration Manager. Hay varios estados integrados que pueden alertar sobre problemas o necesidades de atención en un cliente, incluyendo el estado de conexión del cliente, la actividad del cliente, el usuario principal, la compilación del sistema operativo y la comprobación del cliente. 

El estado de conexión del cliente se establece a través de mensajes de estilo ping enviados al punto de administración asignado, y si no se recibe respuesta después de cinco minutos, se considera que el cliente está sin conexión. La actividad del cliente se mide por las acciones realizadas en los últimos siete días, y el usuario principal se calcula en función de los inicios de sesión más frecuentes en un período de 60 días. La compilación del sistema operativo se puede ver sin necesidad de conexión remota o inventario adicional, y la comprobación del cliente evalúa el dispositivo y puede corregir algunos de los problemas que se encuentren. La corrección puede configurarse para no ejecutarse en dispositivos específicos, y la administración conjunta mediante Configuration Manager suele ser la opción más adecuada para escenarios avanzados de corrección de cumplimiento.

## Unidad 4: Administración del cliente de Microsoft Configuration Manager
