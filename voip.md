# Configuración de Servicio de VoIP en la organización con FreePBX 15 y dispositivo DINSTAR DWG2000E GSM VoIP Gateway 

## Configuración Inicial DINSTAR DWG2000E GSM Gateway

Se debe hacer un reset del dispositivo a valores de fabrica para acceder por web e iniciar la configuración inicial 

**Botón de reinicio para restaurar la IP y la contraseña predeterminadas o restaurar ajuste de fábrica.**
1. **Restaurar IP y contraseña**: Mantenga presionado el botón RST de 3 a 5 segundos, El LED RUN está ENCENDIDO durante este tiempo

2. **Restaurar la configuración de fábrica**: Mantenga presionado el botón RST durante 7 segundos, El LED RUN parpadea

## Interface WEB de configuración

Ingrese la dirección IP de DWG2000E en IE/Google Chrome, **La IP** predeterminada del puerto LAN es ```192.168.11.1```, **User:** ```admin```, **Pasword:** ```admin```

## Configuración de la red
Se asigna la siguiente configuración de red estática para el ambiente de pruebas con un **Router TP-Link**, un switch, el **servidor FreePBX v15** y los teléfonos IP

**Configuración IP estática DINSTAR DWG2000E GSM VoIP Gateway**

![local-network-dinstar-dwg2000e-gsm-gateway](https://github.com/Andresggomez/proyectoUTP/assets/53285339/b4e777a2-fe8a-4bc4-9db1-5e49fefcb2e7)

**Configuración IP estática TP-Link Router Wifi| LAN | WAN**

![local-network-TP-Link-wifi-router](https://github.com/Andresggomez/proyectoUTP/assets/53285339/57204dd8-c99f-4710-98d8-9b5655842e4b)

![local-network-TP-Link-wifi-router-wan](https://github.com/Andresggomez/proyectoUTP/assets/53285339/bb7911f4-7e06-470d-b0e8-498734d106d5)

**Configuración IP estática Servidor FreePBX v15**
 
En la ruta ```/etc/sysconfig/network-scripts``` se modifica el archivo ```ifcfg-eth0``` y añaden los parámetros para la configuración de la  IP estática:

```
BOOTPROTO="static"
IPADDR=192.168.0.200
GATEWAY=192.168.0.5
NETMASK=255.255.255.0
```

![local-network-freepbxv15](https://github.com/Andresggomez/proyectoUTP/assets/53285339/2861a09a-41a9-4262-9318-effd3b57b40b)

## Configuración SIP del servidor FreePBX en la puerta de enlace GSM

En la sección **System Configuration** desplegamos la opción de **SIP Parameter** y allí usamos la dirección  ```192.168.0.200``` como la IP del servidor FreePBX y el puerto ```5060```, ademas se configura igual la opción de **Outbound Proxy**. Configurar la opción: **Is Register = Yes** y se deja el resto de configuración por defecto.

![system-configuration-sip-parameter-dinstar-dwg2000e](https://github.com/Andresggomez/proyectoUTP/assets/53285339/c224256b-1664-4108-972e-0aa23254cdc5)

## Configurar puerto con extensión servidor SIP FreePBX para entrada en GSM Gateway

En este paso, configuramos el puerto de puerta de enlace GSM para llamadas entrantes. Aquí mapeamos cada puerto con una extensión de usuario SIP que se crea en el servidor FreePBX. Para ver esta configuración ir a esta sección para [crear extensiones de usuarios](#)

En la sección **System Configuration** desplegamos la opción de **Port Parameter** donde se vera la configuracion de cada uno de los 8 puerto desde el 0 hasta el 7, dar click en la seccion **Detail** para poder ingresar el nombre de usuario y la contraseña que creamos en la pestaña de entrada del **troncal de FreePBX**. Además, ingrese la extensión deseada en la línea directa de **To VOIP Hotline**, donde desea recibir la llamada entrante. En este ejemplo, la llamada entrante que llega al puerto 2 va a la extensión 100.

**Port Configuration**

![system-configuration-port-configuration-dinstar-dwg2000e](https://github.com/Andresggomez/proyectoUTP/assets/53285339/4ab8541a-2516-4b36-ba10-a141e4c8828a)

Una vez configurados todos los puertos con las extensiones se debe ver de esta forma: 


## Configure Outgoing in Dinstar GSM Gateway







 






