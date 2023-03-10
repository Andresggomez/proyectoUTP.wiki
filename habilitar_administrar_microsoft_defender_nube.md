# Habilitar y administrar Microsoft Defender para la nube


## Introducción

Microsoft Defender for Cloud es la ubicación central para establecer y supervisar la posición de seguridad de su organización. Puede ver qué soluciones cumplen las medidas de seguridad y qué sistemas deben protegerse.

### Escenario
Un ingeniero de seguridad utiliza Microsoft Defender for Cloud para supervisar, mantener y mejorar la posición de seguridad de una organización. Usted trabajará en tareas como las siguientes:

1. Implemente recomendaciones de seguridad de Microsoft Defender para la nube.
2. Revisar la puntuación de seguridad y tomar medidas al respecto.
3. Prevención de ataques con Microsoft Defender para la nube.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Definir los tipos más comunes de ciberataques
* Configuración de Microsoft Defender para la nube en función de la posición de seguridad
* Revisar la Puntuación de seguridad y elevarla
* Bloquear sus soluciones con la protección de cargas de trabajo de Microsoft Defender for Cloud
* Habilitar el acceso Just-In-Time y otras características de seguridad
***

## Unidad 2
### Revisión de la cadena de eliminación cibernética
La cadena de eliminación cibernética es una estructura de un ataque cibernético dirigido a un objetivo, que describe la progresión de un ciberataque desde el reconocimiento hasta la filtración de datos. Comprender la intención de un ataque puede ayudar a investigar y notificar el evento más fácilmente. Las alertas de Microsoft Defender for Cloud incluyen el campo "intención" para ayudar en este proceso.

La protección contra amenazas de Microsoft Defender for Cloud permite detectar y prevenir amenazas en el nivel de la infraestructura como servicio (IaaS), los servidores que no son de Azure y las plataformas como servicio (PaaS) de Azure. La protección contra amenazas incluye el análisis de la cadena de eliminación de fusión, que correlaciona de manera automática las alertas del entorno en función del análisis Cyber Kill Chain, con el fin de ayudar a comprender mejor todo el proceso de un ataque.

El modelo de cadena de eliminación en la nube explica cómo los atacantes intentan obtener acceso a cualquiera de los recursos que se ejecutan en la nube pública mediante un proceso de cuatro pasos: exposición, acceso, movimiento lateral y acciones. La exposición es donde los atacantes buscan oportunidades para obtener acceso a la infraestructura, aprovechando las vulnerabilidades o las credenciales no seguras. Durante la fase de acceso, los atacantes intentan aprovechar una exposición para obtener acceso a la infraestructura en la nube pública. En la fase de movimiento lateral, los atacantes detectan a qué recursos tienen acceso y buscan más credenciales. En la fase de acciones, los atacantes realizan acciones que provocan la filtración de datos, la pérdida de datos o el lanzamiento de otros ataques.

Cada fase tiene asociados diferentes tipos de ataques y se dirige a distintos subsistemas. Por ejemplo, los atacantes pueden obtener acceso a bases de datos y otra información confidencial durante la fase de desplazamiento lateral. Sin una herramienta de seguridad para notificar rápidamente el ataque, las organizaciones tardan una media de 101 días en detectar una infracción. Mientras tanto, en solo 24-48 horas después de una vulneración, el atacante tiene normalmente el control total de la red. El impacto financiero medio de la pérdida de datos alcanza ahora 1,23 millones de dólares para las empresas.
***

## Unidad 3
### Mitre Attack
El módulo de Mitre Attack que cubre técnicas basadas en la nube describe las tácticas y técnicas que representan la matriz de Mitre Attack. Este módulo abarca ocho aspectos, cada uno con varias técnicas específicas:

1. **Acceso inicial:** se refiere a las técnicas que un atacante utiliza para entrar en una red por primera vez. Estas técnicas pueden incluir phishing de objetivo definido y explotación de puntos débiles en servidores web de acceso público.

2. **Ejecución:** consiste en técnicas que dan lugar a la ejecución de código malicioso en un sistema local o remoto. Los adversarios pueden utilizar herramientas de acceso remoto y scripts de PowerShell para llevar a cabo la detección remota del sistema.

3. **Persistencia:** se refiere a técnicas que los adversarios utilizan para mantener el acceso a los sistemas después de reiniciarlos o cambiar las credenciales. Esto puede incluir reemplazar o secuestrar código legítimo o agregar código de inicio.

4. **Elevación de privilegios:** se refiere a técnicas que un atacante utiliza para obtener permisos de nivel superior en un sistema o red. Los atacantes a menudo pueden entrar y explorar una red sin privilegios, pero requieren permisos elevados para lograr sus objetivos.

5. **Evasión de defensa:** se refiere a técnicas que los adversarios utilizan para evitar ser detectados durante la vulneración. Estas técnicas incluyen desinstalar o deshabilitar el software de seguridad, ofuscar o cifrar datos y scripts, y abusar de procesos de confianza para ocultar y enmascarar el malware.

6. **Acceso a credenciales:** se refiere a técnicas para robar credenciales, como nombres de cuenta y contraseñas. Los atacantes pueden obtener credenciales mediante el registro de claves o el volcado de credenciales, lo que les da acceso a los sistemas, les hace más difícil de detectar y les da la oportunidad de crear más cuentas.

7. Detección: se refiere a técnicas que un atacante puede utilizar para obtener información sobre el sistema y la red interna. Esto les ayuda a observar y conocer el entorno antes de decidir cómo actuar y explorar lo que pueden controlar y lo que rodea su punto de entrada.

8. **Movimiento lateral:** se refiere a una serie de técnicas que los atacantes utilizan para acceder a sistemas remotos en una red y controlarlos. Para alcanzar su objetivo, a menudo requieren moverse por varios sistemas y cuentas.

9. **Recopilación:** el adversario busca recopilar información relevante para sus objetivos. Los datos pueden provenir de varios orígenes como unidades, exploradores, audio, vídeo y correo electrónico. Las técnicas comunes incluyen capturas de pantalla y entradas del teclado.

10. Comando y control: el adversario intenta comunicarse con los sistemas vulnerables dentro de una red víctima. Los adversarios tratan de imitar el tráfico normal para evitar ser detectados. Hay varios niveles de sigilo que un adversario puede usar dependiendo de la estructura de la red y las defensas de la víctima.

11. Filtración: el adversario intenta robar datos de la red. Después de recopilar los datos, los adversarios suelen empaquetarlos para evitar la detección comprimiéndolos y cifrándolos. Las técnicas para obtener datos pueden incluir la transferencia a través del canal de comando y control o un canal alternativo, así como la limitación del tamaño de la transmisión.

12. **Impacto:** el adversario busca interrumpir la disponibilidad o poner en peligro la integridad de los sistemas y datos manipulando los procesos empresariales y operativos. Las técnicas usadas para el impacto pueden incluir la destrucción o alteración de los datos. Los procesos empresariales pueden parecer normales, pero los adversarios los han modificado en su favor para avanzar hacia sus objetivos finales o vulnerar la confidencialidad.

## Unidad 4
### Implementar Microsoft Defender para la nube
Microsoft Defender for Cloud es una herramienta de administración de la seguridad en la nube y protección de cargas de trabajo en la nube que cubre recursos de Azure, locales y multinube. Proporciona una puntuación de seguridad que evalúa continuamente la posición de seguridad para informar sobre el progreso de los esfuerzos de seguridad. También ofrece recomendaciones para proteger las cargas de trabajo con acciones paso a paso y alertas en tiempo real para defenderlas. Defender for Cloud cubre los dos pilares generales de la seguridad en la nube: la Administración de la posición de seguridad en la nube (CSPM) y la Plataforma de protección de cargas de trabajo en la nube (CWP). 

En cuanto a la Administración de posturas de seguridad en la nube (CSPM), Defender for Cloud proporciona guía de protección para mejorar la seguridad de forma eficaz, visibilidad para entender la situación actual de seguridad y evaluación continua de recursos, suscripciones y organización en busca de problemas de seguridad. Defender for Cloud también ofrece recomendaciones de protección y analiza y protege las rutas de acceso de ataque por medio del grafo de seguridad en la nube.
***

## Unidad 5
### Implementación de Microsoft Defender for Cloud
Microsoft Defender for Cloud es una herramienta que proporciona características de administración de la posición de seguridad en la nube (CSPM) para ayudar a proteger los recursos de Azure. Las características básicas son gratuitas y están habilitadas por defecto en cualquier suscripción de Azure. Incluyen una puntuación de seguridad, directiva de seguridad y recomendaciones básicas, evaluación de seguridad de red y detección de recursos. El plan opcional CSPM proporciona funcionalidades avanzadas de administración de la posición de seguridad, como el análisis de rutas de ataque, Cloud Security Explorer y búsqueda avanzada de amenazas.

Para probar las características de seguridad mejoradas, se pueden habilitar de forma gratuita durante los primeros 30 días. Estas características mejoradas incluyen la protección contra amenazas en las cargas de trabajo de nube híbrida, evaluación de vulnerabilidades para máquinas virtuales, registros de contenedor y recursos de SQL, y seguridad en varias nubes, entre otras.

Para utilizar Defender for Cloud, es necesario tener una suscripción de Microsoft Azure con Defender for Cloud habilitado. También es importante tener en cuenta que Microsoft Defender for Cloud utiliza componentes de supervisión para recopilar datos de los recursos, y cada plan de Defender tiene sus propios requisitos para supervisar componentes, por lo que es importante implementar las extensiones necesarias en los recursos para obtener todas las ventajas de cada plan.
***

## Unidad 6
### Azure Arc
Azure Arc es una plataforma de administración local y multinube que simplifica el gobierno y la administración en entornos complejos que se extienden entre centros de datos, varias nubes y perímetros. Permite proyectar recursos existentes que no son de Azure y recursos locales en Azure Resource Manager y administrar máquinas virtuales, clústeres de Kubernetes y bases de datos como si se ejecutaran en Azure. Los usuarios pueden usar los servicios y funcionalidades de administración de Azure que conocen, independientemente de dónde se encuentren. Además, Azure Arc permite seguir utilizando operaciones de TI tradicionales al tiempo que se introducen prácticas de DevOps y configurar ubicaciones personalizadas como una capa de abstracción a partir del clúster de Kubernetes habilitado para Azure Arc y las extensiones de clúster.
***

## Unidad 7
### Funcionalidades de Azure Arc
Ofrece una plataforma de administración local y multinube coherente que simplifica el gobierno y la administración de entornos cada vez más complejos. Permite la gestión de servidores físicos de Windows y Linux, máquinas virtuales hospedadas fuera de Azure, clústeres de Kubernetes, servicios de datos de Azure y SQL Server. 

También permite la administración y control de los clústeres de Kubernetes a escala y la ejecución de los servicios de datos de Azure en cualquier entorno de Kubernetes. Otras funcionalidades incluyen la creación de ubicaciones personalizadas y la administración y ciclo de vida de las máquinas virtuales para los entornos de infraestructura hiperconvergida (HCI) de VMware vSphere y Azure Stack. Además, Azure Arc ofrece una experiencia unificada para ver los recursos habilitados para Azure Arc, independientemente de la herramienta de administración que se utilice.
***

## Unidad 8
### Pruebas comparativas de seguridad de Microsoft Cloud
El Microsoft Cloud Security Benchmark (MCSB) es un marco de seguridad integral que ofrece sugerencias y procedimientos recomendados para mejorar la seguridad de las cargas de trabajo, los datos y los servicios en Azure y en entornos multinube. El MCSB se basa en la guía completa de seguridad de Microsoft y del sector, que incluye el Cloud Adoption Framework, el Marco de Buena Arquitectura de Azure, el Taller para Directores de Seguridad de la Información (CISO) y otros marcos y estándares de procedimientos recomendados de seguridad del sector y de proveedores de servicios en la nube.

El MCSB aborda las áreas de control centradas en la nube y proporciona un único marco de control para satisfacer fácilmente los controles de seguridad de todas las nubes. También proporciona una experiencia de usuario uniforme para supervisar y aplicar el punto de referencia de seguridad multinube en Defender for Cloud. El MCSB se mantiene alineado con los estándares del sector, como el Center for Internet Security, el Instituto Nacional de Estándares y Tecnología, y la Industria de Tarjetas de Pago.

El MCSB incluye dominios de control como la seguridad de la red, la administración de identidades, el acceso con privilegios, la protección de datos y la administración de recursos. Además, el MCSB ofrece supervisión automatizada de controles para AWS en Microsoft Defender for Cloud, lo que permite supervisar el entorno y los recursos de AWS en Microsoft Defender for Cloud. En resumen, el MCSB es un marco de seguridad multinube integral que ayuda a las organizaciones a mejorar la seguridad de sus cargas de trabajo, datos y servicios en Azure y en entornos multinube.
***

## Unidad 9
### Configuración de directivas de Microsoft Defender for Cloud
Las políticas e iniciativas de seguridad son reglas y directrices de seguridad que se aplican a las suscripciones de Microsoft Defender for Cloud. Las iniciativas contienen una o varias directivas de seguridad que resultan en recomendaciones de seguridad para mejorar la posición de seguridad. Las definiciones de directiva son reglas específicas que controlan condiciones de seguridad, y se pueden crear definiciones personalizadas o usar las integradas. Para implementar estas definiciones de directiva, es necesario asignarlas, y se pueden habilitar o deshabilitar desde Azure Policy. 

Las iniciativas de seguridad son colecciones de definiciones de Azure Policy o reglas agrupadas para satisfacer un objetivo o propósito concreto, y ayudan a garantizar el cumplimiento de los requisitos de seguridad normativos o corporativos. La iniciativa predeterminada asignada automáticamente a todas las suscripciones en Microsoft Defender for Cloud son las pruebas comparativas de seguridad de Microsoft Cloud, y se basa en los controles del Centro de seguridad de Internet (CIS) y del Instituto Nacional de Normas y Tecnología (NIST). Defender for Cloud ofrece opciones para trabajar con iniciativas y directivas de seguridad, como ver y editar la iniciativa predeterminada integrada, agregar directivas personalizadas o incorporar estándares de cumplimiento normativo como iniciativas.
***

## Unidad 10
### Visualización y edición de directivas de seguridad
En resumen, Defender for Cloud utiliza Azure RBAC para controlar el acceso a los recursos y asigna roles de propietario, colaborador o lector a los usuarios según el nivel de acceso que necesitan. Los roles específicos de Defender for Cloud son Administrador de seguridad y Lector de seguridad. Los Administradores de seguridad tienen los mismos derechos que los Lectores de seguridad, pero también pueden actualizar la directiva de seguridad y descartar alertas.

Para editar las directivas de seguridad, se pueden usar diferentes herramientas, como la interfaz de programación de aplicaciones de transferencia de estado representacional (API REST) o Windows PowerShell. La pantalla "Directiva de seguridad" muestra las directivas asignadas a la suscripción o al grupo de administración seleccionado y se pueden editar o deshabilitar mediante los vínculos correspondientes.

En la lista de directivas, se puede ver la aplicación efectiva de la directiva en la suscripción o grupo de administración, y el efecto de las directivas puede ser Append, Audit, AuditIfNotExists, Deny, DeployIfNotExists o Disabled. Es importante tener en cuenta que el efecto más activo siempre tiene prioridad.
***

## Unidad 11
### Administración e implementación de recomendaciones de Microsoft Defender for Cloud
Una recomendación de seguridad es una acción que se debe realizar para proteger y fortalecer los recursos de una organización, que son identificados a través de una evaluación periódica del estado de cumplimiento de los recursos, en la que se identifican posibles configuraciones erróneas y puntos débiles de seguridad. Defender for Cloud es una plataforma que proporciona estas recomendaciones de seguridad. 

Estas recomendaciones se generan cuando una directiva de una iniciativa se compara con los recursos y se encuentra que uno o varios no se ajustan al cumplimiento normativo. Cada recomendación proporciona una breve descripción del problema, pasos para corregir el problema, y una lista de los recursos afectados. Además, las recomendaciones de seguridad contienen detalles adicionales que ayudan a comprender su importancia y cómo abordar la seguridad.
***

## Unidad 12
### Exploración de la puntuación de seguridad
La puntuación de seguridad es una característica principal de Microsoft Defender for Cloud que evalúa continuamente los recursos en distintas nubes en busca de problemas de seguridad. Luego, agrega todos los resultados en una sola puntuación para que los usuarios puedan saber de un vistazo su posición de seguridad actual: cuanto mayor sea la puntuación, menor será el nivel de riesgo identificado. 

La puntuación de seguridad es un valor porcentual y se muestra en Azure Portal y en Azure Mobile App. Para aumentar la seguridad, los usuarios deben revisar la página de recomendaciones de Defender for Cloud e implementar las instrucciones para corregir cada problema hasta que la recomendación desaparezca. Las recomendaciones se agrupan en controles de seguridad, y cada control es un grupo lógico de recomendaciones de seguridad relacionadas y refleja las superficies de ataque vulnerables. La puntuación solo mejora cuando se corrigen todas las recomendaciones para un solo recurso de un control.
***

## Unidad 13
### Definición de ataques por fuerza bruta
Los ataques por fuerza bruta son un método utilizado por los adversarios para adivinar contraseñas mediante un proceso repetitivo y sistemático, utilizando una lista de contraseñas comunes. Esto puede ser utilizado para acceder a cuentas sin conocimiento previo de las credenciales. Los servicios de administración en puertos comunes, como SSH, Telnet y FTP, son objetivos frecuentes de estos ataques. 

Para reducir la exposición a este tipo de ataques, se pueden tomar medidas como limitar el tiempo que los puertos están abiertos, implementar la autenticación de dos factores, aumentar la complejidad de las contraseñas y limitar el número de intentos de inicio de sesión. Además, se puede implementar un CAPTCHA para verificar que los usuarios sean humanos en lugar de programas automatizados. Microsoft Defender para la nube utiliza el gráfico de seguridad inteligente de Microsoft para detectar y actuar contra estos ataques.
***

## Unidad 14
### Implementación del acceso a máquinas virtuales Just-In-Time
La implementación del acceso a máquinas virtuales Just-In-Time en Azure es un proceso sencillo que se realiza a través del portal de Azure. Primero, se debe habilitar la característica de JIT para la suscripción de Azure y, a continuación, crear una directiva para especificar los puertos que se protegerán, el tiempo durante el cual estarán abiertos y las direcciones IP aprobadas que pueden acceder a ellos.

El primer paso para habilitar el acceso a máquinas virtuales Just-In-Time es ir al portal de Azure y seleccionar la suscripción que se quiere proteger. A continuación, se debe seleccionar "Acceso a máquinas virtuales Just-In-Time" en la pestaña de seguridad y seguir las instrucciones para habilitar la característica.

Una vez habilitado el acceso a máquinas virtuales Just-In-Time, se debe crear una directiva para especificar los puertos que se protegerán, el tiempo durante el cual estarán abiertos y las direcciones IP aprobadas que pueden acceder a ellos. Esto se puede hacer a través del portal de Azure o mediante la API de Azure Resource Manager.

La directiva se aplica a un conjunto de máquinas virtuales, lo que facilita la gestión de la seguridad de varias máquinas virtuales al mismo tiempo. La directiva también permite definir excepciones para puertos específicos y direcciones IP que se deben excluir de la protección.

Una vez creada la directiva, se debe asignar a un conjunto de máquinas virtuales en Azure. Esto se puede hacer a través del portal de Azure o mediante la API de Azure Resource Manager.

Después de asignar la directiva, se puede supervisar el acceso a las máquinas virtuales Just-In-Time a través del registro de actividad de Azure. El registro de actividad proporciona información sobre quién ha solicitado acceso, cuándo y desde qué dirección IP.

En resumen, la implementación del acceso a máquinas virtuales Just-In-Time en Azure es un proceso sencillo que proporciona una capa adicional de seguridad al bloquear el tráfico entrante a las máquinas virtuales y permitir el acceso sólo cuando sea necesario. La característica también proporciona una forma sencilla de auditar y supervisar el acceso a las máquinas virtuales protegidas.
***













