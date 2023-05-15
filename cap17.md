# 17.8.1 Lab – Diseñar y construir una red de empresa pequeña Respuestas (versión para el instructor)

## Objetivos
Explicar la forma en que se crea, se configura y se verifica una red pequeña de segmentos conectados directamente.

## Información básica/situación
Nota: Esta actividad se completa mejor en grupos de 2-3 estudiantes.

# Diseñe y arme una red desde cero.

1. Su diseño debe incluir un mínimo de un router Cisco 4321, dos switches Cisco 2960 y dos PCs.
2. Configure completamente la red y utilice IPv4 o IPv6 (debe incluirse la división en subredes como parte del esquema de direccionamiento).
3. Revise la red mediante, por lo menos, cinco comandos show.
4. Proteja la red con SSH, contraseñas seguras y contraseñas de consola (como mínimo).
5. Cree una tabla de evaluación para utilizarla en la puntuación informal de pares. Presente su proyecto final a la clase y esté preparado para responder las preguntas de sus pares y del instructor.

Preguntas de reflexión
### **1. ¿Cuál fue la parte más difícil de esta actividad?**
Escoger el mejor direccionamiento puede ser la parte mas complicada e importante del proyecto, pues la calidad del servicio y la escalabilidad depende de la capacidad de aumentar la red de forma sencilla

### 2. **¿Por qué piensa que el registro de la red es tan importante en esta actividad y en el mundo real?**
El registro es fundamental para una buena administración de red. Sin él, los administradores de red tienen que recrear topologías y verificar físicamente el direccionamiento, entre otras tareas. Esto toma tiempo, que podría dedicarse a cualquier otro asunto.

### 1 : Diseño de la red

Cree una pequeña red de segmentos conectados directamente, como mínimo 1 router, 2 switches y 2 PC, e incluya una captura de pantalla de la red en su documentación final.
***

![red pequeña](https://github.com/Andresggomez/proyectoUTP/assets/53285339/d28ba502-c6c0-4ea5-a022-f300b7b9dfd4)

***

### 2 : Hacer VLSM con ip de red 192.169.1.0/24 para una sub red de 50 hosts y otra de 100 hosts

Se Configura la red para incluir switches, routers y dispositivos finales usando direccionamiento VLS de red. Se usa direccionamiento lógico IPv4 estático.

### Tabla esquema de direccionamiento físico para el router, el switch, la PC y Mail-Server

Subnet Name | Needed Size | Allocated Size | Address | Mask | Dec Mask | Assignable Range | Broadcast
-- | -- | -- | -- | -- | -- | -- | --
LAN B | 100 | 126 | 192.169.1.0 | /25 | 255.255.255.128 | 192.169.1.1 - 192.169.1.126 | 192.169.1.127
LAN A | 50 | 62 | 192.169.1.128 | /26 | 255.255.255.192 | 192.169.1.129 - 192.169.1.190 | 192.169.1.19
***
**Configuración nombre y seguridad ssh: R1**
```
Router>en
Router#conf term
Router(config)#hostname R1
R1(config)#enable secret ciscoenpass
R1(config)#line console 0
R1(config-line)#password ciscoconpass
R1(config-line)#login
R1(config-line)#exit
R1(config)#ip domain-name midominio.com
R1(config)#username admin secret ciscoadminpass
R1(config)#crypto key generate rsa general-keys modulus 1024
R1(config)#line vty 0 15
R1(config-line)#transport input ssh
R1(config-line)#logi
R1(config-line)#login local
R1(config-line)#exit
```

**Configuración IPv4: R1**

```
R1(config-if)#int g0/0/1
R1(config-if)#description LAN A
R1(config-if)#ip address 192.169.1.190 255.255.255.192
R1(config-if)#no shutdown 


R1(config)#int g0/0/0
R1(config-if)#description LAN B
R1(config-if)#ip address 192.169.1.126 255.255.255.128
R1(config-if)#no shutdown 

```
**Configuración nombre, seguridad ssh e IPv4 BS1**

```
Switch>en
Switch#conf term
Switch(config)#hostname BS1
BS1(config)# enable secret ciscoenpass
BS1(config)#line console 0
BS1(config-line)#password ciscoconpass
BS1(config-line)#login
BS1(config-line)#exit
BS1(config)#ip domain-name midominio.com
BS1(config)#user admin secret ciscoadmpass
BS1(config)#crypto key generate rsa general-keys modulus 1024
BS1(config)#line vty 0 15
BS1(config-line)#transport input ssh
BS1(config-line)#login local
BS1(config-line)#exit

BS1(config)#int vlan 1
BS1(config-if)#ip address 192.169.1.125 255.255.255.128
BS1(config-if)#no shutdown
BS1(config-if)#exit

BS1(config)#ip default-gateway 192.169.1.126
```

**Configuración nombre, seguridad ssh e IPv4 BS2**
```
Switch>en 
Switch#conf term
Switch(config)#hostname BS2
BS2(config)#enable secret ciscoenpass
BS2(config)#line console 0
BS2(config-line)#password ciscoconpass
BS2(config-line)#login
BS2(config-line)#exit
BS2(config)#ip domain-name midominio.com
BS2(config)#user admin secret ciscoadmpas
BS2(config)#crypto key generate rsa general-keys modulus 1024
BS2(config)#line vty 0 15
BS2(config-line)#transport input ssh
BS2(config-line)#login local
BS2(config-line)#exit

BS2(config)#int vlan 1
BS2(config-if)#ip address 192.169.1.123 255.255.255.128
BS2(config-if)#no shutdown
BS2(config-if)#exit
BS2(config)#ip default-gateway 192.169.1.126
```

**Configuración nombre, seguridad ssh e IPv4 AS1**
```
Switch>en
Switch#conf term
Switch(config)#hostname AS1
AS1(config)#enable secret ciscoenpass
AS1(config)#line console 0
AS1(config-line)#password ciscoconpass
AS1(config-line)#login
AS1(config-line)#exit
AS1(config)#ip domain-name midominio.com
AS1(config)#user admin secret ciscoadmpass
AS1(config)#crypto key generate rsa general-keys modulus 1024
AS1(config)#line vty 0 15
AS1(config-line)#transport input ssh
AS1(config-line)#login local
AS1(config-line)#exit

AS1(config)#int vlan 1
AS1(config-if)#ip address 192.169.1.189 255.255.255.192
AS1(config-if)#no shutdown
AS1(config-if)#exit
AS1(config)#ip default-gateway 192.169.1.190
```

***

### 5: Tabla de evaluación sugerida y ejemplos de registro:

Nota: Esta rúbrica incluye un total de 100 puntos para la categoría de puntos ganados (si se cumplen los estándares mínimos). Los instructores podrán considerar agregar puntos extra por trabajo adicional o avanzado en cualquier categoría de requisitos.


Requisito | Puntos obtenidos
-- | --
Topología física: mínimo 1   router Cisco 4321, 2 switches Cisco 2960, 2 PC | (sugeridos 20)
Direccionamiento lógico: ¿se utiliza la división en   subredes? | (sugeridos 20
Prueba de conectividad: hacer ping al router | (sugeridos 20)
Comandos show (por lo menos, cinco comandos registrados como línea de base) | (sugeridos 20)
Seguridad (SSH, contraseñas seguras, seguridad de la   consola): documentada mediante el comando show running-configuration | (sugeridos 20)




