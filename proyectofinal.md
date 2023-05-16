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



### Configuracion LAN 3

en
conf t
hostname BLAN3
vlan 30
name vlan30
exit
interface range gi1/1
switchport mode trunk
exit
interface range gi1/1
interface range gi1/1
interface range gi1/1


en
conf t
hostname BLANS1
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

en
conf t
hostname BLANS2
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

***

# 5. Diseño de pruebas de validación.

***

# 6. Ejecución de pruebas de validación y reporte de las mismas.

***

# 7. Problemas encontrados y solución a los mismos.

***

# 8. Conclusiones del diseño y despliegue.



