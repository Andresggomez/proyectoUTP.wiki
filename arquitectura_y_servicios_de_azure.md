# Descripción de la arquitectura y los servicios de Azure
***

## Introducción

En este módulo, se le presentarán los servicios de proceso y redes de Azure. Obtendrá información sobre tres de las opciones de proceso (máquinas virtuales, contenedores y funciones de Azure). También obtendrá información sobre algunas de las características de red, como redes virtuales de Azure, Azure DNS y Azure ExpressRoute.

Objetivos de aprendizaje
Después de completar este módulo, podrá:

 - Comparar los tipos de proceso, incluidas las instancias de contenedor, las máquinas virtuales y las funciones.
 - Describir las opciones de máquina virtual, incluidas las máquinas virtuales (VM), los conjuntos de escalado de máquinas virtuales, los conjuntos de disponibilidad de máquinas virtuales y Azure Virtual Desktop.
 - Describir los recursos necesarios para las máquinas virtuales.
 - Describir las opciones de hospedaje de aplicaciones, incluidos Azure Web Apps, contenedores y máquinas virtuales.
 - las redes virtuales, incluido el propósito de Azure Virtual Networks, las subredes virtuales de Azure, el emparejamiento, Azure DNS, VPN Gateway y ExpressRoute.
 - Definir puntos de conexión públicos y privados.
***

## Unidad 2

Azure Virtual Machines permite la creación y uso de máquinas virtuales en la nube. Estas máquinas virtuales proporcionan una infraestructura como servicio (IaaS) en forma de un servidor virtualizado y se pueden personalizar completamente en cuanto al software que se ejecuta. Las máquinas virtuales se pueden usar para control total sobre el sistema operativo, capacidad de ejecutar software personalizado y usar configuraciones de hospedaje personalizadas.

Azure Virtual Machines también ofrece la opción de crear o usar imágenes ya creadas para aprovisionar rápidamente máquinas virtuales. Además, los conjuntos de escalado de máquinas virtuales permiten crear y administrar un grupo de máquinas virtuales idénticas, de carga equilibrada, que se pueden escalar automáticamente según la demanda o una programación definida.

Los conjuntos de disponibilidad de máquinas virtuales, por su parte, están diseñados para garantizar que las máquinas virtuales tengan una alta disponibilidad. Agrupan las máquinas virtuales por dominio de actualización y por dominio de error, lo que permite aplicar actualizaciones mientras se mantiene una conexión estable y evita la pérdida de máquinas virtuales debido a un solo fallo de energía o de red.

Algunos ejemplos comunes de casos de uso para máquinas virtuales son: pruebas y desarrollo, ejecución de software personalizado, configuraciones de hospedaje personalizadas y cargas de trabajo de contenedor.

***

## Unidad 3

### Ejercicio: Creación de una máquina virtual de Azure

## Tarea 1: Creación de una máquina virtual Linux e instalación de Nginx

Para crear una máquina virtual Linux e instalar Nginx en Azure, puedes seguir los siguientes pasos:

1. Inicia sesión en el portal de Azure: https://portal.azure.com/

2. En la barra de búsqueda, escribe "Máquinas virtuales" y selecciona "Máquinas virtuales" en los resultados de búsqueda.

3. En la página de "Máquinas virtuales", haz clic en el botón "Agregar" para crear una nueva máquina virtual.

4. En la página "Crear una máquina virtual", completa los siguientes campos:
    - Nombre de la máquina virtual: introduce un nombre para la máquina virtual.
    - Región: selecciona la región donde quieres que se ubique la máquina virtual.
    - Imagen: selecciona la imagen de Linux que deseas utilizar. Por ejemplo, "Ubuntu Server 18.04 LTS".
    - Tamaño: selecciona el tamaño de la máquina virtual.
    - Nombre de usuario y contraseña: introduce el nombre de usuario y la contraseña que deseas utilizar para iniciar sesión en la máquina virtual.
    - Configuración de red: elige la configuración de red que deseas utilizar para la máquina virtual.
    - Opciones avanzadas: en esta sección, puedes configurar opciones adicionales, como la extensión de seguridad y la configuración de discos.

5. Haz clic en el botón "Revisar y crear" para revisar la configuración de la máquina virtual.

6. Si todo está correcto, haz clic en el botón "Crear" para crear la máquina virtual.

Una vez que la máquina virtual esté creada, puedes conectarte a ella mediante SSH o cualquier otra herramienta de acceso remoto.

**Para instalar Nginx en la máquina virtual, sigue estos pasos:**

1. Conéctate a la máquina virtual mediante SSH.

2. Actualiza el sistema operativo y los paquetes instalados ejecutando los siguientes comandos:

```
sudo apt update
sudo apt upgrade
```

3. Instala Nginx ejecutando el siguiente comando:

```
sudo apt install nginx
```
4. Inicia el servicio de Nginx ejecutando el siguiente comando:
```
sudo systemctl start nginx
```
5. Comprueba que Nginx está funcionando ejecutando el siguiente comando:
```
sudo systemctl status nginx
```

Si todo está correctamente configurado, deberías ver un mensaje que indica que el servicio de Nginx está en ejecución.

Con esto, has creado una máquina virtual Linux e instalado Nginx en Azure.

***

## Unidad 4 

Azure Virtual Desktop es un servicio de virtualización de escritorios y aplicaciones que se ejecuta en la nube. Permite a los usuarios acceder a una versión hospedada en la nube de Windows desde cualquier ubicación, a través de dispositivos y sistemas operativos, y con aplicaciones que pueden usarse para acceder a escritorios remotos o navegadores modernos.

 El servicio aumenta la seguridad a través de la administración centralizada de la seguridad de los escritorios de los usuarios con Azure Active Directory (Azure AD), autenticación multifactor para proteger los inicios de sesión de los usuarios, y la asignación de controles de acceso basados en roles detallados. Además, los datos y las aplicaciones se separan del hardware local y las sesiones de usuario están aisladas en entornos de una o varias sesiones, lo que reduce el riesgo de dejar datos confidenciales en un dispositivo personal. 

Azure Virtual Desktop también permite el uso de sesión múltiple de Windows 10 o Windows 11 Enterprise, lo que permite varios usuarios simultáneos en una sola máquina virtual y proporciona una experiencia más coherente con una amplia compatibilidad con las aplicaciones en comparación con los sistemas operativos basados en Windows Server.

## Unidad 5

Los contenedores son un entorno de virtualización que permite ejecutar múltiples instancias de una aplicación en un solo equipo host. A diferencia de las máquinas virtuales, los contenedores son más ligeros y están diseñados para crearse, escalarse horizontalmente y detenerse de forma dinámica. 

Docker es uno de los motores de contenedor más populares y es compatible con Azure. Azure Container Instances ofrece una forma rápida y sencilla de ejecutar un contenedor en Azure sin administrar máquinas virtuales o adoptar servicios adicionales. 

Los contenedores se utilizan comúnmente para crear soluciones mediante una arquitectura de microservicios, que divide las soluciones en partes más pequeñas e independientes que se pueden mantener, escalar o actualizar por separado. Los contenedores permiten escalar partes de una aplicación por separado para mejorar el rendimiento, sin afectar a los otros componentes.


***

## Unidad 6

Azure Functions es una opción de proceso sin servidor que se activa por eventos y no necesita el mantenimiento de máquinas virtuales ni contenedores. Se utiliza normalmente cuando se debe realizar un trabajo en respuesta a un evento, un temporizador o un mensaje de otro servicio de Azure, y cuando ese trabajo puede completarse rápidamente. 

Las funciones se escalan automáticamente según la demanda y ejecutan el código cuando se desencadena, desasignando recursos automáticamente cuando la función finaliza. Las funciones pueden ser sin estado o con estado y se les cobra solo por el tiempo de CPU utilizado mientras se ejecuta la función. Son un componente clave de la informática sin servidor y se pueden ejecutar en redes virtuales e incluso aislar por completo las funciones.

***

## Unidad 7

Azure Virtual Desktop es un servicio de virtualización de escritorios y aplicaciones que se ejecuta en la nube. Permite a los usuarios acceder a una versión hospedada en la nube de Windows desde cualquier ubicación, a través de dispositivos y sistemas operativos, y con aplicaciones que pueden usarse para acceder a escritorios remotos o navegadores modernos. 

El servicio aumenta la seguridad a través de la administración centralizada de la seguridad de los escritorios de los usuarios con Azure Active Directory (Azure AD), autenticación multifactor para proteger los inicios de sesión de los usuarios, y la asignación de controles de acceso basados en roles detallados. Además, los datos y las aplicaciones se separan del hardware local y las sesiones de usuario están aisladas en entornos de una o varias sesiones, lo que reduce el riesgo de dejar datos confidenciales en un dispositivo personal. 

Azure Virtual Desktop también permite el uso de sesión múltiple de Windows 10 o Windows 11 Enterprise, lo que permite varios usuarios simultáneos en una sola máquina virtual y proporciona una experiencia más coherente con una amplia compatibilidad con las aplicaciones en comparación con los sistemas operativos basados en Windows Server.

***

## Unidad 8

Una red virtual en Azure es un servicio de red que permite a los recursos de Azure, como máquinas virtuales, bases de datos y aplicaciones web, comunicarse entre sí, con los usuarios de Internet y con equipos cliente en el entorno local. Se puede considerar una extensión de la red local con recursos que vinculan otros recursos de Azure.

Las redes virtuales de Azure se utilizan para proporcionar aislamiento y segmentación, comunicación con Internet, comunicación entre recursos de Azure, comunicación con los recursos locales, enrutamiento del tráfico de red, filtrado del tráfico de red y conexión de redes virtuales. Además, admiten puntos de conexión públicos y privados para permitir la comunicación entre recursos externos o internos con otros recursos internos.

***

## Unidad 10

Una red privada virtual (VPN) se utiliza para conectar redes privadas de confianza a través de una red no confiable, como Internet. En Azure, se usan puertas de enlace de VPN para conectar redes virtuales con otras redes virtuales, centros de datos locales o dispositivos individuales. Las transferencias de datos se cifran para evitar ataques. 

Las VPN Gateway se implementan en una subred dedicada y se especifican según el tipo de red privada virtual, que puede ser basada en directivas o basada en rutas. Las VPN Gateway basadas en rutas son más resistentes a los cambios de topología, como la creación de subredes, y se recomiendan para conexiones entre redes virtuales, conexiones de varios sitios y escenarios de alta disponibilidad. 

Las VPN Gateway se pueden configurar para la alta disponibilidad y tolerancia a fallos mediante la configuración de activo-en espera, activo/activo, conmutación por error de ExpressRoute o puertas de enlace con redundancia de zona.

***

## Unidad 11
Azure ExpressRoute es un servicio que permite conectar redes locales a la nube de Microsoft a través de una conexión privada llamada circuito ExpressRoute. Esto se logra con la ayuda de un proveedor de conectividad, y la conexión no utiliza la red pública de Internet, lo que aumenta la seguridad, velocidad, confiabilidad y consistencia de la conexión.

Entre las ventajas de ExpressRoute se encuentran la conectividad a servicios de Microsoft en todas las regiones, la conectividad global a través de Global Reach de ExpressRoute, el enrutamiento dinámico a través del Protocolo de puerta de enlace de borde (BGP) y la redundancia integrada. Además, ExpressRoute admite cuatro modelos de conectividad: ubicación de CloudExchange, conexión Ethernet de punto a punto, conexión universal y conexión directa desde sitios de ExpressRoute.

ExpressRoute también es una opción más segura, ya que los datos no viajan a través de la red pública de Internet y la conexión es privada. No obstante, ciertas consultas de DNS y solicitudes de Azure Content Delivery Network se siguen enviando a través de la red pública de Internet.

***

## Unidad 12

Azure DNS es un servicio de hospedaje de dominios DNS que ofrece resolución de nombres mediante la infraestructura de Microsoft Azure. Al utilizar Azure DNS, se puede administrar los registros DNS con las mismas credenciales, API, herramientas y facturación que con los demás servicios de Azure. Entre las ventajas de Azure DNS se encuentran la confiabilidad y el rendimiento, la seguridad, la facilidad de uso, redes virtuales personalizables y registros de alias. 

Azure DNS utiliza redes de difusión por proximidad para que el servidor DNS más próximo disponible responda a cada consulta de DNS para proporcionar un mejor rendimiento y una mayor disponibilidad para el dominio. Además, Azure DNS es compatible con dominios DNS privados y admite conjuntos de registros de alias.