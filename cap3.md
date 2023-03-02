# Capítulo 3 Protocolos y modelos

## 3.1 El Reglamento

En resumen, la comunicación en redes de computadoras está gobernada por reglas y protocolos que definen cómo se transmiten los mensajes entre dispositivos. Estos protocolos deben incluir elementos como la identificación de remitente y receptor, idioma y gramática común, velocidad y momento de entrega, y requisitos de confirmación o acuse de recibo.

Además, los protocolos también deben tener en cuenta la codificación del mensaje, el formato y encapsulamiento del mensaje, el tamaño del mensaje, la sincronización del mensaje, y las opciones de entrega del mensaje. La entrega de mensajes puede ser unidireccional, multidireccional o de difusión.

En general, la comunicación exitosa en las redes de computadoras depende de que los dispositivos sigan estas reglas y protocolos para garantizar que los mensajes se transmitan correctamente y se reciban en el destino deseado.
***

## 3.2 Protocolos

En resumen, los protocolos de red son reglas comunes que permiten que los dispositivos finales se comuniquen a través de una red. Hay varios tipos de protocolos, como los de comunicaciones de red, seguridad de red, enrutamiento y detección de servicios, cada uno con su función, formato y reglas específicas. Los protocolos de comunicación de red son responsables de varias funciones, como direccionamiento, confiabilidad, control de flujo, secuenciación y detección de errores. La interacción de protocolos es común en las redes informáticas, y varios protocolos se utilizan en conjunto para enviar un mensaje de un dispositivo a otro, como en el caso de una solicitud de página web a un servidor web.
***

## 3.3 Suites de protocolos

Las suites de protocolos son conjuntos de protocolos interrelacionados que trabajan juntos para permitir la comunicación entre dispositivos de red. Cada protocolo en una suite de protocolos tiene una función específica y está diseñado para trabajar con otros protocolos en la suite. Los protocolos se ven en términos de capas, con capas superiores que se preocupan por las funciones de la aplicación y capas inferiores que se preocupan por mover datos y proporcionar servicios a las capas superiores.

Hay varios conjuntos de protocolos utilizados en la comunicación de red, incluyendo el conjunto de protocolos de Internet (TCP / IP), los protocolos de interconexión de sistemas abiertos (OSI), AppleTalk y Novell NetWare. TCP / IP es el conjunto de protocolos más comúnmente utilizado y está respaldado por el Internet Engineering Task Force (IETF). TCP / IP opera en las capas de aplicación, transporte e Internet.

TCP / IP es un conjunto de protocolos estándar abierto que está disponible gratuitamente para el público y puede ser utilizado por cualquier proveedor. Es un protocolo basado en estándares, lo que significa que ha sido avalado por el sector de redes y aprobado por una organización de estandarización.

El proceso de comunicación en TCP / IP implica un servidor web encapsulando y enviando una página web a un cliente, que desencapsula la página web para el navegador web. Ethernet y WLAN son algunos de los protocolos LAN de capa de acceso a la red más comunes utilizados en conjunto con TCP / IP.
***

## 3.4 Organizaciones estándares

Los estándares abiertos fomentan la interoperabilidad y la competencia empresarial. Estos estándares son establecidos por organizaciones vendedor-neutral y sin fines de lucro para desarrollar y promover el concepto de normas abiertas.

Entre las organizaciones de estándares se encuentra la Sociedad de Internet (ISOC), responsable de promover el desarrollo y la evolución abiertos del uso de Internet en todo el mundo. El Consejo de Arquitectura de Internet (IAB) es responsable de la administración y el desarrollo general de los estándares de Internet. El Grupo de trabajo de ingeniería de Internet (IETF) desarrolla, actualiza y mantiene las tecnologías de Internet y de TCP/IP. Mientras que el Grupo de trabajo de investigación de Internet (IRTF) está enfocado en la investigación a largo plazo en relación con los protocolos de Internet y TCP/IP.

Además, existen organizaciones de estándares involucradas en el desarrollo y soporte de TCP/IP, como la Corporación de Internet para la Asignación de Nombres y Números (ICANN) y la Autoridad de Números Asignados de Internet (IANA).

Otras organizaciones de estándares incluyen el Instituto de Ingenieros en Electricidad y Electrónica (IEEE), la Asociación de Industrias Electrónicas (EIA), la Asociación de las Industrias de las Telecomunicaciones (TIA) y el Sector de Normalización de las Telecomunicaciones de la Unión Internacional de Telecomunicaciones (ITU-T). Cada una de estas organizaciones se enfoca en desarrollar estándares para una amplia gama de sectores, que incluyen energía, servicios de salud, telecomunicaciones y redes.
***

## 3.5 Modelos de referencia

En el ámbito de las redes de comunicación, los modelos de referencia son utilizados para describir las distintas capas que componen una red y sus respectivas funciones. Dos de los modelos de referencia más utilizados son el Modelo de Referencia OSI y el Modelo de Referencia TCP/IP.

El uso de un modelo en capas proporciona varios beneficios, entre ellos, ayuda en el diseño de protocolos, fomenta la competencia, evita que los cambios en la tecnología afecten otras capas y proporciona un lenguaje común para describir las funciones y capacidades de red.

El Modelo de Referencia OSI consta de siete capas, cada una con una función específica, que van desde la capa de aplicación hasta la capa física. Por otro lado, el Modelo de Referencia TCP/IP consta de cuatro capas, que son la capa de aplicación, la capa de transporte, la capa de internet y la capa de acceso a la red.

En resumen, los modelos de referencia en capas son esenciales en el diseño, implementación y mantenimiento de redes de comunicación, ya que proporcionan un marco común para la comprensión y descripción de las funciones y capacidades de la red.
***

## 3.6 Encapsulamiento de datos

El texto habla sobre la segmentación de datos en una red y su importancia para aumentar la velocidad y la eficiencia de la transmisión de datos. Explica que los datos se dividen en segmentos más pequeños para que puedan ser enviados a través de la red utilizando el conjunto de protocolos TCP/IP y cómo cada segmento es secuenciado para asegurar que llegue al destino correcto. Además, se discute el proceso de encapsulamiento y se muestra un ejemplo de las unidades de datos de protocolo (PDU) en varias capas del modelo OSI.

***

## 3.7 Acceso a datos

El acceso a los datos es un proceso que permite a los dispositivos comunicarse y transferir información entre sí. Tanto la capa de enlace de datos como la capa de red utilizan direccionamiento para enviar los datos desde el origen hasta el destino. Las direcciones de origen y destino de la capa de red son responsables de enviar el paquete IP desde el dispositivo de origen hasta el dispositivo final, ya sea en la misma red o en una red remota. Por otro lado, las direcciones de origen y destino de la capa de enlace de datos son responsables de enviar la trama de enlace de datos desde una NIC a otra en la misma red.

Los paquetes IP contienen dos direcciones IP: la dirección IP de origen y la dirección IP de destino. La dirección IP de origen se refiere a la dirección IP del dispositivo emisor, la fuente de origen del paquete, mientras que la dirección IP de destino es la dirección IP del dispositivo receptor, es decir, el destino final del paquete. Estas direcciones pueden estar en el mismo enlace o en una red remota.

Cuando los dispositivos están en la misma red, el origen y el destino tendrán el mismo número en la porción de red de la dirección. Por ejemplo, si un PC tiene la dirección IP 192.168.1.110 y un servidor FTP tiene la dirección IP 192.168.1.9, esto significa que ambos dispositivos están en la misma red.

Cuando los dispositivos están en diferentes redes, la Capa 3 proporcionará a la Capa 2 la dirección IP predeterminada local de la puerta de enlace, también conocida como dirección del router. La puerta de enlace predeterminada es la dirección IP de la interfaz del router que forma parte de esta LAN y será la "puerta" o "puerta de enlace" a todas las demás ubicaciones remotas. Todos los dispositivos de la LAN deben recibir información sobre esta dirección, o su tráfico se limitará únicamente a la LAN. Una vez que la Capa 2 en un dispositivo se reenvía a la puerta de enlace predeterminada (router), el router puede iniciar el proceso de enrutamiento para obtener la información al destino real.
***

## Packet Tracer 3.5.5 

***

## Laboratorio 3.7.10


***