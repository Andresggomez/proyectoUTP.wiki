# Capítulo 14. Capa de transporte.

## Introducción

La capa de transporte es responsable de transportar datos de un host a otro. Utiliza dos protocolos: TCP y UDP. TCP se asemeja a una carta registrada que requiere una firma antes de la entrega, lo que ralentiza el proceso pero garantiza la entrega. UDP es como una carta sellada que puede llegar a su destino, pero no se garantiza su entrega y puede ser para otra persona. A veces, UDP es necesario. Este tema explora cómo funcionan TCP y UDP en la capa de transporte y hay videos para ayudar a entender estos procesos.

## Transporte de datos
La capa de transporte en el modelo TCP/IP es responsable de las comunicaciones lógicas entre aplicaciones que se ejecutan en diferentes hosts y se encarga de trasladar los datos entre las aplicaciones en dispositivos de la red. La capa de transporte incluye dos protocolos: el Protocolo de Control de Transmisión (TCP) y el Protocolo de Datagramas de Usuario (UDP). 

TCP es un protocolo de transporte confiable y completo que garantiza que todos los datos lleguen al destino, y UDP es un protocolo de transporte no confiable que no garantiza la entrega de datos. La capa de transporte tiene muchas responsabilidades, incluyendo el seguimiento de conversaciones individuales, la segmentación de datos y el rearmado de segmentos, la agregación de información de encabezado, la identificación de aplicaciones y la multiplexión de conversaciones. 

TCP proporciona confiabilidad y control de flujo mediante la enumeración y el rastreo de segmentos de datos transmitidos a un host específico desde una aplicación específica, la confirmación de datos recibidos, la retransmisión de cualquier información no reconocida después de un cierto período de tiempo y la secuenciación de datos que pueden llegar en un orden diferente al que se enviaron.

**TCP** : El Protocolo de Control de Transmisión (TCP) es un protocolo confiable y completo de la capa de transporte que garantiza la entrega de los datos de la aplicación. TCP divide los datos en segmentos y proporciona confiabilidad y control de flujo mediante la enumeración y el seguimiento de segmentos de datos, la confirmación de datos recibidos, la retransmisión de información no reconocida y la secuenciación de datos que pueden llegar en un orden incorrecto. Para mantener el estado de una conversación y realizar un seguimiento de la información, TCP debe establecer primero una conexión entre el remitente y el receptor. TCP se considera un protocolo orientado a la conexión. La animación muestra una conexión a un servidor FTP iniciada con un protocolo de enlace TCP de 3 vías y los segmentos de datos contabilizados mediante números de secuencia y confirmaciones.

**UDP** : En resumen, el Protocolo de Datagramas de Usuario (UDP) es un protocolo de capa de transporte más simple que TCP, que no proporciona confiabilidad ni control de flujo, lo que significa que es más rápido, pero menos confiable que TCP. UDP divide los datos en datagramas y es un protocolo sin conexión y sin estado, lo que significa que no se realiza un seguimiento de la información enviada o recibida entre el cliente y el servidor. UDP se utiliza para aplicaciones en las que la velocidad y la eficiencia son más importantes que la confiabilidad y el control de flujo, como las transmisiones de audio y video en tiempo real.

## Descripción general de TCP

TCP es un protocolo de capa de transporte que proporciona una conexión confiable y estable entre dispositivos. A diferencia de UDP, TCP establece una sesión o conexión permanente antes de reenviar cualquier tráfico, lo que significa que los dispositivos negocian la cantidad de tráfico que se puede reenviar en un momento determinado. Además, TCP garantiza la entrega confiable de cada segmento y proporciona entrega en el mismo orden en que se enviaron los segmentos. También admite el control de flujo, lo que significa que puede solicitar que la aplicación emisora reduzca la velocidad del flujo de datos cuando los recursos del host receptor estén sobrecargados.

TCP es un protocolo con estado, lo que significa que realiza un seguimiento del estado de la sesión de comunicación. Un segmento TCP agrega 20 bytes de sobrecarga al encapsular los datos de la capa de aplicación. Los campos en un encabezado TCP incluyen el puerto de origen y el puerto de destino, el número de secuencia, el número de reconocimiento, la longitud del encabezado, la ventana, la suma de comprobación, la urgencia y las opciones. Estos campos se utilizan para identificar la aplicación de origen y destino, reensamblar los datos y verificar errores en la encabezado del segmento y los datos.

## Visión general de UDP
UDP (User Datagram Protocol) es un protocolo de transporte sin conexión que se utiliza para enviar datagramas a través de una red de manera eficiente y rápida. A diferencia de TCP, UDP no proporciona confiabilidad y control de flujo en la transferencia de datos. Algunas de las características de UDP incluyen la falta de establecimiento de sesión, la falta de reenvío de segmentos perdidos, y la reconstrucción de datos en el orden en que se recibieron.

El encabezado de UDP consta de cuatro campos, que incluyen el puerto de origen y el puerto de destino, la longitud del encabezado del datagrama y la suma de comprobación utilizada para verificar la integridad del encabezado y los datos del datagrama.

Las aplicaciones que se benefician más del uso de UDP incluyen aplicaciones de video y multimedia en vivo que toleran cierta pérdida de datos y requieren poco o ningún retraso, solicitudes simples de solicitud y respuesta y aplicaciones que manejan la confiabilidad por sí mismas. Sin embargo, algunas aplicaciones como DNS y SNMP también pueden utilizar TCP si la solicitud o la respuesta excede los 512 bytes.

En resumen, UDP es un protocolo de transporte sin conexión que es rápido y eficiente, pero no ofrece confiabilidad y control de flujo. Es adecuado para aplicaciones que toleran cierta pérdida de datos y requieren poco o ningún retraso en la transmisión de datos.

## Números de puerto
Los puertos son números utilizados por los protocolos de capa de transporte, TCP y UDP, para gestionar múltiples conversaciones simultáneas. Tanto TCP como UDP utilizan un campo de encabezado para identificar un número de puerto de origen y de destino. El número de puerto de origen está asociado con la aplicación de origen en el host local, mientras que el número de puerto de destino está asociado con la aplicación de destino en el host remoto.

Los pares de sockets se utilizan para identificar el servidor y el servicio que solicita el cliente. El socket en un cliente puede ser parecido a esto: 192.168.1.5:1099, mientras que el socket en un servidor web puede ser 192.168.1.7:80. Estos dos sockets se combinan para formar un par de sockets: 192.168.1.5:1099, 192.168.1.7:80.

Los puertos permiten que diferentes procesos que se ejecutan en un cliente se distingan entre sí. También permiten la diferenciación de diferentes conexiones a un proceso de servidor. Cada solicitud generada por un host utiliza un número de puerto de origen creado dinámicamente diferente, lo que permite establecer varias conversaciones simultáneamente. El número de puerto de destino identifica el tipo de servicio que se solicita del servidor de destino.

Un servidor puede ofrecer más de un servicio simultáneamente, como servicios web en el puerto 80, mientras que ofrece el establecimiento de conexión de Protocolo de transferencia de archivos (FTP) en el puerto 21. En resumen, los puertos son esenciales para permitir la comunicación simultánea entre múltiples aplicaciones en un host.

## Proceso de comunicación TCP
TCP (Transmission Control Protocol) es un protocolo de comunicación de capa de transporte que se utiliza para transmitir datos de manera confiable a través de una red. TCP divide los datos en segmentos y proporciona la entrega de los mismos a través de una conexión confiable, lo que significa que si un segmento se pierde en el camino, se solicitará nuevamente hasta que se reciba correctamente.

El proceso de comunicación TCP implica tres pasos principales: establecimiento de la conexión, transmisión de datos y finalización de la conexión. Cada proceso de aplicación que se ejecuta en el servidor utiliza un número de puerto que se asigna automáticamente o se configura manualmente. Un servidor no puede tener dos servicios asignados al mismo número de puerto.

Para establecer una conexión TCP, se realiza un enlace de tres vías. El cliente envía un segmento SYN al servidor, el servidor responde con un segmento SYN-ACK y el cliente envía un segmento ACK para establecer la conexión. Para finalizar una conexión, se establece el marcador de control de finalización (FIN) en el encabezado del segmento y se utiliza un enlace de dos vías que consta de un segmento FIN y un segmento de reconocimiento (ACK).

TCP es un protocolo full-duplex, lo que significa que cada conexión representa dos sesiones de comunicación unidireccionales. Los hosts mantienen el estado de la conexión y rastrean cada segmento de datos dentro de una sesión mediante el uso de información en el encabezado TCP.

## Confiabilidad y control de flujo
TCP es un protocolo que garantiza la entrega de paquetes en orden correcto y reenvía paquetes descartados. Para asegurar que el receptor comprenda el mensaje original, TCP asigna números de secuencia en el encabezado de cada paquete. Durante la configuración de la sesión, se establece un número de secuencia inicial (ISN), que representa el valor inicial de los bytes que se transmiten a la aplicación receptora. A medida que se transmiten los datos durante la sesión, el número de secuencia se incrementa según el número de bytes que se han transmitido, lo que permite identificar y reconocer cada segmento de manera exclusiva. 

TCP tiene la capacidad de reordenar los segmentos en el destino para que se ensamblen en el orden original. TCP también proporciona métodos para administrar la pérdida de segmentos, como la retransmisión de segmentos para los datos sin reconocimiento. El número de secuencia y el número de acuse de recibo se utilizan juntos para confirmar la recepción de los bytes de datos contenidos en los segmentos transmitidos. Antes de mejoras posteriores, TCP solo podía reconocer el siguiente byte esperado, lo que podría provocar retrasos, congestión e ineficiencias.

## Comunicación UDP
