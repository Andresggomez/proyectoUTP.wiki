# Evaluación de la preparación de la implementación

## Introducción
En este módulo se enfatiza en la importancia de una implementación eficaz y automatizada del escritorio para lograr un ahorro significativo en los costos de una organización. Para lograrlo, es crucial identificar el software, el hardware y la infraestructura de red actuales. Se proporciona información sobre herramientas que pueden ayudar a realizar evaluaciones detalladas de las implementaciones existentes, así como algunos de los desafíos que se podrían enfrentar al realizar estas evaluaciones. Identificar lo que se puede y no se puede actualizar es clave para planear correctamente una implementación de escritorio.

### Objetivos: Después de completar este módulo, podrá

* Describir las directrices para una implementación de escritorio empresarial eficaz.
* Explicar cómo evaluar el entorno actual.
* Describir las herramientas que puede usar para evaluar el entorno actual.
* Describir los métodos para identificar y mitigar los problemas de compatibilidad de aplicaciones.
* Explicar las consideraciones para planear un lanzamiento por fases.

## Unidad 2: Examen de las directrices de implementación

Paso | Acción a tomar
-- | --
1 | Realice un inventario y establezca un mapa de red de los equipos cliente, servidores y otros servicios de red pertinentes existentes.
2 | Determine qué hardware puede reutilizar para la nueva implementación de equipos y qué tipos debe retirar.
3 | Determine qué aplicaciones puede volver a implementar en los nuevos sistemas de escritorio.
4 | Defina una estrategia para abordar las aplicaciones que la nueva plataforma no puede admitir.
5 | Reduzca los costos mediante el uso de Hyper-V en Windows Server, Windows Virtual Desktop, Servicios de Escritorio remoto, Endpoint Manager y System Center.
6 | Establezca un proceso para capturar los datos, la configuración y las preferencias del usuario en los sistemas implementados actualmente.
7 | Proporcione un método para realizar una copia de seguridad de todos los datos pertinentes en los equipos implementados actualmente.
8 | Proporcione un proceso integral para la implementación de escritorio real.
9 | Cree un plan para entrenar a los usuarios en los sistemas de escritorio actualizados.

En cuanto a las herramientas que se pueden utilizar para realizar una evaluación detallada de las implementaciones existentes, se pueden utilizar el Microsoft Assessment and Planning (MAP) Toolkit, Microsoft Deployment Toolkit (MDT), System Center Configuration Manager (SCCM), y System Center Operations Manager (SCOM).

## Unidad 3: Exploración de las herramientas de preparación
Para llevar a cabo una implementación correcta y efectiva de Windows, es importante evaluar el estado actual del entorno y planificar en consecuencia. Existen varias herramientas disponibles para ayudar en esta tarea, las cuales permiten identificar posibles problemas que podrían afectar la implementación.

**Microsoft Intune** es una solución de administración de dispositivos y aplicaciones basada en la nube que ayuda a las organizaciones a mantener el cumplimiento y el control corporativos mientras proporciona a los empleados acceso a los dispositivos y las aplicaciones que necesitan para ser productivos. Intune ofrece una serie de funcionalidades, que incluyen administración de claves en la entrega de aplicaciones, virtualización de escritorio, administración de dispositivos y seguridad. Además, Intune permite a las organizaciones ver informes y ejecutar consultas en los recursos que administra, incluido el inventario completo del sistema operativo, el software y el hardware. En general, Microsoft Intune es una herramienta útil para las organizaciones que desean administrar de manera eficaz sus dispositivos y aplicaciones en la nube y garantizar el cumplimiento y la seguridad corporativos.

**Análisis de puntos de conexión** es un servicio en la nube que proporciona informes sobre el rendimiento y la calidad de la experiencia que ofrece su organización a los usuarios. También puede generar informes de preparación de hardware para Windows 11, donde se identifican los dispositivos que son compatibles y aquellos que no cumplen los requisitos. A diferencia de Análisis de escritorio, Análisis de puntos de conexión no requiere Configuration Manager, aunque puede utilizar dispositivos administrados en conjunto con esta herramienta.

## Unidad 4: Evaluación de la compatibilidad de aplicaciones
Este texto habla sobre la importancia de evaluar la compatibilidad de las aplicaciones al cambiar de sistema operativo y cómo hacerlo. Aunque la mayoría de las aplicaciones y hardware diseñados para versiones anteriores de Windows funcionarán en Windows 11, algunas aplicaciones de seguridad y aplicaciones que realizan llamadas de kernel de bajo nivel que no utilizan la interfaz de programación de aplicaciones (API) de Windows estándar pueden no funcionar. Además, los cambios en la arquitectura y la eliminación de algunos componentes pueden afectar a las aplicaciones que dependen de ellos. 

Es importante evaluar las aplicaciones que se utilizan y priorizarlas para probar su compatibilidad en Windows 11. Si se detecta algún problema de compatibilidad, se pueden usar varias opciones de mitigación, como modificar la configuración de la aplicación, aplicar actualizaciones, ejecutar la aplicación en un entorno virtualizado o usar características de compatibilidad de aplicaciones.

## Unidad 5: Exploración de herramientas para la mitigación de compatibilidad de aplicaciones
En este artículo se presentan diversas herramientas que pueden utilizarse para mitigar los problemas de compatibilidad de las aplicaciones. La primera herramienta es el Application Compatibility Toolkit (ACT), que es un conjunto de herramientas que se usan durante el proceso de prueba de compatibilidad de aplicaciones. ACT consta de varias características, como la base de datos de problemas conocidos de aplicaciones y las herramientas Administrador de compatibilidad y Analizador de configuración. ACT mitiga los problemas de compatibilidad mediante la asociación de correcciones de compatibilidad (shims) a las aplicaciones.

Otra herramienta es el Cliente Hyper-V, que permite proporcionar un entorno local virtualizado en el que las versiones anteriores de Windows se pueden ejecutar en máquinas virtuales. Al utilizar esta herramienta para mitigar posibles problemas de compatibilidad, se debe tener en cuenta el hardware del cliente y asegurarse de que tenga suficiente procesador, memoria y espacio en disco para admitir este método.

También se mencionan los Servicios de Escritorio remoto (RDS), que permiten conectarse a un equipo remoto para usar los recursos y aplicaciones que contiene. Además, se puede usar RemoteApp de Windows Server 2016 para proporcionar la misma funcionalidad, excepto que RemoteApp ejecuta la aplicación dentro de su propia ventana dentro del escritorio del usuario.

Por último, se presentan las soluciones Azure Virtual Desktop y Windows 365, que combinan la tecnología de virtualización RDS e Hyper-V para proporcionar una experiencia de usuario más personalizada y compartimentada. Esto permite a los administradores implementar y administrar máquinas virtuales más fácilmente sin depender del hardware cliente o de la compatibilidad de la aplicación con un sistema operativo servidor. Además, se pueden crear colecciones de escritorios que los usuarios compartan o máquinas virtuales personales dedicadas que se puedan mantener y administrar como dispositivos físicos.

## Unidad 6: Preparación de la red y el directorio para la implementación
Preparación de la red y el directorio para la implementación es una tarea importante antes de cualquier implementación para asegurar que el proceso se realice sin problemas y sin afectar negativamente el rendimiento de la red. Es necesario planificar la capacidad de la infraestructura de la red y considerar el ancho de banda y la confiabilidad de la red para determinar el número de dispositivos que se pueden implementar a la vez.

La optimización de la distribución y BranchCache son dos servicios que ayudan a reducir el consumo de ancho de banda durante la implementación de actualizaciones y aplicaciones de Windows. El primero permite compartir el trabajo de descarga de paquetes entre varios dispositivos de la implementación utilizando una caché distribuida, mientras que el segundo replica archivos desde una ubicación central a un dispositivo local como un servidor y permite a los clientes descargar datos hospedados localmente en lugar de consumir ancho de banda de WAN.

BITS es otro servicio que permite a los programadores y administradores del sistema descargar o cargar archivos en servidores web HTTP y recursos compartidos de archivos SMB, teniendo en cuenta el costo de la transferencia y del uso de red. BITS utiliza el ancho de banda de red inactivo para transferir archivos y se adapta a las interrupciones de la red, incluso después de un reinicio.

Es importante tener en cuenta que estos servicios tienen requisitos específicos para su uso, como el acceso a Internet y la configuración adecuada de los dispositivos para utilizarlos. Los detalles específicos sobre cómo configurar y utilizar estos servicios se pueden encontrar en la documentación correspondiente de Microsoft.

## Unidad 7: Planeamiento de un piloto
El proceso de planificación de un piloto consta de tres fases principales:

Fase 1: Equipo de TI y agentes internos pioneros: En esta fase, se comienza con un grupo pequeño y selecto de usuarios, entre los cuales se encuentra el equipo de TI y los entusiastas que se ofrecen como voluntarios para el acceso anticipado. La idea es probar las comunicaciones, los impactos del cambio y la eficacia de las comunicaciones y el entrenamiento.

Fase 2: Piloto: Una vez que se ha pasado la fase de agentes internos pioneros, se puede ampliar la prueba a un conjunto más amplio de usuarios representativos de los distintos roles de usuario, tipos de dispositivos, aplicaciones y complementos de Office.

Fase 3: Implementación más amplia en producción: Esta fase implica la implementación completa en el ambiente de producción después de haber perfeccionado los procesos, la comunicación, el entrenamiento y las herramientas de autoservicio. Aquí, se usan los datos de diagnóstico recopilados para dirigirse a más dispositivos, aplicaciones, complementos, etc.

Es importante involucrar a los usuarios y recopilar sus observaciones y retroalimentación en cada fase del proceso. Además, se debe realizar una planificación cuidadosa, incluyendo la creación de planes de comunicación y entrenamiento y la identificación de períodos críticos que deben evitarse durante la implementación. La implementación por fases mediante anillos de implementación es una buena práctica para reducir el riesgo potencial y validar el enfoque a medida que se avanza.



