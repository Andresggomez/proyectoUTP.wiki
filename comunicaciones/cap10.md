# Capítulo 10. Configuración básica de un router

## 10.1 Pasos básicos en la configuración de un router:

Al configurar la configuración inicial en un enrutador, se deben completar las siguientes tareas:

**Configure el nombre del dispositivo:**

Router(config)# hostname hostname

**Proteja el modo EXEC con privilegios:**

Router(config)# enable secret password

**Proteja el modo EXEC de usuario:**

Router(config)# line console 0
Router(config-line)# password password
Router(config-line)# login

**Proteja el acceso remoto por Telnet y SSH:**

Router(config-line)# line vty 0 4
Router(config-line)# password password
Router(config-line)# login
Router(config-line)# transport input {ssh | telnet}

**Proteja todas las contraseñas del archivo de configuración:**

Router(config-line)# exit
Router(config)# service password-encryption

**Proporcione una notificación legal:**

Router(config)# banner motd delimiter message delimiter

**Guarde la configuración:**

Router(config)# end
Router# copy running-config startup-config

## 10.2 Configuración de interfaces
La configuración de las interfaces de los routers es fundamental para permitir que los dispositivos finales se conecten a ellos. Primero, se debe emitir el comando "interface type-and-number" para seleccionar la interfaz que se desea configurar. Luego, se deben emitir los siguientes comandos: "description description-text", "ip address ipv4-address subnet-mask", "ipv6 address ipv6-address/prefix-length" y "no shutdown" para activar la interfaz. 

Es importante mencionar que cuando se habilita una interfaz, se debe conectar a otro dispositivo, como un switch o un router, para que la capa física se active. En caso de que no haya un switch Ethernet, ambas interfaces de interconexión deben estar configuradas y habilitadas. Aunque el comando "description" no es necesario para habilitar una interfaz, se recomienda utilizarlo para proporcionar información sobre el tipo de red conectada. En el caso de las conexiones entre enrutadores, es importante configurar y habilitar ambas interfaces de interconexión. Para ilustrar el proceso de configuración, se presenta un ejemplo de configuración de las interfaces de los routers utilizando comandos específicos.
***

## 10.3 Configuración del gateway predeterminado
La configuración de la puerta de enlace predeterminada es importante para que los dispositivos se comuniquen correctamente en una red. Si la red local tiene varios enrutadores, se debe seleccionar uno de ellos para que sea el enrutador de puerta de enlace predeterminado. Cada dispositivo host debe estar configurado con la dirección de gateway predeterminado apropiada. 

El gateway predeterminado se utiliza solamente cuando el host desea enviar un paquete a un dispositivo de otra red. Además, para administrar un switch a través de una red IP local, se debe configurar una interfaz virtual de switch (SVI) y una dirección de puerta de enlace predeterminada.
***

# Laboratorio fisico 
## 10.4.4 Armar una red con un switch y un router


