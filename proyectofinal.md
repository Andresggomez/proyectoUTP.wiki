# PROYECTO FINAL COMUNICACIONES II

## Asignación de direcciones IPv4 VLSM 

1. Se requiere realizar el diseño de direccionamiento jerárquico dejando previsto un crecimiento del 5% en cada una de las áreas y además brindando la posibilidad de crecer en dependencias.

**Consideraciones :** Todos los dispositivos deben operar con doble stack de direccionamiento para IPv4 e IPv6,
***
Subnet Name | Needed Size | Allocated Size | Address | Mask | Dec Mask | Assignable Range | Broadcast
-- | -- | -- | -- | -- | -- | -- | --
LAN 1 | 683 | 1022 | 172.16.96.0 | /22 | 255.255.252.0 | 172.16.96.1 - 172.16.99.254 | 172.16.99.255
LAN 2 | 473 | 510 | 172.16.100.0 | /23 | 255.255.254.0 | 172.16.100.1 - 172.16.101.254 | 172.16.101.255
LAN 3 | 158 | 254 | 172.16.102.0 | /24 | 255.255.255.0 | 172.16.102.1 - 172.16.102.254 | 172.16.102.255
LAN 4 Crecimiento | 105 | 126 | 172.16.103.0 | /25 | 255.255.255.128 | 172.16.103.1 - 172.16.103.126 | 172.16.103.127
SERVICIOS | 11 | 14 | 172.16.103.128 | /28 | 255.255.255.240 | 172.16.103.129 - 172.16.103.142 | 172.16.103.143
WAM | 2 | 2 | 172.16.103.144 | /30 | 255.255.255.252 | 172.16.103.145 - 172.16.103.146 | 172.16.103.147
***

* Red principal: 172.16.96.0/20
* Direcciones IP disponibles en la red principal: 4094
* Número de direcciones IP requeridas: 1432
* Direcciones IP disponibles en subredes asignadas: 1928
* Se utiliza aproximadamente el 47 % del espacio de direcciones de la red central disponible
* Aproximadamente el 74% del espacio de direcciones de la red se utiliza en subredes

## Seguridad
Garantizar los elementos de seguridad en la configuración de los dispositivos:
 - 1. Prevenir el acceso no autorizado a los equipos
 - 2. Seguridad en los procesos de configuración remota.

## Enrutamiento
Investigar, diseñar e implementar el enrutamiento entre las sedes para la comunicación de todos los dispositivos que hacen parte de la topología.

# 1. Introducción

***

# 2. Descripción de requerimientos
 - a. Requerimientos de cantidad de áreas ó redes.
 - b. Requerimientos de direccionamiento, considerando número de usuarios finales, dispositivos de telecomunicación, etc. Considerar para cada área.
 - c. Requerimientos de servicios.
 - d. Requerimientos de seguridad indicando los protocolos a usar y por qué.
   - i. Seguridad de acceso
   - ii. Seguridad para configuración remota.
 - e. Requerimientos de enrutamiento.

***

# 3. Descripción de las decisiones de diseño, explicando los protocolos usados y cómo estos permiten dar respuesta a los requerimientos.

***

# 4. Descripción de la configuración.

## Configuración Router SEDE A-B
### **Router SEDE A**
```
en
conf t
hostname SEDE-A
interface gi0/0.10
encapsulation dot1q 10
ip ad 172.16.99.254 255.255.252.0
exit

interface gi0/0
no sh

exit
interface gi0/1.20
encapsulation dot1q 20
ip ad 172.16.101.254 255.255.254.0
exit

interface gi0/1
no sh

exit

interface se0/1/0
ip ad 172.16.103.145 255.255.255.252
clock rate 64000
no sh
exit

router rip
version 2
network 172.16.96.0
network 172.16.100.0
network 172.16.103.144
no auto-summary
```

### **Router SEDE B**

```
en
conf t
hostname SEDE-B

interface gi0/0.30
encapsulation dot1q 30
ip ad 172.16.102.254 255.255.255.0
exit
interface gi0/0
no sh
exit

interface gi0/1.40
encapsulation dot1q 40
ip ad 172.16.103.142 255.255.255.240
exit
interface gi0/1
no sh
exit

interface se0/1/0
ip ad 172.16.103.146 255.255.255.252
no sh
exit

router rip
version 2
network 172.16.102.0
network 172.16.103.128
network 172.16.103.144
no auto-summary

```

## **Configuración Switch Troncal A LAN 1**

```
en
conf t
hostname ALAN1
vlan 10
name vlan10
exit
interface range gi0/1
switchport mode trunk
exit

interface range gi1/1
switchport mode trunk
exit
interface range gi2/1
switchport mode trunk
exit
interface range gi3/1
switchport mode trunk
exit
interface range gi4/1
switchport mode trunk
exit
interface range gi5/1
switchport mode trunk
exit
interface range gi6/1
switchport mode trunk
exit
```

## **Configuración Switch A LAN 1 S1-29**

```
en
conf t
hostname ALAN1S1
vlan 10
name vlan10
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 10
exit
interface range gi0/1
switchport mode trunk
exit
```

***

```
en
conf t
hostname ALAN1S2
vlan 10
name vlan10
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 10
exit
interface range gi0/1
switchport mode trunk
exit
```

***
```
en
conf t
hostname ALAN1S5
vlan 10
name vlan10
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 10
exit
interface range gi0/1
switchport mode trunk
exit
```
***
```
en
conf t
hostname ALAN1S29
vlan 10
name vlan10
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 10
exit
interface range gi0/1
switchport mode trunk
exit
```
***

## **Configuración Switch Troncal A LAN 2**
```
en
conf t
hostname ALAN2
vlan 20
name vlan20
exit
interface range gi0/1
switchport mode trunk
exit

interface range gi1/1
switchport mode trunk
exit
interface range gi2/1
switchport mode trunk
exit
interface range gi3/1
switchport mode trunk
exit
interface range gi4/1
switchport mode trunk
exit
interface range gi5/1
switchport mode trunk
exit
interface range gi6/1
switchport mode trunk
exit
```
## **Configuración Switch A LAN 2 S1-20**

```
en
conf t
hostname ALAN2S1
vlan 20
name vlan20
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 20
exit
interface range gi0/1
switchport mode trunk
exit
```

***

```
en
conf t
hostname ALAN2S2
vlan 20
name vlan20
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 20
exit
interface range gi0/1
switchport mode trunk
exit
```

***

```
en
conf t
hostname ALAN2S5
vlan 20
name vlan20
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 20
exit
interface range gi0/1
switchport mode trunk
exit
```

***

```
en
conf t
hostname ALAN1S20
vlan 20
name vlan20
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 20
exit
interface range gi0/1
switchport mode trunk
exit
```
## **Configuración Switch B SERVICIOS **
```
en
conf t
hostname BSERVICIOS
vlan 40
name vlan40
exit
interface range gi0/1
switchport mode trunk
exit

interface range gi1/1
switchport mode access 
switchport access vlan 40
exit

interface range gi2/1
switchport mode access 
switchport access vlan 40
exit

interface range gi3/1
switchport mode access 
switchport access vlan 40
exit
```

## **Configuración Switch Troncal B LAN 3**

```
en
conf t
hostname BLAN3
vlan 30
name vlan30
exit
interface range gi0/1
switchport mode trunk
exit

interface range gi1/1
switchport mode trunk
exit
interface range gi2/1
switchport mode trunk
exit
interface range gi3/1
switchport mode trunk
exit
interface range gi4/1
switchport mode trunk
exit
interface range gi5/1
switchport mode trunk
exit
interface range gi6/1
switchport mode trunk
exit
```

## **Configuración Switch BLAN3S1-6**
```
en
conf t
hostname BLAN3S1
vlan 30
name vlan30
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 30
exit
interface range gi0/1
switchport mode trunk
exit
```
***
```
en
conf t
hostname BLAN3S2
vlan 30
name vlan30
exit
interface range fa0/1-24
switchport mode access 
switchport access vlan 30
exit
interface range gi0/1
switchport mode trunk
exit
```
***
```
en
conf t
hostname BLAN3S3
```
```
en
conf t
hostname BLAN3S4
```
```
en
conf t
hostname BLAN3S5
```
```
en
conf t
hostname BLAN3S6
```
***

# 5. Diseño de pruebas de validación.

***

# 6. Ejecución de pruebas de validación y reporte de las mismas.

***

# 7. Problemas encontrados y solución a los mismos.
1. Problemas de conectividad entre sedes
2. Problemas para conectar todos los host al switch que va al router de la SEDES A-B


***

# 8. Conclusiones del diseño y despliegue.



