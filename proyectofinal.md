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

El objetivo principal de este proyecto de comunicaciones es garantizar la conectividad entre los diversos hosts y funcionarios que trabajan en la sede A la sede B. Para lograrlo, implementaremos soluciones de enrutamiento y configuraremos las políticas de seguridad adecuadas para garantizar una comunicación fluida y segura.

En el entorno actual de las nuevas tecnologías, donde la comunicación efectiva y la colaboración son fundamentales, la creación de una red de computadoras confiable y segura se vuelve crucial para garantizar la conectividad entre diferentes departamentos de una empresa en diferentes ciudades o edificios. En este proyecto, se enfoca en diseñar una red que conecte la SEDE A, con sus dos subredes, LAN 1 con 650 y LAN 2 con 450 hosts, con la SEDE B, que cuenta con una subred LAN 3 de 150 hosts y una subred de Servicios que incluye un Web-Server y un servidor de correo que usa SMTP y POP3.

Para lograrlo, se utilizará el método de Máscara de Subred de Longitud Variable (VLSM), lo que permitirá subdividir las direcciones IP disponibles de la red principal de IPv4 **172.16.96.0/20** e IPv6 **2001:dba:aca9** en subredes más pequeñas y adaptar las máscaras de subred para satisfacer las necesidades específicas de cada uno de los segmentos de red de esta mediana empresa. Esto garantizará una asignación eficiente de direcciones IP y permitirá un crecimiento futuro sin problemas gracias al doble stack de direccionamiento para IPv4 e IPv6.

La capacitación sobre de Cisco CCNA v7 será de vital importancia para implementar y administrar la red ya que a través de la configuración de dispositivos como routers y switches, estableceremos las rutas de comunicación necesarias para asegurar la conectividad entre las sedes usando Routing Information Protocol versión 2 (RIPv2), este protocolo de enrutamiento se utiliza para intercambiar información de enrutamiento entre routers.

Además, será crucial implementar tanto IPv4 como IPv6 para asegurar la compatibilidad y el aprovechamiento de las ventajas de ambos protocolos. Esto nos permitirá utilizar el amplio espacio de direccionamiento de IPv6, así como las características mejoradas de seguridad y calidad de servicio (QoS), al tiempo que aseguramos la interoperabilidad con las aplicaciones y servicios existentes basados en IPv4.

A lo largo de este informe, se abordara los pasos necesarios para diseñar y configurar la red, comenzando por el análisis de los requisitos de conectividad entre las sedes y las subredes requeridas. Luego, se aplicará el método de Subnetting con VLSM para asignar direcciones IP específicas a cada subred y estableceremos las configuraciones de enrutamiento y seguridad utilizando lo aprendido durante el curso de Cisco CCNA v7.

También consideraremos la implementación de los servicios adicionales, como el Web-Server y el servidor de correo en la subred de servicios de la SEDE B, asegurándonos de que estén correctamente configurados y accesibles para los funcionarios de ambas sedes.

En resumen, este proyecto se enfoca en la creación de una red empresarial de más de 1200 hosts con un crecimiento del 5% utilizando VLSM para garantizar la conectividad entre la SEDE A y la SEDE B, incluyendo subredes específicas y servicios adicionales. Al finalizar este proyecto, los funcionarios de ambas sedes podrán comunicarse y colaborar de manera efectiva, lo que mejorará la eficiencia y la productividad de la empresa.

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



