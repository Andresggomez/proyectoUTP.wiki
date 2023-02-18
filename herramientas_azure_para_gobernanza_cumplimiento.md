# Descripción de las características y herramientas de Azure para la gobernanza y el cumplimiento

## Introducción

En este módulo, se le presentarán algunas de las características y herramientas que puede usar para ayudar con la gobernanza de su entorno de Azure. También obtendrá información sobre las herramientas que puede usar para ayudar a mantener los recursos de acuerdo con los requisitos corporativos o normativos.

Objetivos de aprendizaje
Después de completar este módulo, podrá:

 - Descripción del propósito de Azure Blueprints
 - Descripción del propósito de Azure Policy
 - Descripción del propósito de bloqueos de recursos
 - Descripción de las ventajas del portal de confianza de servicios

***

## Unidad 2

Azure Blueprints es una herramienta de Microsoft Azure que permite estandarizar las implementaciones de entornos o suscripciones en la nube. Con Azure Blueprints, es posible definir configuraciones repetibles y directivas que se aplican a medida que se crean nuevas suscripciones, lo que permite una implementación rápida y consistente de entornos. Los componentes de la definición de un plano técnico se denominan artefactos y pueden contener parámetros configurables. 

Azure Blueprints también permite la supervisión de implementaciones mediante el control de versiones y la creación de un registro que asocia un recurso con el plano técnico que lo define. En resumen, Azure Blueprints simplifica y estandariza la implementación de entornos y suscripciones en la nube de Azure.

***

## Unidad 3

Azure Policy es un servicio de Azure que permite crear, asignar y administrar directivas que controlan o auditan los recursos. Las directivas aplican reglas en las configuraciones de los recursos para que sigan cumpliendo con los estándares corporativos. 

Azure Policy permite definir tanto directivas individuales como grupos de directivas relacionadas, lo que se conoce como iniciativas. Las directivas de Azure se pueden establecer en cada nivel y se heredan. Azure Policy incluye definiciones de iniciativas y directivas integradas para categorías como Almacenamiento, Redes, Proceso, Centro de Seguridad y Supervisión. 

En algunos casos, Azure Policy puede corregir automáticamente los recursos y configuraciones no conformes para garantizar la integridad del estado de los recursos. Las iniciativas de Azure Policy agrupan las directivas relacionadas y permiten un seguimiento más sencillo del estado de cumplimiento.

***

## Unidad 4

Los bloqueos de recursos son una medida de seguridad en Azure que impiden que los recursos de la nube críticos se eliminen o modifiquen por error. Aunque existen directivas de control de acceso basado en roles de Azure (RBAC de Azure) para proteger los recursos, los bloqueos de recursos agregan una capa adicional de protección. Hay dos tipos de bloqueos de recursos: "Eliminar" y "ReadOnly". Los bloqueos de recursos se pueden administrar en Azure Portal, PowerShell, la CLI de Azure o con una plantilla de Azure Resource Manager. Para modificar un recurso bloqueado, primero hay que quitar el bloqueo. Los bloqueos de recursos se aplican con independencia de los permisos RBAC.

***

## Unidad 6

El Portal de confianza de servicios de Microsoft es un portal que proporciona contenido, herramientas y recursos sobre las prácticas de seguridad, privacidad y cumplimiento de Microsoft para proteger los servicios en la nube y los datos de los clientes. Para acceder a algunos recursos, es necesario autenticarse con una cuenta de Servicios en la nube de Microsoft y aceptar un acuerdo de no divulgación. Las características y el contenido del portal se dividen en categorías, incluyendo Documentos de confianza, Sectores y regiones, Centro de confianza y recursos. El portal también permite a los usuarios guardar documentos en la página "Mi biblioteca" y recibir notificaciones cuando se actualicen.



