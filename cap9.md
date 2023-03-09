# Capítulo 9. Resolución de dirección.

## 9.1 MAC e IP}
MAC e IP son dos protocolos fundamentales utilizados en las redes de computadoras. La dirección física de un dispositivo en una red Ethernet se conoce como la dirección MAC y se utiliza para comunicaciones NIC a NIC en la misma red. Por otro lado, la dirección lógica, conocida como la dirección IP, se utiliza para enviar paquetes desde el dispositivo de origen al dispositivo de destino, ya sea en la misma red o en una red remota.

Cuando un host necesita enviar un mensaje a otro dispositivo en la misma red y solo conoce la dirección IP de destino, necesita conocer la dirección MAC de ese dispositivo. La resolución de direcciones es crítica en estos casos, y las direcciones físicas de capa 2 se utilizan para entregar la trama de enlace de datos con el paquete IP encapsulado de una NIC a otra NIC que está en la misma red.

Por otro lado, cuando la dirección IP de destino está en una red remota, la dirección MAC de destino será la dirección de gateway predeterminada del host, es decir, la interfaz del router. En estos casos, el paquete se envía al router, y este se encarga de enrutar el paquete al dispositivo de destino.
***

## 9.2 ARP
El Protocolo de Resolución de Direcciones (ARP) es un protocolo utilizado en redes Ethernet que permite la asignación de direcciones IPv4 a direcciones MAC. Cada dispositivo en una red tiene una dirección MAC única que se utiliza para enviar y recibir paquetes de datos. Cuando un dispositivo envía un paquete de datos, necesita conocer la dirección MAC del destinatario, lo que se logra mediante el ARP.

El ARP proporciona dos funciones principales: la resolución de direcciones IPv4 a direcciones MAC y el mantenimiento de una tabla de asignaciones de direcciones IPv4 a MAC. Cada dispositivo almacena temporalmente en su memoria una tabla ARP o caché ARP que le permite buscar la dirección MAC correspondiente a una dirección IPv4.

Cuando un dispositivo envía un paquete de datos, busca en su tabla ARP la dirección MAC del destinatario. Si la dirección IPv4 de destino está en la misma red que la dirección IPv4 de origen, el dispositivo busca la dirección IPv4 de destino en la tabla ARP. Si la dirección IPv4 de destino está en una red diferente, el dispositivo busca la dirección IPv4 del gateway predeterminado.

Si el dispositivo encuentra la dirección IPv4 en su tabla ARP, utiliza la dirección MAC correspondiente como la dirección MAC de destino del paquete de datos. Si no se encuentra ninguna entrada, el dispositivo envía una solicitud de ARP a la dirección IPv4 de destino. Todos los dispositivos en la red reciben la solicitud ARP, pero solo el destinatario envía una respuesta ARP que contiene su dirección MAC.

En resumen, ARP es esencial para el funcionamiento de redes Ethernet, ya que permite a los dispositivos determinar la dirección MAC correspondiente a una dirección IPv4 y, por lo tanto, enviar y recibir paquetes de datos correctamente.
***

## 9.3 Detección de vecinos IPv6
La detección de vecinos IPv6 es un protocolo utilizado para hacer coincidir las direcciones IPv6 con las direcciones MAC en una red. Este protocolo también se conoce como ND o NDP. Se utiliza para proporcionar servicios de resolución de direcciones, detección de routers y redirección para IPv6 mediante ICMPv6. El ND utiliza cinco mensajes ICMPv6 para realizar estos servicios: mensajes de solicitud de vecinos, mensajes de anuncio de vecinos, mensajes de solicitud del router, mensajes de anuncio del router y mensajes de redirección.

El proceso de resolución de direcciones en IPv6 ND es similar a ARP en IPv4. Los dispositivos IPv6 utilizan los mensajes de solicitud de vecino y de anuncio de vecino para determinar la dirección MAC de un dispositivo que tiene una dirección IPv6 conocida. Por ejemplo, si un dispositivo en una red IPv6 desea comunicarse con otro dispositivo que tiene una dirección IPv6 conocida, envía un mensaje de solicitud de vecino ICMPv6 para obtener la dirección MAC del dispositivo de destino. El dispositivo de destino responde con un mensaje de anuncio de vecino ICMPv6 que incluye su dirección MAC.

Para comprender mejor el proceso de detección de vecinos IPv6, se puede utilizar Packet Tracer, un simulador de red. En esta actividad, se recopila información de PDU para comprender cómo funciona el proceso de descubrimiento de vecinos IPv6 en una red simulada. No hay puntuación para esta actividad.
***

# - [ ] Packet Tracer 9.2.9 Examinar la tabla ARP

***

# - [ ] Packet Tracer 9.3.4 Detección de vecinos IPv6
***
