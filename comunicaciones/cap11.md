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


***

# Packet Tracer - Práctica de Diseño e Implementación de VLSM

## Aspectos básicos
En esta actividad, se le da una dirección de red /24 para usar para diseñar un esquema de direccionamiento VLSM. Según un conjunto de requisitos, asignará subredes y direccionamiento, configurará dispositivos y verificará la conectividad.

## Parte 1: Examinar los requisitos de red
### Paso 1: Determinar el número de subredes necesarias.
Dividirá en subredes la dirección de red 172.31.103.0/24. La red tiene los siguientes requisitos:

* Room-114 LAN requerirá 27 direcciones IP de host
* Room-279 LAN requerirá 25 direcciones IP de host
* Room-312 LAN requerirá 14 direcciones IP de host
* Room-407 LAN requerirá 8 direcciones IP de host

### Pregunta:
### ¿Cuántas subredes se necesitan en la topología de red ?
Se necesitan 5 subredes en total

### Paso 2: Determine la información de la máscara de subred para cada subred.

a. Qué máscara de subred acomodará la cantidad de direcciones IP requeridas para Room-114?. ¿Cuántas direcciones de host utilizables admitirá esta subred?

Subnet Name | Needed Size | Allocated Size | Address | Mask
-- | -- | -- | -- | --
Room-114 | 27 | 30 | 172.31.103.0 | /27

b. Qué máscara de subred acomodará la cantidad de direcciones IP requeridas para Room-279?. ¿Cuántas direcciones de host utilizables admitirá esta subred?
Subnet Name | Needed Size | Allocated Size | Address | Mask
-- | -- | -- | -- | --
Room-279 | 25 | 30 | 172.31.103.32 | /27

c. Qué máscara de subred admitirá la cantidad de direcciones IP requeridas para Room-312?. ¿Cuántas direcciones de host utilizables admitirá esta subred?
Subnet Name | Needed Size | Allocated Size | Address | Mask
-- | -- | -- | -- | --
Room-312 | 14 | 14 | 172.31.103.64 | /28


d. Qué máscara de subred admitirá la cantidad de direcciones IP requeridas para Room-407?. ¿Cuántas direcciones de host utilizables admitirá esta subred?
Subnet Name | Needed Size | Allocated Size | Address | Mask
-- | -- | -- | -- | --
Room-407 | 8 | 14 | 172.31.103.80 | /28

e. ¿Qué máscara de subred admitirá la cantidad de direcciones IP requerida para la conexión entre Branch1 y Branch2?

Subnet Name | Needed Size | Allocated Size | Address | Mask
-- | -- | -- | -- | --
WAN-LINKS | 2 | 2 | 172.31.103.96 | /30


## Parte 2: Diseñar el esquema de direccionamiento VLSM
### Paso 1: divide el 172.31.103.0/24 red basada en el número de hosts por subred.
a. Utilice la primera subred para admitir la LAN más grande.
b. Utilice la segunda subred para admitir la segunda LAN más grande.
c. Utilice la tercera subred para admitir la tercera LAN más grande.
d. Utilice la cuarta subred para admitir la cuarta LAN más grande.
e. Use Utilice la quinta subred para admitir la conexión entre Branch1 y Branch2.

### Paso 2: Documente las subredes VLSM.
Complete la Tabla de Subred, enumerando la descripciones de subred (ejemplo. Room-114 LAN), la cantidad de hosts necesarios, luego la dirección de red para la subred, la primera dirección de host utilizable y la dirección de difusión. Repita hasta que se incluyan todas las direcciones.

### Tabla de subredes

Subnet Name | Needed Size | Allocated Size | Address | Mask | Dec Mask | Assignable Range | Broadcast
-- | -- | -- | -- | -- | -- | -- | --
Room-114 | 27 | 30 | 172.31.103.0 | /27 | 255.255.255.224 | 172.31.103.1 - 172.31.103.30 | 172.31.103.31
Room-279 | 25 | 30 | 172.31.103.32 | /27 | 255.255.255.224 | 172.31.103.33 - 172.31.103.62 | 172.31.103.63
Room-312 | 14 | 14 | 172.31.103.64 | /28 | 255.255.255.240 | 172.31.103.65 - 172.31.103.78 | 172.31.103.79
Room-407 | 8 | 14 | 172.31.103.80 | /28 | 255.255.255.240 | 172.31.103.81 - 172.31.103.94 | 172.31.103.95
WAN-LINKS | 2 | 2 | 172.31.103.96 | /30 | 255.255.255.252 | 172.31.103.97 - 172.31.103.98 | 172.31.103.99

### Paso 3: Documente el esquema de direccionamiento.
## Tabla de asignación de direcciones
***

Dispositivo | Interfaz | Dirección IP | Máscara de subred | Gateway predeterminado
-- | -- | -- | -- | --
Branch1 | G0/0 | 172.31.103.1 | 255.255.255.224 | No corresponde
Branch1 | G0/1 | 172.31.103.33 | 255.255.255.224 | No corresponde
Branch1 | S0/0/0 | 172.31.103.97 | 255.255.255.252 | N/D
Branch2 | G0/0 | 172.31.103.65 | 255.255.255.240 | N/D
Branch2 | G0/1 | 172.31.103.81 | 255.255.255.240 | N/D
Branch2 | S0/0/0 | 172.31.103.98 | 255.255.255.252 | N/D
Room-114 | VLAN 1 | 172.31.103.2 | 255.255.255.224  | 172.31.103.1
Room-279 | VLAN 1 | 172.31.103.34 | 255.255.255.224  | 172.31.103.33
Room-312 | VLAN 1 | 172.31.103.66 | 255.255.255.240 | 172.31.103.65
Room-407 | VLAN 1 | 172.31.103.82 | 255.255.255.240 | 172.31.103.81
PC-A | NIC | 172.31.103.30 | 255.255.255.224 | 172.31.103.1
PC-B | NIC | 172.31.103.62 | 255.255.255.224| 172.31.103.33
PC-C | NIC | 172.31.103.78 | 255.255.255.240 | e172.31.103.65
PC-D | NIC | 172.31.103.94 | 255.255.255.240 | 172.31.103.81


***
a. Asigne las primeras direcciones IP utilizables a Branch1 para los dos enlaces LAN y el enlace WAN.

b. Asigne las primeras direcciones IP utilizables a Branch2 para los dos enlaces LAN. Asigne la última dirección IP utilizable al enlace WAN.

c. Asigne las segundas direcciones IP utilizables a los switches.

d. Asigne las últimas direcciones IP utilizables a los hosts.

## Parte 3: Asignar direcciones IP a los dispositivos y verificar la conectividad
La mayor parte de la asignación de direcciones IP ya está configurada en en esta red. Implemente los siguientes pasos para completar la configuración del direccionamiento.

### Paso 1: Configure el direccionamiento IP en las interfaces LAN del router Branch1.

```
Branch1>en
Branch1#configure terminal 

Branch1(config)#interface g0/0
Branch1(config-if)#ip address 172.31.103.1 255.255.255.224
Branch1(config-if)#no shutdown 

Branch1(config)#interface g0/1
Branch1(config-if)#ip address 172.31.103.33 255.255.255.224
Branch1(config-if)#no shutdown 
```

### Paso 2: Configure el direccionamiento IP en Room-312, cambie incluyendo la default gateway.
```
Room-312>en
Room-312#configure terminal 
Room-312(config)#interface vlan 1
Room-312(config-if)#ip address 172.31.103.66 255.255.255.240
Room-312(config-if)#no shutdown
Room-312(config-if)#exit
Room-312(config)#ip default-gateway 172.31.103.65
```

### Paso 3: Configure el direccionamiento IP en PC-D, incluida la puerta de enlace predeterminada.

***
<img width="316" alt="Captura de pantalla 2023-05-10 a la(s) 12 59 24 p m" src="https://github.com/Andresggomez/proyectoUTP/assets/53285339/be88c70a-8311-481f-8d28-19ef12be2370">
***

### Paso 4: Verificar la conectividad.

Solo puede verificar la conectividad desde Branch1, Room-312 y ERROR: VARIABLE NOT FOUND [[nombrePC4Name]]. Sin embargo, debería poder hacer ping a todas las direcciones IP enumeradas en la Tabla de direcciones .

<img width="621" alt="Captura de pantalla 2023-05-10 a la(s) 1 01 57 p m" src="https://github.com/Andresggomez/proyectoUTP/assets/53285339/a78046dd-12f6-463c-a9cf-bcb76cbb5d06">


