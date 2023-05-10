# Evaluación de la preparación de la implementación

## Introducción
En resumen, este módulo aborda la transición de la administración tradicional a la moderna en cuanto a la implementación de sistemas operativos en las organizaciones. A pesar de la aparición de soluciones basadas en la nube que han simplificado muchos procesos, las herramientas locales siguen siendo importantes en la administración moderna. El módulo describe los cambios en la administración y analiza dónde encajan mejor las soluciones locales en la empresa actual.

### Objetivos: Después de completar este módulo, podrá

* Describir los aspectos básicos del uso de imágenes en métodos de implementación tradicionales
* Describir las ventajas, limitaciones y decisiones clave al planear una implementación de Windows con Microsoft Deployment Toolkit (MDT)
* Describir cómo Configuration Manager se basa en MDT y cómo ambos pueden funcionar en armonía
* Explicar las diferentes opciones y consideraciones al elegir la experiencia de interacción del usuario durante la implementación y qué métodos y herramientas admiten estas experiencias

## Unidad 2: Evaluación de los métodos de implementación tradicionales
Los métodos de implementación tradicionales para los sistemas operativos, como la creación de imágenes, siguen siendo compatibles con Windows 11 y versiones posteriores. Los administradores pueden elegir entre utilizar la imagen predeterminada del sistema operativo o crear una imagen personalizada que incluya las configuraciones y las aplicaciones deseadas. 

Sin embargo, el uso de imágenes personalizadas requiere más tiempo y esfuerzo para crear y mantener las imágenes. Las organizaciones pueden optar por imágenes finas que contengan solo el sistema operativo y algunos controladores necesarios, y luego aplicar las configuraciones y las aplicaciones después de la implementación. Aunque esto supone más trabajo al principio, es más fácil de administrar a largo plazo. Las imágenes gruesas pueden parecer una opción atractiva al principio, pero con el tiempo, se vuelven más difíciles de administrar y mantener.

## Unidad 3: Configuración de Microsoft Deployment Toolkit para la implementación de cliente
Microsoft Deployment Toolkit (MDT) es una herramienta que permite automatizar la implementación de servidores y escritorios. Es importante entender que MDT se adapta a un escenario específico en el que es probable que los dispositivos se compilen y administren de forma local, por lo que debe planearse su uso en conjunto con otras herramientas de administración e implementación modernas, como Windows Autopilot y Microsoft Intune.

Para habilitar una implementación correcta de Windows, se deben configurar los requisitos previos de MDT, incluyendo el entorno de Active Directory Domain Services, un servidor con Windows 2016 o una versión posterior, Windows ADK, servicios de implementación de Windows y Windows Server Update Services.

MDT ofrece numerosas herramientas para ayudar en la planificación e implementación de Windows, incluyendo la compatibilidad con clientes de Windows 10 o versiones posteriores, la capacidad de automatizar tareas secuenciales, la implementación de una interfaz de capacitación del usuario, el seguimiento del estado de las implementaciones y la personalización detallada.

Después de instalar MDT, se pueden utilizar varios componentes conjuntamente, como imágenes de arranque, scripts de inicio y la herramienta de migración de estado de usuario (USMT). Todo esto permite planear, compilar y mantener la entrega de Windows a dispositivos nuevos o existentes que requieren una recompilación.

## Unidad 4: Administración e implementación de imágenes mediante Microsoft Deployment Toolkit
En esta unidad se presenta cómo crear, administrar e implementar imágenes mediante Microsoft Deployment Toolkit (MDT). Para normalizar la configuración del sistema operativo entregado a los usuarios, se puede utilizar MDT para crear imágenes de referencia con la configuración necesaria, basándose en algunos de los requisitos previos como un recurso compartido de implementación y reglas y opciones de configuración.

Antes de crear una secuencia de tareas de MDT, es necesario agregar todas las aplicaciones y scripts que se quieran instalar en el recurso compartido de laboratorio de compilación de MDT. Si se necesitan varias aplicaciones, se puede usar Windows PowerShell para acelerar el proceso.

Para crear una captura y, a continuación, implementar Windows 11 o posterior con MDT, es necesario crear una secuencia de tareas, que es un conjunto secuencial de pasos que se referencian a varios componentes importados en MDT hasta ese punto, como imágenes del sistema operativo y aplicaciones. Al crear una secuencia de tareas con el asistente de MDT, se presentan varias plantillas para ayudar en cada escenario. Algunos de los pasos clave de la secuencia de tareas de implementación incluyen la recopilación de información, la creación de particiones en el disco, la aplicación de una imagen del sistema operativo, la inserción de controladores y la instalación de aplicaciones.

