# Configuración de la seguridad de red


## Introducción
Es importante pensar en la seguridad en capas, y en el nivel de red. Debe bloquear la red con herramientas como grupos de seguridad, Bastion y Front Door. Cuando un actor malintencionado tiene que invertir tiempo y esfuerzo para entrar en su red u obtener acceso a los recursos si entra, más probable es que desista.

### Escenario
Un ingeniero de seguridad usa características de seguridad de red para restringir, supervisar y administrar el tráfico de red una vez que llega a la red de Azure. Trabajará en tareas como:

1. Configuración de grupos de seguridad de red y grupos de seguridad de aplicaciones.
2. Implementación de puntos de conexión de servicio y vínculos privados.
3. Configuración de Front Door y ExpressRoute.

### Objetivos de aprendizaje de este módulo:

* Implementación y configuración de grupos de seguridad de red para proteger las soluciones de Azure
* Configuración y bloqueo de puntos de conexión de servicio y vínculos privados
* Protección de las aplicaciones con Application Gateway, firewall de aplicaciones web y Front Door
* Configuración de ExpressRoute para ayudar a proteger el tráfico de red
***

## Unidad 2
### Exploración de grupos de seguridad de red (NSG)
En este modulo habla sobre la importancia de los Grupos de Seguridad de Red (NSG) en Azure, los cuales son reglas de seguridad que permiten o deniegan el tráfico de red en las máquinas virtuales en una red virtual de Azure. También se explica la diferencia en la conectividad a Internet entre las máquinas virtuales creadas mediante el modelo de implementación de Resource Manager y el modelo de implementación clásico.

Los NSG controlan el tráfico entrante y saliente que pasa a través de un adaptador de red en el modelo de implementación de Resource Manager, una máquina virtual en el modelo de implementación clásico, o una subred en ambos modelos. Cada regla consta de propiedades como nombre, dirección, prioridad, acceso, prefijo de dirección IP de origen, intervalo de puertos de origen, prefijo de dirección IP de destino, intervalo de puertos de destino y protocolo.

Existen reglas predeterminadas y predefinidas para el tráfico entrante y saliente, las cuales no se pueden eliminar pero sí invalidar. Las reglas predeterminadas permiten todo el tráfico entrante y saliente dentro de una red virtual, permiten el tráfico saliente hacia Internet y permiten el tráfico entrante hacia un equilibrador de carga de Azure. También existe una regla predeterminada en los conjuntos de reglas entrantes y salientes que deniega toda la comunicación de red.

Al crear una regla personalizada, se pueden usar etiquetas predeterminadas en los prefijos de la dirección IP de origen y destino para especificar categorías predefinidas de direcciones IP, como Internet, Virtual_network y Azure_loadbalancer. De esta manera, se puede mejorar la seguridad en la red virtual de Azure.
***

## Unidad 3
### Implementación de grupos de seguridad de red
El módulo de estudio "Implementación de grupos de seguridad de red" se enfoca en los límites que se deben considerar al implementar NSG en Azure. Por defecto, se pueden crear 100 NSG por región y suscripción, pero este límite se puede aumentar a 400 contactando al soporte técnico de Azure. Solo se puede aplicar un NSG a una máquina virtual, subred o adaptador de red, y por defecto, se pueden tener hasta 200 reglas en un único NSG, pero este límite se puede aumentar a 500 mediante contacto con el soporte técnico de Azure.

La aplicación de reglas de seguridad de red depende de la dirección del tráfico y la prioridad de las reglas de seguridad aplicadas. Por ejemplo, para el tráfico entrante, primero se evalúa el grupo de seguridad de red de la subred y luego el grupo de seguridad de red de la máquina virtual. Para el tráfico saliente, se evalúa primero el grupo de seguridad de red de la máquina virtual y luego el grupo de seguridad de red de la subred. Esto permite la aplicación de reglas de seguridad específicas y restringir el tráfico para máquinas virtuales específicas.

Para ayudar a proteger los recursos de Azure, es importante que la planificación de NSG sea un procedimiento operativo estándar (SOP) para las implementaciones. El módulo también incluye un ejemplo para permitir el tráfico de red hacia y desde Internet a través del puerto TCP 80 y cómo Azure procesa las reglas de entrada y salida para los grupos de seguridad de red.
***

## Unidad 4
### Creación de grupos de seguridad de aplicaciones
En este tema se habla sobre los grupos de seguridad de aplicaciones (ASG), los cuales permiten configurar la seguridad de la red basándose en la estructura de una aplicación. Se pueden agrupar máquinas virtuales y definir directivas de seguridad de red basadas en esos grupos, lo que permite reutilizar la directiva de seguridad a escala sin necesidad de mantener manualmente direcciones IP explícitas. 

Los ASG tienen ciertas restricciones, como límites en el número de ASG que se pueden tener en una suscripción, y no se pueden especificar varios ASG en el origen o destino de una regla de seguridad. Además, todas las interfaces de red asignadas a un ASG deben existir en la misma red virtual. La combinación de los grupos de seguridad de aplicaciones y los grupos de seguridad de red permite una única experiencia de administración, aumento de los límites en varias dimensiones, simplificación y una integración en la estructura sin fisuras en el ámbito de la seguridad de la red.
***

## Unidad 5
### Habilitación de puntos de conexión de servicio
El módulo de estudio "Habilitación de puntos de conexión de servicio" se refiere a la funcionalidad de Azure que permite a los usuarios proteger los recursos de servicio de Azure en la red virtual mediante la extensión de la identidad de la red virtual al servicio. Los puntos de conexión de servicio proporcionan una mayor seguridad al eliminar totalmente el acceso público a Internet a los recursos y solo permitir el tráfico que procede de la red virtual.

La utilización de los puntos de conexión de servicio también permite un enrutamiento óptimo al tráfico de Azure desde la red virtual. Además, la configuración de los puntos de conexión de servicio es sencilla y no requiere dispositivos NAT o de puerta de enlace, lo que reduce la sobrecarga de administración.

Es importante destacar que con los puntos de conexión de servicio, las direcciones IP de origen de las máquinas virtuales en la subred para el tráfico de servicio pasan de utilizar direcciones IPv4 públicas a utilizar direcciones IPv4 privadas. Por lo tanto, las reglas existentes de firewall de servicio de Azure que utilizan direcciones IP públicas dejarán de funcionar con este cambio. Los usuarios deben asegurarse de que las reglas de firewall del servicio de Azure permitan este cambio antes de configurar los puntos de conexión de servicio. También es posible que experimenten una interrupción temporal del tráfico de servicio desde esta subred mientras configuran los puntos de conexión de servicio.

En resumen, la habilitación de puntos de conexión de servicio es una forma segura y eficiente de proteger los recursos de servicio de Azure en la red virtual, permitiendo un enrutamiento óptimo al tráfico de Azure y reduciendo la sobrecarga de administración.
***

## Unidad 6
### Configuración de servicios de punto de conexión de servicio
La configuración de servicios de punto de conexión de servicio es útil en varios escenarios, como la protección de servicios de Azure de varias subredes dentro de una red virtual o entre varias redes virtuales, filtrar el tráfico saliente desde una red virtual a los servicios de Azure mediante la implementación de una aplicación virtual de red dentro de la red virtual y proteger los recursos de servicio de Azure para subredes de servicio administrado mediante la configuración de un punto de conexión de servicio en la subred de servicio administrada. 

También es posible limitar el acceso de REST a los blobs en páginas para determinadas redes mediante puntos de conexión de servicio y reglas de red de Azure Storage.
***


## Unidad 7
### Implementación de vínculos privados
El servicio Azure Private Link utiliza un modelo de flujo de llamadas de aprobación en el que el consumidor solicita una conexión al proveedor de servicios y este decide si permitir o no la conexión. Hay dos métodos de aprobación: automático y manual. En el método automático, si el consumidor tiene permisos RBAC sobre el recurso del proveedor, la conexión se aprobará automáticamente. 

En el método manual, la solicitud de conexión aparece como pendiente y el proveedor debe aprobarla manualmente. El proveedor de servicios tiene la opción de aprobar, rechazar o eliminar conexiones de punto de conexión privado. El portal es el método preferido para administrar conexiones de punto de conexión privado en los recursos de PaaS de Azure.
***

## Unidad 8
### Implementación de una puerta de enlace de aplicación de Azure
La implementación de una puerta de enlace de aplicación de Azure se puede realizar en unos pocos pasos. En primer lugar, se debe crear una instancia de puerta de enlace de aplicación en Azure Portal y configurar su SKU, como Standard_v2. A continuación, se deben crear grupos de back-end para las instancias de servidor y configurarlos para su uso en la puerta de enlace de aplicación.

Después, se pueden configurar las reglas de enrutamiento para enrutar el tráfico en función de los encabezados de solicitud, la ruta de acceso o cualquier otro atributo relevante. También se pueden agregar reglas de reescritura de URL y encabezados HTTP para personalizar aún más el enrutamiento del tráfico.

Finalmente, se debe establecer la terminación SSL/TLS en la puerta de enlace de aplicación y se pueden agregar funciones adicionales, como la protección contra ataques y el escalado automático.

Una vez completada la configuración, la puerta de enlace de aplicación de Azure estará lista para enrutar el tráfico a los grupos de back-end configurados y brindar una experiencia de usuario óptima para las aplicaciones web.


Característica | Descripción
-- | --
Terminación de Capa de sockets seguros (SSL/TLS) | Admite la terminación SSL/TLS en la puerta de enlace, lo que reduce la sobrecarga de cifrado y descifrado en los servidores de back-end.
Escalado automático | Application Gateway Standard_v2 admite el escalado automático basado en cambios en los modelos de carga del tráfico, lo que elimina la necesidad de elegir un tamaño de implementación o un número de instancias.
Redundancia de zonas | Puede abarcar varias Availability Zones, lo que aumenta la resistencia a fallos y elimina la necesidad de aprovisionar distintas instancias de Application Gateway en cada zona.
VIP estática | La SKU de la puerta de enlace de aplicación Standard_v2 admite exclusivamente el tipo VIP estático, lo que garantiza que la IP virtual asociada no cambia durante la vigencia de Application Gateway.
Web Application Firewall | Proporciona protección centralizada contra vulnerabilidades de seguridad comunes mediante reglas contenidas en los conjuntos de reglas básicas de OWASP.
Controlador de entrada para AKS | Permite usar Application Gateway como entrada para un clúster de Azure Kubernetes Service (AKS).
Enrutamiento basado en URL | Permite enrutar el tráfico a los grupos de servidor de back-end en función de las rutas de la URL de la solicitud.
Hospedaje de varios sitios | Permite configurar más de un sitio web en la misma instancia de Application Gateway.
Redireccionamiento | Admite el redireccionamiento automático de HTTP a HTTPS para garantizar la comunicación cifrada entre la aplicación y sus usuarios.
Afinidad de sesión | Mantiene una sesión de usuario en el mismo servidor mediante la característica de afinidad de sesión basada en cookies.
Tráfico de WebSocket y HTTP/2 | Ofrece compatibilidad nativa con los protocolos WebSocket y HTTP/2.
Drenaje de conexiones | Permite una eliminación fluida de los miembros del grupo de back-end durante las actualizaciones planificadas del servicio.
Páginas de error personalizadas | Permite crear páginas de error personalizadas en lugar de mostrar las páginas de error predeterminadas.
Reescritura de encabezados HTTP | Permite pasar información adicional con la solicitud o la respuesta mediante los encabezados HTTP.
Tamaño | Puede ser configurado para implementaciones de escalado automático o de tamaño fijo, y no ofrece diferentes tamaños de instancia.
***

## Unidad 9 
### Implementación de un firewall de aplicaciones web
En resumen, un firewall de aplicaciones web (WAF) ofrece una protección centralizada contra las vulnerabilidades más habituales en las aplicaciones web, como los scripts entre sitios y las inyecciones de código SQL. 

Un WAF simplifica la administración de la seguridad y proporciona un mejor control de la protección contra amenazas e intrusiones. Se puede implementar con servicios de Azure como Azure Application Gateway, Azure Front Door y Azure Content Delivery Network, con características personalizadas para cada servicio.

## Unidad 10
### Configuración y administración de Azure Front Door


## Unidad 11
### Revisión de ExpressRoute
ExpressRoute es una conexión directa y privada desde su WAN a los servicios Microsoft, incluido Azure. A diferencia del tráfico VPN de sitio a sitio, que viaja cifrado a través de la red pública de Internet, ExpressRoute ofrece un tránsito cifrado entre las redes locales y las redes virtuales de Azure a través de ExpressRoute sin necesidad de pasar por la red pública de Internet ni utilizar direcciones IP públicas. Además, se puede configurar una VPN de sitio a sitio como una ruta de acceso seguro de conmutación por error para ExpressRoute o utilizar la VPN de sitio a sitio para conectarse a sitios que no forman parte de su red, pero que están conectados a través de ExpressRoute.

ExpressRoute admite un par de tecnologías de cifrado para garantizar la confidencialidad y la integridad de los datos que atraviesan su red y la red de Microsoft. El cifrado de punto a punto mediante MACsec es un estándar IEEE que cifra los datos en el nivel de Media Access Control (MAC) o Network Layer 2, mientras que el cifrado de un extremo a otro mediante IPsec y MACsec es un estándar de IETF que cifra los datos en el nivel Protocolo de Internet (IP) o Capa 3 de red.

ExpressRoute Direct es una versión avanzada de ExpressRoute que ofrece la capacidad para conectarse directamente a la red global de Microsoft en ubicaciones de emparejamiento distribuidas estratégicamente por todo el mundo. Además, proporciona conectividad dual de 100 Gbps o 10 Gbps, que admite la conectividad activa/activa a escala. ExpressRoute Direct admite escenarios de ingesta de datos masivos en Azure Storage y otros servicios de macrodatos y ofrece aislamiento físico para sectores regulados y que necesitan una conectividad dedicada y aislada, como: banca, gubernamentales y venta al por menor.
***