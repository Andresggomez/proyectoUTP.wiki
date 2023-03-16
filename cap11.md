# Capítulo 11. Asignación de direcciones IPv4.

## 11.1 Estructura de la dirección IPv4
Porciones de red y de host se refiere a la forma en que se divide una dirección IPv4 jerárquica de 32 bits en dos partes, una parte de red y una parte de host. Los bits dentro de la porción de red deben ser idénticos para todos los dispositivos en la misma red, mientras que los bits dentro de la porción de host deben ser únicos para identificar un host específico dentro de una red. La máscara de subred se utiliza para identificar la porción de red y host de una dirección IPv4. 

La máscara de subred es una secuencia de bits consecutivos de 1 y 0 que se compara con la dirección IPv4 para determinar su parte de red y de host. La longitud del prefijo es una notación alternativa que se utiliza para identificar la máscara de subred y se define como el número de bits establecidos en 1 en la máscara de subred.

## 11.2 Unidifusión, difusión y multidifusión de IPv4

Unidifusión y difusión son dos formas diferentes de enviar paquetes en una red. La unidifusión se refiere a un dispositivo que envía un mensaje a otro dispositivo en una comunicación uno a uno. Un paquete de unidifusión tiene una dirección IP de destino que es una dirección de unidifusión que va a un único destinatario. 

Por otro lado, la difusión se refiere a un dispositivo que envía un mensaje a todos los dispositivos de una red en comunicaciones unipersonales. Los paquetes de difusión tienen una dirección IPv4 de destino que contiene solo números uno (1) en la porción de host. Todos los dispositivos del mismo dominio de difusión deben procesar un paquete de difusión. 

Un dominio de difusión identifica todos los hosts del mismo segmento de red. Además de la dirección de difusión 255.255.255.255, hay una dirección IPv4 de difusión para cada red, llamada difusión dirigida. Esta dirección utiliza la dirección más alta de la red, que es la dirección donde todos los bits de host son 1s.

## 11.3 Tipos de direcciones IPv4


## 