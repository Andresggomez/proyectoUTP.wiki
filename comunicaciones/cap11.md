# Capítulo 11. Asignación de direcciones IPv4.

## 11.1 Estructura de la dirección IPv4
Porciones de red y de host se refiere a la forma en que se divide una dirección IPv4 jerárquica de 32 bits en dos partes, una parte de red y una parte de host. Los bits dentro de la porción de red deben ser idénticos para todos los dispositivos en la misma red, mientras que los bits dentro de la porción de host deben ser únicos para identificar un host específico dentro de una red. La máscara de subred se utiliza para identificar la porción de red y host de una dirección IPv4. 

La máscara de subred es una secuencia de bits consecutivos de 1 y 0 que se compara con la dirección IPv4 para determinar su parte de red y de host. La longitud del prefijo es una notación alternativa que se utiliza para identificar la máscara de subred y se define como el número de bits establecidos en 1 en la máscara de subred.

## 11.2 Unidifusión, difusión y multidifusión de IPv4

Unidifusión y difusión son dos formas diferentes de enviar paquetes en una red. La unidifusión se refiere a un dispositivo que envía un mensaje a otro dispositivo en una comunicación uno a uno. Un paquete de unidifusión tiene una dirección IP de destino que es una dirección de unidifusión que va a un único destinatario. 

Por otro lado, la difusión se refiere a un dispositivo que envía un mensaje a todos los dispositivos de una red en comunicaciones unipersonales. Los paquetes de difusión tienen una dirección IPv4 de destino que contiene solo números uno (1) en la porción de host. Todos los dispositivos del mismo dominio de difusión deben procesar un paquete de difusión. 

Un dominio de difusión identifica todos los hosts del mismo segmento de red. Además de la dirección de difusión 255.255.255.255, hay una dirección IPv4 de difusión para cada red, llamada difusión dirigida. Esta dirección utiliza la dirección más alta de la red, que es la dirección donde todos los bits de host son 1s.

## 11.3 Tipos de direcciones IPv4


## Laboratorio fisico 11.10.2

## Paso 1: Determinar cuántas direcciones de host y cuántas subredes hay disponibles.
¿Cuántas direcciones de host están disponibles en una red /25?
126

¿Cuál es la cantidad total de direcciones de host que se necesitan en el diagrama de la topología?
80

¿Cuántas subredes se necesitan en la topología de la red?
6

## Paso 2: Determinar la subred más grande.
¿Cuál es la descripción de la subred (p. ej., enlace “BR1 G0/1 LAN” o “BR1-HQ WAN”)?
BR1 LAN

¿Cuántas direcciones IP se requieren en la subred más grande?
40

¿Qué máscara de subred puede admitir tantas direcciones de host?
/26 or 255.255.255.192

¿Cuántas direcciones de host admite en total esa máscara de subred?
62

¿Puede subred la dirección de red 192.168.33.128/25 para admitir esta subred?
Sí

¿Cuáles son las direcciones de red que resultarían de esta subred?
192.168.33.128/26 and 192.168.33.192/26

Utilice la primera dirección de red para esta subred.

## Paso 3: Determinar la segunda subred más grande.
¿Cuál es la descripción de la subred?
BR2 LAN

¿Cuántas direcciones IP se requieren para la segunda subred más grande?
25

¿Qué máscara de subred puede admitir tantas direcciones de host?
/27 or 255.255.255.224

¿Cuántas direcciones de host admite en total esa máscara de subred?
30

¿Se puede volver a dividir la subred restante en subredes sin que deje de admitir esta subred?
Sí

¿Cuáles son las direcciones de red que resultarían de esta subred
192.168.33.192/27 and 192.168.33.224/27

Utilice la primera dirección de red para esta subred.

## Paso 4: Determinar la subred más grande.
¿Cuál es la descripción de la subred?
LAN IoT BR2

¿Cuántas direcciones IP se necesitan para la siguiente subred más grande?
5

¿Qué máscara de subred puede admitir tantas direcciones de host?
/29 or 255.255.255.248

¿Cuántas direcciones de host admite en total esa máscara de subred?
6

¿Se puede volver a dividir la subred restante en subredes sin que deje de admitir esta subred?
Sí

¿Cuáles son las direcciones de red que resultarían de esta subred?
192.168.33.224/29, 192.168.33.232/29, 192.168.33.240/29 y 192.168.33.248/29

Utilice la primera dirección de red para esta subred.
Utilice la segunda dirección de red para la red local de CCTV.
Utilice la tercera dirección de red para la LAN HVAC C2.

## Paso 5: Determine la cuarta subred más grande.
¿Cuál es la descripción de la subred?
Enlace BR1-BR2

¿Cuántas direcciones IP se necesitan para la siguiente subred más grande?
2

¿Qué máscara de subred puede admitir tantas direcciones de host?
/30 or 255.255.255.252

¿Cuántas direcciones de host admite en total esa máscara de subred?
2

¿Se puede volver a dividir la subred restante en subredes sin que deje de admitir esta subred?
Sí

¿Cuáles son las direcciones de red que resultarían de esta subred?
192.168.33.248/30 and 192.168.33.252/30

Utilice la primera dirección de red para esta subred.

Parte 2: Diseñar el esquema de direccionamiento VLSM
Paso 1: Calcular la información de subred.
Utilice la información que obtuvo en la parte 1 para completar la siguiente tabla.



Descripción de la subred | Cantidad de hosts necesarios | Dirección de red/CIDR | Primera dirección de host | Dirección de difusión
-- | -- | -- | -- | --
BR1 LAN | 40 | 192.168.33.128/25 | 192.168.33.129 | 192.168.33.191
BR2 LAN | 25 | 192.168.33.192/27 | 192.168.33.193 | 192.168.33.223
BR2 IoT LAN | 5 | 192.168.33.224/29 | 192.168.33.225 | 192.168.33.231
BR2 CCTV LAN | 4 | 192.168.33.232/29 | 192.168.33.233 | 192.168.33.239
BR2 HVAC C2LAN | 4 | 192.168.33.240/29 | 192.168.33.241 | 192.168.33.247
Enlace BR1-BR2 | 2 | 192.168.33.248/30 | 192.168.33.249 | 192.168.33.251




## Paso 2: Completar la tabla de direcciones de interfaces de dispositivos.
Asigne la primera dirección de host en la subred a las interfaces Ethernet. Se debe asignar a BR1 la primera dirección de host en el enlace BR1-BR2.



Dispositivo | Interfaz | Dirección IP | Máscara de subred | Interfaz del dispositivo
-- | -- | -- | -- | --
BR1 | G0/0/0 | 192.168.33.249 | 255.255.255.252 | Enlace BR1-BR2
  | G0/0/1 | 192.168.33.129 | 255.255.255.192 | LAN de 40 hosts
BR2 | G0/0/0 | 192.168.33.250 | 255.255.255.252 | Enlace BR1-BR2
  | G0/0/1 | 192.168.33.193 | 255.255.255.224 | 25 LAN host

## Parte 3: Realizar el cableado y configurar la red IPv4
En la Parte 3, cableará la red para que coincida con la topología y configure los tres routers utilizando el esquema de dirección VLSM que desarrolló en la Parte 2.

## Paso 1: Realizar el cableado de red tal como se muestra en la topología.
## Paso 2: Configurar los parámetros básicos para cada router.
## Paso 3: Configurar las interfaces en cada router.
## Paso 4: Guardar la configuración en todos los dispositivos.
BR1# copy running-config startup-config
BR2# copy running-config startup-config

## Paso 5: Probar la conectividad.
a. Desde BR1, ping a la interfaz G0/0/0 de BR2.
b. Desde BR2, ping a la interfaz G0/0/0 de BR1.
c. Si los pings no se realizan correctamente, solucione los problemas de conectividad.


