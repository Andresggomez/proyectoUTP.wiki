#  Implementación y administración de controladores de dominio de Active Directory de IaaS de Azure en Azure


## Introducción

En este módulo, aprenderá a ampliar un entorno de Active Directory en Microsoft Azure. Colocará máquinas virtuales de infraestructura como servicio (IaaS) configuradas como controladores de dominio en una subred de Azure Virtual Network (VNet).

### Objetivos de aprendizaje. Tras finalizar este módulo, podrá:

- Seleccionar una opción para implementar servicios de directorio e identidad mediante AD DS en Azure
- Implementar y configurar controladores de dominio de AD DS en máquinas virtuales de Azure
- Instalar un controlador de dominio de AD DS de réplica en una máquina virtual de Azure
- Instalar un nuevo bosque de AD DS en una red virtual de Azure
***

## Unidad 2
### Selección de una opción para implementar servicios de directorio e identidad mediante Active Directory Domain Services en Azure

Para implementar un controlador de dominio de Active Directory en una máquina virtual de Azure, se debe colocar la base de datos de Active Directory en el disco de datos de la máquina virtual. Se presentan dos escenarios principales para implementar AD DS en Azure: la implementación solo en una máquina virtual de Azure y la implementación en una infraestructura local y en una máquina virtual de Azure. Además, Azure admite varias opciones al implementar AD DS en un entorno local y en una máquina virtual de Azure, como la implementación de un controlador de dominio adicional en una máquina virtual de Azure y la implementación de un dominio o bosque de Active Directory independiente en Azure en el que confíen los dominios del bosque de AD local.
***

## Unidad 3
### Implementación y configuración de controladores de dominio de Active Directory Domain Services en máquinas virtuales de Azure

El artículo trata sobre la implementación y configuración de controladores de dominio de Active Directory Domain Services en máquinas virtuales de Azure. Se deben tener en cuenta varios aspectos, como la configuración de la interfaz de red, la conectividad entre sitios, los sitios de AD DS y las relaciones de confianza. 

La interfaz de red de la máquina virtual debe configurarse con una dirección IP privada estática para la compatibilidad completa con DNS y no debe configurarse con una dirección IP pública por razones de seguridad. 

La conectividad entre sitios puede lograrse mediante una red virtual con conectividad de sitio a sitio en la red local o mediante ExpressRoute. Debe configurar sitios en AD DS para controlar el tráfico de replicación entre los controladores de dominio locales y basados en Azure. 

Se requiere una relación de confianza cuando el dominio de AD local se encuentra dentro de un bosque de AD diferente del dominio de AD en Azure. Pueden crearse relaciones de confianza en el nivel de bosque mediante la creación de confianzas de bosque o en el nivel de dominio mediante la creación de confianzas externas. Finalmente, los controladores de dominio basados en Azure deben configurarse como servidores de catálogo global.
***

## Unidad 4
### Instalación de un controlador de dominio de Active Directory de réplica en una máquina virtual de Azure

El texto describe cómo implementar un controlador de dominio de réplica en una máquina virtual de Azure. Para ello, se deben realizar varias tareas como crear una red virtual de Azure con conectividad entre locales, crear una cuenta de almacenamiento, asignar una dirección IP, instalar los roles de AD DS y DNS en una máquina virtual de Azure y crear una red virtual de Azure con una VPN de sitio a sitio o ExpressRoute. 

También se explica cómo crear una cuenta de almacenamiento, especificando el rendimiento, el tipo de cuenta y el tipo de replicación de almacenamiento, entre otras opciones. Todo esto permitirá crear un dominio o bosque de AD independiente en Azure en el que confíen los dominios del bosque de AD local.
***

## Unidad 5
### implementar un nuevo bosque de Active Directory en Azure

En resumen, para implementar un nuevo bosque de Active Directory en Azure, es necesario crear una red virtual de Azure y una cuenta de almacenamiento. Luego, se deben crear máquinas virtuales para ejecutar los roles de servidor DNS y controlador de dominio, e instalar los roles de servidor DNS y AD DS. Finalmente, se puede aumentar la seguridad implementando el control de acceso en los puntos de conexión o diseñando grupos de seguridad de red para limitar y controlar el acceso en los controladores de dominio.
***
