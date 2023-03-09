# Capítulo 8. Capa de red.

## 8.1 Características de la capa de red
Este módulo de estudio se enfoca en las características de la Capa de Red, que es la Capa OSI 3, que proporciona servicios para permitir que los dispositivos finales intercambien datos a través de redes. Los principales protocolos de comunicación de la Capa de Red son IPv4 e IPv6, aunque también hay otros protocolos de Capa de Red como OSPF e ICMP.

Para lograr comunicaciones end-to-end a través de los límites de la red, los protocolos de Capa de Red realizan cuatro operaciones básicas:

Direccionamiento de dispositivos finales: Los dispositivos finales deben configurarse con una dirección IP única para la identificación en la red.

1. Encapsulación: La Capa de Red encapsula la unidad de datos de protocolo (PDU) de la Capa de Transporte en un paquete. El proceso de encapsulamiento agrega información de encabezado IP, como la dirección IP de los hosts de origen y de destino.

2. Enrutamiento: La Capa de Red proporciona servicios para dirigir los paquetes a un host de destino en otra red. Para transferir un paquete a otras redes, debe procesarlo un router. La función del router es seleccionar la mejor ruta y dirigir los paquetes al host de destino en un proceso que se denomina "enrutamiento".

3. Desencapsulación: Cuando el paquete llega a la Capa de Red del host de destino, el host verifica el encabezado IP del paquete. Si la dirección IP de destino dentro del encabezado coincide con su propia dirección IP, se elimina el encabezado IP del paquete.

La Capa de Red también puede transportar paquetes de varios tipos de comunicación entre varios hosts porque funciona sin tener en cuenta los datos que contiene cada paquete. El proceso de encapsulamiento de datos capa por capa permite que se desarrollen y se escalen los servicios en las diferentes capas sin afectar a las otras capas.

El encabezado IP es examinado por dispositivos de Capa 3 (es decir, routers y switches de Capa 3) a medida que viaja a través de una red. Además, la Capa de Red también se encarga de la fragmentación y reensamblaje de paquetes, lo que permite que los paquetes se envíen a través de redes con diferentes tamaños de MTU (Unidad Máxima de Transferencia) sin problemas.

En resumen, la Capa de Red es esencial para la comunicación de dispositivos en una red y proporciona servicios como direccionamiento, encapsulación, enrutamiento y desencapsulación para permitir que los datos se envíen de manera efectiva a través de una red.
***

## 8.2 Paquete IPv4
IPv4 es el protocolo de comunicación principal para la capa de red. El encabezado del paquete IPv4 tiene varios propósitos, incluyendo garantizar que el paquete se envíe en la dirección correcta y proporcionar información para el procesamiento de capas de red en varios campos. El encabezado IPv4 contiene varios campos de información, incluyendo el direccionamiento origen y el destino, que son los dos campos más importantes. Los protocolos pueden tener una o más funciones y los campos significativos en el encabezado IPv4 incluyen la versión, los servicios diferenciados, la suma de comprobación del encabezado, el tiempo de vida (TTL), el protocolo de siguiente nivel de ID y las direcciones IPv4 de origen y destino. 

El TTL es importante porque cuenta los saltos de capa 3 y cuando se convierte en cero, el router descartará el paquete. La dirección de destino es utilizada por los dispositivos de capa 3 para enrutar el paquete hacia el destino adecuado.
***

## 8.3 Paquetes IPv6
Las limitaciones de IPv4 que aún se utilizan en la actualidad, como el agotamiento de las direcciones IPv4, la falta de conectividad de extremo a extremo y la mayor complejidad de la red debido a la implementación de la traducción de direcciones de red (NAT). 

El módulo 8.3.2 proporciona información general sobre IPv6, que fue desarrollado como una solución a las limitaciones de IPv4. IPv6 ofrece mejoras como el direccionamiento jerárquico de 128 bits, el encabezado simplificado y una cantidad masiva de direcciones únicas, lo que elimina la necesidad de NAT. El módulo 8.3.3 se centra en el encabezado de paquete IPv6, que tiene campos simplificados en comparación con el encabezado de paquete IPv4. Además, se describen los campos comunes entre los encabezados de paquete IPv4 e IPv6.
***

## 8.4 Cómo enruta un host?
El proceso de enrutamiento de un host implica la toma de decisiones para determinar si un paquete debe ser entregado a un host local o a un host remoto. Los dispositivos finales crean su propia tabla de enrutamiento que se utiliza para tomar estas decisiones.

Cuando un host envía un paquete, determina si el destino está en la misma red que él, utilizando la máscara de subred para IPv4 o la dirección de red local anunciada por el router para IPv6. Si el destino está en la misma red, el paquete se envía directamente a la dirección del destino. Si el destino está en una red remota, se necesita la ayuda de un router.

El router conectado a la red local se conoce como puerta de enlace predeterminada. El gateway predeterminado es el dispositivo que enruta el tráfico a otras redes. Un router es la opción más común como gateway predeterminado, y se caracteriza por tener una dirección IP local en el mismo rango que otros hosts en la red local, aceptar datos en la red local y reenviar datos fuera de ella, y enrutar el tráfico a otras redes.

Si un paquete se dirige a una dirección remota, se envía al gateway predeterminado, y este se encarga de enrutar el paquete hacia el destino utilizando la mejor ruta posible. Para lograr esto, el router consulta su propia tabla de enrutamiento, que contiene información sobre las redes a las que se puede acceder directamente y las redes a las que se puede acceder mediante otros routers.

En resumen, el proceso de enrutamiento de un host implica la determinación de si el destino está en la misma red o en una red remota, el uso de un router como puerta de enlace predeterminada para alcanzar redes remotas y el uso de tablas de enrutamiento para determinar la mejor ruta para llegar al destino.
***

## 8.5 Introducción al enrutamiento
El enrutamiento es el proceso mediante el cual se determina cómo se reenvían los paquetes a través de una red. Los routers son dispositivos que se encargan de esta tarea y utilizan tablas de enrutamiento para decidir a qué interfaz deben reenviar los paquetes. La tabla de enrutamiento del router contiene entradas de ruta que enumeran todos los posibles destinos de red conocidos. Hay tres tipos de entradas de ruta: redes conectadas directamente, redes remotas y rutas predeterminadas.

Las redes conectadas directamente son interfaces de router activas que se agregan automáticamente cuando se configura una dirección IP en una interfaz y se activa. Las redes remotas están conectadas a otros routers y se aprenden mediante la configuración explícita de un administrador o mediante el intercambio de información de ruta mediante un protocolo de enrutamiento dinámico. La ruta predeterminada es una entrada de ruta que se utiliza cuando no hay una mejor coincidencia (más larga) en la tabla de enrutamiento IP.

Existen dos tipos de enrutamiento: estático y dinámico. El enrutamiento estático implica la configuración manual de las rutas, lo que puede ser adecuado para una red pequeña con pocos o ningún enlace redundante. Sin embargo, si hay cambios en la topología de la red, el administrador debe volver a configurar manualmente las rutas estáticas. El enrutamiento dinámico, por otro lado, permite a los routers aprender automáticamente sobre redes remotas y compensar cualquier cambio en la topología sin la necesidad de intervención del administrador de la red. Los protocolos de enrutamiento dinámico incluyen OSPF y EIGRP.
***

