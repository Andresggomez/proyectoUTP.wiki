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
UDP (User Datagram Protocol) es un protocolo de comunicación de red sin conexión, lo que significa que no se establece una conexión previa entre el emisor y el receptor antes de enviar los datos.

UDP es perfecto para comunicaciones que necesitan ser rápidas y no requieren una conexión previa negociada. A diferencia de TCP, UDP no realiza un seguimiento de los números de secuencia y no tiene forma de reordenar datagramas en el orden en que se transmiten. 

UDP simplemente reensambla los datos en el orden en que se recibieron y los envía a la aplicación. A las aplicaciones de servidor basadas en UDP se les asignan números de puerto conocidos o registrados y cuando UDP recibe un datagrama destinado a uno de esos puertos, envía los datos de aplicación a la aplicación adecuada en base a su número de puerto. 

Los procesos de cliente UDP seleccionan dinámicamente un número de puerto del intervalo de números de puerto y lo utilizan como puerto de origen para la conversación. Para la devolución de datos del servidor al cliente, se invierten los números de puerto de origen y destino en el encabezado del datagrama.


***

# 14.8.1 Packet Tracer: Comunicaciones de TCP y UDP Respuestas

### Objetivos

Parte 1: Generar tráfico de red en el modo de simulación
Parte 2: Examinar la funcionalidad de los protocolos TCP y UDP

### Aspectos básicos
Esta actividad de simulación está destinada a proporcionar una base para comprender TCP y UDP en detalle. El modo de simulación Packet Tracer le proporciona la capacidad de ver el estado de diferentes PDU a medida que viajan a través de la red.

El modo de simulación de Packet Tracer le permite ver cada uno de los protocolos y las PDU asociadas. Los pasos descritos a continuación lo guían a través del proceso de solicitud de servicios de red utilizando diversas aplicaciones que están disponibles en una PC cliente. Explorará la funcionalidad de los protocolos TCP y UDP, la multiplexación y la función de los números de puerto para determinar qué aplicación local solicitó los datos o los envía. Packet Tracer no marcará esta actividad.

Instrucciones
## Parte 1: Genere tráfico de red en modo de simulación y vea multiplexación
### Paso 1: Generar tráfico para completar las tablas del protocolo de resolución de direcciones (ARP)
Realice la siguiente tarea para reducir la cantidad de tráfico de red que se ve en la simulación.

a. Haga clic en MultiServer y luego haga click en Desktop tab > Command Prompt.
b. Ingrese el comando ping -n 1 192.168.1.255 . Está haciendo ping a la dirección de difusión de la LAN del cliente. La opción de comando enviará sólo una solicitud de ping en lugar de las cuatro habituales. Esto tomará unos segundos ya que cada dispositivo en la red responde a la solicitud de ping de MultiServer.
c. Cierre la ventana MultiServer.

### Paso 2: Generar tráfico web (HTTP).
a. Cambie a modo de simulación.
b. Haga clic en Cliente HTTP y abra el Explorador Web desde el escritorio.
c. En el campo URL, introduzca 168.1.254 y haga clic en Go (Ir). Los sobres (PDU) aparecerán en la ventana de topología.
d. Minimice, pero no cierre, la ventana de configuración de HTTP Client.

### Paso 3: Generar tráfico FTP.
a. Haga clic en FTP Client y abra el Command Prompt desde el escritorio
b. Introduzca el comando ftp 192.168.1.254. Las PDU aparecerán en la ventana de simulación.
c. Minimice, pero no cierre, la ventana de configuración de FTP Client.

### Paso 4: Generar tráfico DNS.
a. Haga clic en DNS Client y abra el Command Prompt.
b. Introduzca el comando nslookup multiserver.pt.ptu. Aparecerá una PDU en la ventana de simulación.
c. Minimice, pero no cierre, la ventana de configuración de DNS Client.

## Paso 5: Generar tráfico de correo electrónico.
a. Haga clic en E-Mail Client y abra la herramienta E Mail desde el escritorio.
b. Haga clic en Compose (Redactar) y escriba la siguiente información:
* To: user@multiserver.pt.ptu
* Subject: Personalizar la línea de asunto
* E-Mail Body: personalizar el correo electrónico
c. Haga clic en Send (Enviar).
d. Minimice, pero no cierre, la ventana de configuración de E-Mail Client.

### Paso 6: Verificar que se haya generado tráfico y que esté preparado para la simulación.
Ahora debería haber entradas de PDU en el panel de simulación para cada uno de los equipos cliente.

### Paso 7: Examine multiplexing as the traffic crosses the network.
Ahora utilizará el botón Capturar/Reenviar del Panel de Simulación para observar los diferentes protocolos que viajan por la red.

Nota: El  botón Capture/Forward ‘ >| ‘ es una flecha pequeña que apunta a la derecha con una barra vertical al lado.  

a. Haga clic una vez en Capture/Forward. Todas las PDU se transfieren al switch.
b. Haga clic en Capturar/Reenviar seis veces y observe las PDU de los diferentes hosts mientras viajan por la red. Observe que solo una PDU puede cruzar un cable en cada dirección en un momento determinado.

**¿Cómo se llama esto?**

Multiplexación, pues se trasmiten varios datos o tramas por un mismo medio uno a la vez

Aparece una variedad de PDU en la lista de eventos en el Panel de simulación. 

**¿Cuál es el significado de los diferentes colores?**

Representan diferentes protocolos y se muestran con colores diferentes.

## Parte 2: Examinar la funcionalidad de los protocolos TCP y UDP

### Paso 1: Examinar el tráfico HTTP cuando los clientes se comunican con el servidor.

a. Haga clic en Reset Simulation (Restablecer simulación).
b. Filtrar el tráfico que se muestra actualmente sólo a las PDU **HTTP y TCP** . Para filtrar el tráfico que se muestra actualmente:

Haga clic en Edit Filters y alternar el botón Show All/None .
Seleccione **HTTP y TCP**. Haga clic en la «x» roja en la esquina superior derecha del cuadro Editar filtros para cerrarla. Los eventos visibles ahora deberían mostrar solo las PDU **HTTP y TCP** .

c. Abra el navegador en HTTP Client e ingrese 168.1.254 en el campo URL. Haga clic en Ir para conectarse al servidor a través de HTTP. Minimize the HTTP Client window.
d. Haga clic en Capturar/Reenviar hasta que aparezca una PDU para HTTP. Tenga en cuenta que el color del envolvente de la ventana de topología coincide con el código de color de la PDU HTTP del Panel de simulación.

**¿Por qué tardó tanto en aparecer la PDU HTTP?**

Porque TCP primero debe establecer la conexión para que el tráfico HTTP pueda comenzar.

e. Haga clic en el sobre de la PDU para mostrar los detalles de la PDU. Haga clic enOutbound PDU Details y desplácese hacia abajo hasta la segunda sección.

**¿Cómo se rotula la sección?**

TCP

**¿Se consideran confiables estas comunicaciones?**

Sí, TCP está en uso.

**Registre los valores de SRC PORT (PUERTO DE ORIGEN), DEST PORT (PUERTO DE DESTINO), SEQUENCE NUM (NÚMERO DE SECUENCIA) y ACK NUM (NÚMERO DE RECONOCIMIENTO).**

* SOURCE PORT:1027 
* DESTINATION PORT:80 
* SEQUENCE NUMBER:1 
* ACKNOWLEDGEMENT NUMBER:1 
* FLAGS:0b00 011000 

f. Mire el valor en el campo Indicadores, que se encuentra junto al campo Ventana. Los valores a la derecha de la «b» representan los indicadores TCP que se establecen para esta etapa de la conversación de datos. Cada uno de los seis lugares corresponde a una bandera. La presencia de un «1» en cualquier lugar indica que el indicador está establecido. 

Se puede configurar más de una bandera a la vez. Los valores de las banderas se muestran a continuación.


Lugar de la bandera | 6 | 5 | 4 | 3 | 2 | 1
-- | -- | -- | -- | -- | -- | --
Valor | URG | ACK | PSH | RST | SYN | FIN
FLAGS: | 0 | 1 | 1 | 0 | 0 | 0

**¿Qué indicadores TCP se establecen en esta PDU?**

**ACK y PSH**

g. Cierre la PDU y haga clic en Capture/Forward hasta que una PDU con una marca de verificación regrese al HTTP Client.

h. Cierre el sobre de PDU y seleccione Inbound PDU Details.

**¿En qué cambiaron los números de puerto y de secuencia?**

* SOURCE PORT:80 
* DESTINATION PORT:1027 
* SEQUENCE NUMBER:1 
* ACKNOWLEDGEMENT NUMBER:103 
Los puertos de origen y destino están invertidos, y el número de reconocimiento es 1. Las banderas han cambiado a **SYN + ACK.**

i. Haga clic en la PDU HTTP que HTTP Client ha preparado para enviar a MultiServer . Este es el comienzo de la comunicación HTTP. Haga clic en este segundo sobre de PDU y seleccione Outbound PDU Details (Detalles de PDU saliente).

¿Qué información aparece ahora en la sección TCP? ¿En qué se diferencian los números de puerto y de secuencia con respecto a las dos PDU anteriores?
* SOURCE PORT:1027 
* DESTINATION PORT:80
* SEQUENCE NUMBER:103
* ACKNOWLEDGEMENT NUMBER:234
* FLAGS:0b00010001
Los puertos de origen y destino se invierten, los indicadores son **ACK+FIN.**

j. Restablecer la simulación.

### Paso 2: Examinar el tráfico FTP cuando los clientes se comunican con el servidor.
a. Abra el símbolo del sistema en el escritorio del cliente FTP. Inicie una conexión FTP ingresando ftp 192.168.1.254

b. En el Panel de simulación, cambie Edit Filters para mostrar solo FTP y TCP.
c. Haga clic en Capture/Forward. Haga clic en el segundo sobre PDU para abrirlo.

Haga clic en la pestaña Outbound PDU Details y desplácese hacia abajo hasta la sección TCP.

**¿Se consideran confiables estas comunicaciones?**

Sí, TCP se caracteriza por ser confiable

d. Registre los valores de SRC PORT (PUERTO DE ORIGEN), DEST PORT (PUERTO DE DESTINO), SEQUENCE NUM (NÚMERO DE SECUENCIA) y ACK NUM (NÚMERO DE RECONOCIMIENTO).

**¿Cuál es el valor en el campo de bandera?**

* SOURCE PORT:1027 
* DESTINATION PORT:21
* SEQUENCE NUMBER:0
* ACKNOWLEDGEMENT NUMBER:0
* FLAGS:0b00 000010 = SYN

e. Cierre la PDU y haga clic en Capture/Forward hasta que una PDU vuelva a FTP Client con una marca de verificación.

f. Cierre el sobre de PDU y seleccione Inbound PDU Details.

**¿En qué cambiaron los números de puerto y de secuencia?**

* SOURCE PORT:21
* DESTINATION PORT: 1027
* SEQUENCE NUMBER:0
* ACKNOWLEDGEMENT NUMBER:1
* FLAGS:0b00100010 = SYN+ACK
Los puertos de origen y destino están invertidos, y el número de reconocimiento es 1.

g. Haga clic en la ficha de detalles de la PDU saliente.

**¿En qué se diferencian los números de puerto y secuencia de los resultados anteriores?**

* SOURCE PORT:1027
* DESTINATION PORT: 21
* SEQUENCE NUMBER:1
* ACKNOWLEDGEMENT NUMBER:1
* FLAGS:0b00100000 = ACK
Los puertos de origen y destino están invertidos, y tanto el número de secuencia como el de reconocimiento son 1.

h. Cierre la PDU y haga clic en Capture/Forward hasta que una segunda PDU vuelva a FTP Client. La PDU es de un color diferente.

i. Abra la PDU y seleccione Inbound PDU Details. Desplácese hasta después de la sección TCP.

**¿Cuál es el mensaje del servidor?**

Message:Welcome to PT Ftp server 

j. Haga clic en Reset Simulation (Restablecer simulación).

#### Paso 3: Examinar el tráfico DNS cuando los clientes se comunican con el servidor.
a. Repita los pasos de la Parte 1 para crear tráfico DNS.
b. En el panel de simulación, modifique las opciones de Edit Filters para que solo se muestren **DNS y UDP.**
c. Haga clic en el sobre de PDU para abrirlo.
d. Mire los detalles del modelo OSI para la PDU saliente.

**¿Qué es el protocolo de capa 4?**

UDP

¿Se consideran confiables estas comunicaciones?

No, UDP no es confiable pues no reenvia paquetes ni informa si la información llego al destino

e. Abra la ficha Detalles de PDU saliente y busque la sección UDP de los formatos de PDU. Registre los valores de SRC PORT y DEST PORT .

**¿Por qué no hay números de secuencia y reconocimiento?**

* SOURCE PORT:1027
* DESTINATION PORT: 21

<img width="374" alt="Captura de pantalla 2023-05-10 a la(s) 12 50 17 a m" src="https://github.com/Andresggomez/proyectoUTP/assets/53285339/29196e77-ab6d-41cc-87da-7746beb72ac5">

Porque UDP no necesita establecer una conexión confiable.

f. Cierre la PDU y haga clic en Capture/Forward hasta que una PDU con una marca de verificación regrese alDNS Client.
g. Cierre el sobre de PDU y seleccione Inbound PDU Details.

**¿En qué cambiaron los números de puerto y de secuencia?**

Los puertos de origen y destino están invertidos.

<img width="374" alt="Captura de pantalla 2023-05-10 a la(s) 12 52 36 a m" src="https://github.com/Andresggomez/proyectoUTP/assets/53285339/e37c2ea4-4c40-41c8-8592-7d15c5d32004">

¿Cómo se llama la última sección de la PDU? 
¿Cuál es la dirección IP para el nombre multiserver.pt.ptu?

<img width="373" alt="Captura de pantalla 2023-05-10 a la(s) 12 53 37 a m" src="https://github.com/Andresggomez/proyectoUTP/assets/53285339/6aea9bb5-ca96-48ce-bfc8-e1c83d697382">

h. Haga clic en Reset Simulation (Restablecer simulación).

### Paso 4: Examinar el tráfico de correo electrónico cuando los clientes se comunican con el servidor.
a. Repita los pasos de la Parte 1 para enviar un correo electrónico a user@multiserver.pt.ptu.

b. En el panel de simulación, modifique las opciones de Edit Filters para que solo se muestren **POP3, SMTP y TCP.**
c. Haga clic en el primer sobre de la PDU para abrirlo.
d. Haga clic en la pestaña Outbound PDU Details y desplácese hacia abajo hasta la última sección.

**¿Qué protocolo de la capa de transporte utiliza el tráfico de correo electrónico?**

TCP

**¿Se consideran confiables estas comunicaciones?**

Sí. Este protocolo es confiable ya que es orientado a conexión 

e. Registre los valores de SRC PORT (PUERTO DE ORIGEN), DEST PORT (PUERTO DE DESTINO), SEQUENCE NUM (NÚMERO DE SECUENCIA) y ACK NUM (NÚMERO DE RECONOCIMIENTO). 

**¿Cuál es el valor del campo de bandera?**

<img width="373" alt="Captura de pantalla 2023-05-10 a la(s) 1 06 23 a m" src="https://github.com/Andresggomez/proyectoUTP/assets/53285339/e427cdfe-72e7-411f-8a07-4dcb4726d6b3">

* FLAGS:0b00000010 = SYN

f. Cierre la PDU y haga clic en Capture/Forward hasta que una PDU regrese al E-Mail Client con una marca de verificación.
g. Haga clic en el sobre TCP PDU y seleccione Inbound PDU Details.

**¿En qué cambiaron los números de puerto y de secuencia?**

<img width="373" alt="Captura de pantalla 2023-05-10 a la(s) 1 09 45 a m" src="https://github.com/Andresggomez/proyectoUTP/assets/53285339/6a19121d-e20c-4434-8fca-30fc95220062">

* FLAGS:0b00010010 =SYN+ACK

Los puertos de origen y destino están invertidos, y el número de reconocimiento es 1.

h. Haga clic en la ficha de detalles de la PDU saliente.

**¿En qué se diferencian los números de puerto y de secuencia con respecto a los dos resultados anteriores?**

<img width="373" alt="Captura de pantalla 2023-05-10 a la(s) 1 11 25 a m" src="https://github.com/Andresggomez/proyectoUTP/assets/53285339/b7adac63-717e-4665-a5b5-262388b3397a">

* FLAGS:0b00010000 = ACK
Los puertos de origen y destino están invertidos, y tanto el número de secuencia como el de reconocimiento son 1.


i. Hay una segunda PDU de un color diferente que E-Mail Client hha preparado para enviar a MultiServer. Este es el comienzo de la comunicación de correo electrónico. Haga clic en este segundo sobre de PDU y seleccione Outbound PDU Details.

**¿En qué se diferencian los números de puerto y de secuencia con respecto a las dos PDU anteriores?**

<img width="378" alt="Captura de pantalla 2023-05-10 a la(s) 1 13 16 a m" src="https://github.com/Andresggomez/proyectoUTP/assets/53285339/b614090e-c77f-4641-ada9-77742a575fd9">

***
**FLAGS:0b00011000 = PSH+ACK. **
Tanto el número de secuencia como el de reconocimiento son 1.

**¿Qué protocolo de correo electrónico se relaciona con el puerto TCP 25? ¿Qué protocolo se relaciona con el 
puerto TCP 110?**

* **TCP 25 : SMTP**
* **TCP 110 : POP3**