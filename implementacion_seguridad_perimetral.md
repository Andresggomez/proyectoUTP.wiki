# Implementación de la seguridad perimetral


## Introducción

Piense en la seguridad en capas. Primero debe bloquear el perímetro y, a continuación, realizar el bloqueo interno de cada capa. Cuanto más trabajo y costo tiene que invertir un actor malintencionado para obtener información valiosa, más probable es que lo deje tranquilo.

### Escenario
Un ingeniero de seguridad usa características de seguridad perimetral para bloquear el tráfico fuera de los recursos de red principales. Deberá trabajar en tareas como las siguientes:

1. Configurar la protección contra DDoS (denegación de servicio)
2. Configurar y mantener firewalls
3. Usar rutas dedicadas y un dispositivo de red para proteger la red

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Definir la defensa en profundidad
* Proteger el entorno de ataque por denegación de servicio
* Proteger las soluciones con firewalls y VPN
* Explorar la configuración de la seguridad perimetral de un extremo a otro en función de la posición de seguridad

***

## Unidad 2
### Definir la defensa en profundidad

La defensa en profundidad es un enfoque de seguridad que implica el uso de múltiples controles de seguridad para mitigar el riesgo para una organización en caso de que falle un control principal. Este enfoque se basa en considerar la probabilidad y el riesgo potencial de que un control de seguridad falle y la eficacia de los controles adicionales.

En Azure, Microsoft aplica este enfoque de seguridad en sus servicios en la nube mediante múltiples capas de defensa que abarcan las aplicaciones de datos, las máquinas virtuales, las directivas de red y la seguridad física. También se utiliza la microsegmentación de red para crear zonas seguras en los centros de datos e implementaciones de Azure que permiten aislar las cargas de trabajo y protegerlas de manera individual.

Además, se recomienda adoptar una estrategia de Confianza cero basada en identidades de aplicación, dispositivo y usuario para eliminar la necesidad de un juego de predicciones y otorgar acceso solo en el momento del acceso. Se pueden utilizar grupos de seguridad de red de Azure para los controles de acceso básicos, mientras que los grupos de seguridad de aplicación permiten definir directivas de seguridad de red pormenorizadas. También se pueden utilizar soluciones de terceros como la solución de contraseña de administrador local (LAPS) o una instancia de terceros de Privileged Access Management para establecer contraseñas de administrador local seguras y el acceso a ellas de forma puntual. Además, los terceros ofrecen enfoques de microsegmentación que pueden mejorar los controles de red mediante la aplicación de principios de confianza cero a las redes que controla con recursos heredados en ellos.

* Se pueden utilizar grupos de seguridad de red de Azure para los controles de acceso básico de capa 3 y 4 entre las redes virtuales de Azure, sus subredes e Internet.
* Los grupos de seguridad de aplicación permiten definir directivas de seguridad de red pormenorizadas en función de las cargas de trabajo, centradas en aplicaciones en lugar de direcciones IP explícitas.
* Azure Web Application Firewall y Azure Firewallse pueden usar para controles de acceso a la red más avanzados que requieren compatibilidad con el nivel de aplicación.
* La solución de contraseña de administrador local (LAPS) o una instancia de terceros de Privileged Access Management pueden establecer contraseñas de administrador local seguras y el acceso a ellas de forma puntual.
***

## Unidad 3
### Exploración de la seguridad de red virtual

Este tema habla sobre la exploración de la seguridad de red virtual en Azure. Se mencionan los componentes de red de Azure y su terminología clave, como las redes virtuales, que permiten conectar de forma segura los recursos de Azure entre sí por medio de redes virtuales. También se habla sobre la conectividad de vínculo WAN dedicada a la red local y una red virtual de Azure con ExpressRoute, y cómo puede utilizarse el Administrador de tráfico de Azure para enrutar las solicitudes de los usuarios de forma inteligente entre instancias de la aplicación.

Las redes virtuales se componen de subredes, que permiten a las organizaciones usar redes virtuales para conectar recursos y configurar y controlar la conectividad entre los recursos de Azure, como máquinas virtuales y equilibradores de carga. El ámbito de una red virtual es una región individual de Azure, y el ámbito de las subredes, como el de las redes virtuales, es una región individual de Azure.

Además, se menciona que las máquinas virtuales, los equilibradores de carga de Azure y las puertas de enlace de aplicación de una sola red virtual requieren direcciones de protocolo de Internet (IP) únicas, y se explican los tipos de direcciones IP, privadas y públicas, que se utilizan en una red virtual.

Por último, se menciona la importancia de planear un esquema de direccionamiento IP dentro de una red virtual de Azure para controlar las direcciones IP dinámicas asignadas a máquinas virtuales y servicios en la nube, y cómo las subredes pueden utilizarse para el aislamiento lógico y relacionado con la seguridad de los recursos de Azure.
***

## Unidad 4
### Habilitar la protección de Denegación de servicio distribuido (DDoS)

Un ataque DDoS es aquel que tiene como objetivo interrumpir el acceso a servicios o sistemas. Si el ataque se origina desde una ubicación, se denomina DoS. Si el ataque se origina en varias redes y sistemas, se denomina DDoS (denegación de servicio distribuido). Para llevar a cabo estos ataques, se utilizan redes de robots (botnets), que son colecciones de sistemas conectados a Internet que un individuo controla y usa sin el conocimiento de sus propietarios. Estas redes se utilizan para el envío de spam, el almacenamiento de datos, DDoS o varias otras acciones que dependen de la persona que controla la red de robots.

Para diseñar y compilar para la resistencia frente a DDoS se requiere planear y diseñar para una serie de modos de error. Es importante que la seguridad sea una prioridad a lo largo de todo el ciclo de vida de una aplicación, desde el diseño y la implementación a las operaciones. Además, se deben considerar los cinco pilares de calidad del software: escalabilidad, disponibilidad, resistencia, administración y seguridad.

Es fundamental garantizar que una aplicación es lo suficientemente resistente como para controlar un DoS destinado a la aplicación misma. Se pueden utilizar características de seguridad y privacidad integradas en la plataforma Azure, como el Ciclo de vida de desarrollo de seguridad (SDL) de Microsoft, que aborda la seguridad en cada fase de desarrollo y se asegura de que Azure se actualice continuamente para que sea aún más seguro.


## Unidad 5
### Configuración de una implementación de protección de denegación de servicio distribuido

Un ataque DDoS es aquel que tiene como objetivo interrumpir el acceso a servicios o sistemas. Si el ataque se origina desde una ubicación, se denomina DoS. Si el ataque se origina en varias redes y sistemas, se denomina DDoS (denegación de servicio distribuido). Para llevar a cabo estos ataques, se utilizan redes de robots (botnets), que son colecciones de sistemas conectados a Internet que un individuo controla y usa sin el conocimiento de sus propietarios. Estas redes se utilizan para el envío de spam, el almacenamiento de datos, DDoS o varias otras acciones que dependen de la persona que controla la red de robots.

Para diseñar y compilar para la resistencia frente a DDoS se requiere planear y diseñar para una serie de modos de error. Es importante que la seguridad sea una prioridad a lo largo de todo el ciclo de vida de una aplicación, desde el diseño y la implementación a las operaciones. Además, se deben considerar los cinco pilares de calidad del software: escalabilidad, disponibilidad, resistencia, administración y seguridad.

Es fundamental garantizar que una aplicación es lo suficientemente resistente como para controlar un DoS destinado a la aplicación misma. Se pueden utilizar características de seguridad y privacidad integradas en la plataforma Azure, como el Ciclo de vida de desarrollo de seguridad (SDL) de Microsoft, que aborda la seguridad en cada fase de desarrollo y se asegura de que Azure se actualice continuamente para que sea aún más seguro.

Para diseñar aplicaciones que escalen horizontalmente y puedan satisfacer las demandas de una carga amplificada, se deben diseñar las aplicaciones para que escalen horizontalmente. Si la aplicación depende de una única instancia de un servicio, se crea un único punto de error. El aprovisionamiento de varias instancias hace que el sistema sea más resistente y más escalable. Para Azure App Service, se puede seleccionar un Plan de App Service que ofrezca varias instancias. Para Azure Cloud Services, se puede configurar cada uno de los roles para utilizar varias instancias. Para Azure Virtual Machines, se debe asegurar que la arquitectura de la máquina virtual incluya más de una máquina virtual y de que cada máquina virtual esté incluida en un conjunto.
***

## Unidad 6
### Exploración de las características de Azure Firewall

Azure Firewall es un servicio de seguridad de red administrado y basado en la nube que bloquea el tráfico de manera predeterminada y protege los recursos de red virtual de Azure. Sus características incluyen alta disponibilidad integrada, escalabilidad sin restricciones, reglas de filtrado de nombre de dominio completo de aplicación y reglas de filtrado de tráfico, etiquetas de dominio calificados, compatibilidad con la traducción de direcciones de red de origen saliente, compatibilidad con la traducción de direcciones de red de destino entrante y registro de Azure Monitor. 

Azure Firewall tiene tres tipos de reglas: reglas NAT, reglas de red y reglas de aplicación. Las reglas NAT permiten configurar la conectividad de entrada mediante la configuración de la traducción de direcciones de red de destino. Azure Storage, por otro lado, proporciona un modelo de seguridad en capas que protege las cuentas de almacenamiento en un conjunto específico de redes admitidas y requiere la autorización adecuada en la solicitud.
***

## Unidad 7
### Implementación de Azure Firewall

El control del acceso de red saliente es fundamental en la seguridad de la red general. En Azure, una manera de controlarlo es mediante Azure Firewall, el cual permite configurar reglas de aplicación y de red que definen los nombres de dominio completos (FQDN), direcciones de origen, protocolo, puerto y dirección de destino que están permitidos en la subred. El tráfico está sujeto a las reglas de firewall configuradas cuando enruta el tráfico al firewall como puerta de enlace predeterminada de la subred.

Azure Firewall incluye etiquetas FQDN que representan un grupo de nombres de dominio completo (FQDN) asociados con los servicios de Microsoft conocidos, así como una colección de reglas integradas para FQDN de infraestructura que están permitidos de forma predeterminada.

Es posible supervisar Azure Firewall mediante los registros del firewall y los registros de actividad, y se pueden analizar en los registros de Azure Monitor o mediante otras herramientas como Excel y Power BI. Además, Azure Firewall también ofrece filtrado basado en inteligencia sobre amenazas, que alerta y deniega el tráfico desde y hacia los dominios y las direcciones IP malintencionados.

En cuanto a la lógica de procesamiento de reglas, se pueden configurar reglas NAT, reglas de red y reglas de aplicaciones en Azure Firewall, las cuales se procesan según el tipo de regla en orden de prioridad, de números inferiores a números mayores desde 100 hasta 65 000. También se pueden utilizar etiquetas de servicio para reducir la complejidad de la creación de reglas de seguridad, que representan un grupo de prefijos de direcciones IP administrados por Microsoft.
***

## Unidad 8
### Configuración de la tunelización forzada de VPN

La tunelización forzada es necesaria para redirigir todo el tráfico de Internet a través de una VPN de sitio a sitio para su inspección y auditoría, lo que es crítico para la seguridad en las políticas de TI de las empresas. En Azure, esto se logra mediante la configuración de rutas definidas por el usuario (UDR) en la red virtual. 

La subred de front-end no usa la tunelización forzada, mientras que las subredes de nivel medio y back-end sí la usan para restringir e inspeccionar el acceso a Internet desde las máquinas virtuales o servicios en la nube. La tunelización forzada se configura agregando una ruta predeterminada a la puerta de enlace VPN de Azure a través de UDR y asociando la tabla de enrutamiento a las subredes de la red virtual. Si no existen cargas de trabajo orientadas a Internet en las máquinas virtuales, también se puede aplicar la tunelización forzada a toda la red virtual.

## Unidad 9
### Creación de rutas definidas por el usuario y aplicaciones virtuales de red

En resumen, las rutas definidas por el usuario (UDR) son rutas personalizadas en Azure que reemplazan o agregan rutas a la tabla de enrutamiento de una subred. Las aplicaciones virtuales de red se pueden implementar en una red perimetral para proporcionar seguridad en la capa de aplicación. 

Una arquitectura de alta disponibilidad puede incluir varias aplicaciones virtuales de red en un conjunto de disponibilidad y un equilibrador de carga orientado a Internet para dirigir el tráfico a ellas. Las UDR y los NSG proporcionan seguridad en las capas 3 y 4, mientras que las aplicaciones virtuales de red proporcionan seguridad en la capa 7.
***

## Unidad 10
### Exploración de una topología en estrella tipo hub-and-spoke

La topología en estrella tipo hub-and-spoke es una arquitectura de referencia para la implementación de una red virtual en Azure. Esta topología consta de un centro, que es una red virtual en Azure que actúa como punto central de conectividad para la red local, y radios, que son redes virtuales emparejadas con el centro y que se pueden usar para aislar las cargas de trabajo. El tráfico fluye entre el centro y los radios a través de una conexión a ExpressRoute o a VPN Gateway.

Entre los usos habituales de esta arquitectura se incluyen cargas de trabajo implementadas en distintos entornos, como desarrollo, pruebas y producción, que requieren servicios compartidos como DNS, IDS, NTP o AD DS. Los servicios compartidos se colocan en la red virtual del centro, mientras que cada entorno se implementa en un radio para mantener el aislamiento. También se pueden implementar cargas de trabajo que no requieren conectividad entre sí, pero que necesitan acceso a los servicios compartidos.

La arquitectura consta de varios componentes, entre los que se encuentran la red local, el dispositivo VPN, la puerta de enlace de red virtual VPN o la puerta de enlace de ExpressRoute, la red virtual de centro, la subred de puerta de enlace y las redes virtuales radiales. Las puertas de enlace de red virtual se mantienen en la misma subred y las redes virtuales radiales se utilizan como radios en la topología en estrella tipo hub-and-spoke. El emparejamiento de red virtual se utiliza para conectar el centro a cada radio y permite la conexión de dos redes virtuales mediante una conexión de emparejamiento.

Esta arquitectura es útil para empresas que requieren un control centralizado sobre aspectos de seguridad, como un firewall en el concentrador como una red perimetral, así como la administración segregada de las cargas de trabajo en cada radio. Además, permite la implementación de cargas de trabajo en diferentes entornos y el acceso a servicios compartidos de manera segura.

