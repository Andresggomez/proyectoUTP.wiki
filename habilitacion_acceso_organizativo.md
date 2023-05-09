# Habilitación del acceso organizativo

## Introducción
Trabajar de forma remota y acceder a los recursos de la organización es cada vez más común en la actualidad. Aunque hay herramientas como OneDrive y SharePoint Online que ayudan a administrar los archivos de los usuarios y facilitan el acceso a los recursos en la nube, algunos recursos sólo se pueden acceder mientras se está en la red corporativa. Para acceder a estos recursos desde fuera de la red corporativa, es necesario establecer una conexión de red privada virtual (VPN).

### Objetivos: Al finalizar este módulo, podrá hacer lo siguiente

* Descripción del acceso a los recursos corporativos
* Describir los tipos y la configuración de VPN
* Descripción de VPN Always On
* Descripción de cómo configurar VPN Always On

## Unidad 2 : Habilitación del acceso a los recursos de la organización
En resumen, con Windows Server 2016 o posterior y Windows 10 o clientes posteriores, existen diferentes maneras de acceder a los recursos de la organización desde el exterior. Una forma tradicional de acceder a la red interna es estableciendo una conexión VPN mediante el rol de servidor de acceso remoto en Windows Server, que puede ser configurado para terminar y enrutar conexiones VPN desde Internet u otras redes externas. Además de las conexiones VPN, se pueden usar otras tecnologías como DirectAccess y Always On VPN. 

En Windows Server 2016, hay varios servicios disponibles para permitir que los recursos internos sean accesibles desde el exterior, como Carpetas de trabajo y el servicio Web Application Proxy. Al instalar el rol del servidor de acceso remoto, se pueden instalar uno o varios de los tres servicios de rol, como el Servicio de acceso remoto (RAS), Enrutamiento y Proxy de aplicación web. También se pueden implementar diferentes tipos de puerta de enlace RAS, como una de inquilino único para conexiones VPN y de sitio a sitio, y una multiinquilino para permitir el enrutamiento del tráfico de red entre redes virtuales y físicas.

## Unidad 3: Exploración de los tipos y la configuración de VPN
En resumen, una VPN es una conexión punto a punto a través de una red privada o pública como Internet. Los clientes VPN utilizan protocolos especiales para realizar una llamada virtual a un servidor VPN. Windows proporciona un software de cliente VPN integrado que puede configurarse para establecer varios tipos de conexiones VPN. 

Las conexiones VPN pueden usar diferentes protocolos de tunelización, incluyendo IKEv2, L2TP, PPTP y SSTP. Si no se sabe qué protocolo de tunelización usar, también se puede elegir la configuración automática del cliente VPN. Además, los complementos de VPN de la Plataforma universal de Windows (UWP) eliminan la complejidad y los problemas asociados con la escritura en controladores de nivel del sistema, y existen varias aplicaciones de VPN de la Plataforma universal de Windows disponibles.

## Unidad 4: Exploración de VPN Always On

La red privada virtual Always On es una tecnología introducida en Windows 10 que permite a los usuarios mantenerse conectados a su red interna incluso desde fuera de las instalaciones de la empresa o, en general, siempre que estén conectados a Internet. A diferencia de la conexión VPN tradicional, la red privada virtual Always On lo hace automáticamente, incluso antes de que el usuario inicie sesión, si está configurado de esa manera. 

Además, cuando se produce un error en los vínculos de Internet, se vuelve a conectar automáticamente cuando se restaura la conexión a Internet sin que el usuario haga nada. La red privada virtual Always On funciona tanto en los dispositivos unidos a un dominio como en los que no lo están, admite la autenticación de usuarios y dispositivos, y usa protocolos VPN de acceso remoto tradicionales, como IKEv2, SSTP y L2TP/IPsec, así como IPv4 e IPv6. La habilitación de los clientes para las conexiones de red privada virtual Always On requiere la implementación de un perfil de VPN XML.

## Unidad 5: Implementar VPN de Always On

Probablemente disponga de tecnologías que se pueden usar para implementar conexiones VPN de Always On. Aparte de los servidores DC/DNS, la implementación de conexiones VPN de Always On requiere un servidor NPS (RADIUS), un servidor de entidades de certificación (CA) y un servidor de acceso remoto (enrutamiento/VPN). Una vez configurada la infraestructura, debe inscribir a los clientes y, a continuación, conectarlos a su entorno local de forma segura mediante varios cambios de red.

Al preparar la implementación de VPN de Always On, asegúrese de que dispone de los siguientes componentes:

* Infraestructura de dominio de Active Directory, incluidos uno o varios servidores del Sistema de nombres de dominio (DNS). Se requieren zonas del Sistema de nombres de dominio (DNS) internas y externas, lo que supone que la zona interna es un subdominio delegado de la zona externa (por ejemplo, corp.contoso.com y contoso.com).
* * Infraestructura de clave pública (PKI) basada en Active Directory y Servicios de certificados de Active Directory (AD CS).
* Un servidor, ya existente o nuevo, para instalar el servidor de directivas de redes (NPS). Si ya tiene servidores NPS en la red, puede modificar una configuración de servidor NPS existente en lugar de agregar un nuevo servidor.
* Acceso remoto como servidor VPN de puerta de enlace RAS con características que admiten conexiones VPN IKEv2 y enrutamiento LAN.
* Red perimetral que incluye dos firewalls. Asegúrese de que sus firewalls permitan el tráfico necesario para que las comunicaciones VPN y RADIUS funcionen correctamente.
* Un servidor físico o máquina virtual en la red perimetral con dos adaptadores de red Ethernet físicos para instalar el acceso remoto como servidor VPN de puerta de enlace RAS. Las máquinas virtuales requieren LAN virtual (VLAN) para el host.
* Se requiere como mínimo pertenecer al grupo Administradores o un grupo equivalente.
* Plataforma de administración de su elección para implementar la configuración de VPN de Always On porque el proveedor de soluciones en la nube no es específico del proveedor.
* La ilustración siguiente muestra la infraestructura necesaria para implementar VPN de Always On.