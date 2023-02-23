# Capítulo 4. Capa física.

¡Bienvenido a Capa física!

La capa física del modelo OSI se encuentra en la parte inferior de la pila. Forma parte de la capa Acceso a red del modelo TCP/IP. Sin la capa física, no tendría una red. Este módulo explica, en detalle, las tres formas de conectarse a la capa física. ¡Las actividades y laboratorios de Packet Tracer le darán la confianza que necesita para cablear su propia red! ¡Vamos a estar ocupados!
***

## 4.1 Propósito de la capa física
### La conexión física

En resumen, para que se pueda producir cualquier comunicación de red, se debe establecer antes una conexión física a una red local, ya sea mediante una conexión por cable o una conexión inalámbrica mediante ondas de radio. La configuración de la red determina el tipo de conexión física que se utiliza. La capa física de OSI proporciona los medios de transporte de los bits que conforman una trama de la capa de enlace de datos a través de los medios de red, codificando la trama como una secuencia de señales que se transmiten en los medios locales. Un dispositivo final o intermediario recibe los bits codificados que componen una trama y la capa física del nodo de destino recupera estas señales individuales de los medios y las restaura a sus representaciones en bits.
***

## 4.2 Características de la capa física
### Estándares de la capa física

La capa física en las redes de computadoras incluye los componentes electrónicos, medios y conectores que transmiten señales de bits. 

Los estándares de la capa física son definidos por organizaciones especializadas en ingeniería eléctrica y de comunicaciones, como ISO, TIA/EIA, ITU, ANSI, IEEE, FCC y ETSI. 

Los estándares de la capa física abarcan tres áreas funcionales: componentes físicos, codificación y señalización. 

Los componentes físicos incluyen dispositivos electrónicos, medios y conectores, que se especifican en los estándares de la capa física. 

La codificación es un método utilizado para convertir una transmisión de bits de datos en un "código" predefinido, y la señalización se refiere a la forma en que se representan los bits. 

El ancho de banda es la capacidad de un medio para transportar datos, y se mide en kilobits, megabits o gigabits por segundo. Los estándares de la capa física son importantes para garantizar la interoperabilidad y la compatibilidad de los equipos de red.
***

## 4.3 Cableado de cobre
### Características del cableado de cobre

El cableado de cobre es el tipo más común de cableado utilizado en las redes. 

Hay tres tipos diferentes de cableado de cobre: UTP, STP y FTP, cada uno utilizado en situaciones específicas. Los medios de cobre son económicos, fáciles de instalar y tienen baja resistencia a la corriente eléctrica, pero están limitados por la distancia y la interferencia de señal. 

Los valores de temporización y voltaje de los pulsos eléctricos son vulnerables a las interferencias de la EMI, la RFI y el crosstalk. Para contrarrestar los efectos negativos de la EMI y la RFI, algunos tipos de cables de cobre se empaquetan con un blindaje metálico y requieren una conexión a tierra adecuada. 

Para contrarrestar los efectos negativos del crosstalk, algunos tipos de cables de cobre tienen pares de hilos de circuitos opuestos trenzados que cancelan dicho tipo de interferencia en forma eficaz. 

Además, se pueden limitar los efectos negativos del ruido electrónico mediante la elección adecuada del tipo o la categoría de cable, el diseño de una infraestructura de cables, y el uso de técnicas de cableado adecuadas.
***

## 4.4 Cableado UTP
### Propiedades del cableado UTP

El cableado UTP (Unshielded Twisted Pair) consta de cuatro pares de hilos codificados por colores que están trenzados entre sí y recubiertos con un revestimiento de plástico flexible. Este tipo de cable no utiliza blindaje para contrarrestar los efectos de la EMI y la RFI, sino que utiliza la anulación, es decir, emparejar los hilos en un circuito eléctrico, y variar el número de vueltas por par de hilos para mejorar aún más el efecto de anulación.

Los conectores utilizados en el cableado UTP son RJ-45, y se deben seguir los estándares establecidos por TIA/EIA-568, que definen los tipos de cables, longitudes del cable, conectores, terminación del cable, y métodos para realizar pruebas de cable. Además, el IEEE define las características eléctricas del cableado de cobre y los clasifica en categorías según su rendimiento. Los cables de categoría superior se diseñan y fabrican para admitir velocidades superiores de transmisión de datos.

Es importante realizar las terminaciones de manera correcta para evitar problemas y degradación del rendimiento de la capa física.

## 4.5 Cableado de fibra óptica
### Propiedades del cableado de fibra óptica

No es tan común como UTP debido al costo involucrado
- Ideal para algunos escenarios de redes

Propiedades del cableado de fibra óptica
- Menos susceptible a la atenuación y completamente inmune a la EMI/RFI.
- Hecho de hebras flexibles y extremadamente finas de vidrio muy puro.
- Utiliza un láser o LED para codificar bits como pulsos de luz.
- El cable de fibra óptica actúa como una guía de onda para transmitir luz entre los dos extremos con una mínima pérdida de señal.

Existen tres tipos principales de fibra óptica: fibra multimodo (MMF), fibra monomodo (SMF) y fibra óptica plástica (POF).

Fibra multimodo (MMF): Es el tipo de fibra óptica más comúnmente utilizado en aplicaciones de redes de área local (LAN). Como su nombre indica, la fibra multimodo permite que varios modos de luz se propaguen a través del núcleo de la fibra al mismo tiempo. Las fibras multimodo tienen un núcleo más grande que las fibras monomodo, generalmente de 50 a 62,5 micrones de diámetro, lo que las hace menos costosas que las fibras monomodo. Sin embargo, las fibras multimodo son más susceptibles a la dispersión y atenuación de la señal, lo que las hace menos adecuadas para largas distancias y altas velocidades de transmisión.

Fibra monomodo (SMF): La fibra monomodo es una fibra óptica de un solo modo que tiene un núcleo más pequeño que las fibras multimodo. La luz se propaga en un solo modo a través del núcleo, lo que reduce la dispersión y atenuación de la señal. Las fibras monomodo son ideales para aplicaciones de larga distancia y altas velocidades de transmisión, como redes de área extensa (WAN), redes de acceso a Internet y redes de transporte de telecomunicaciones.

## 4.6 Medios inalámbricos
### Propiedades de medios inalámbricos

Los medios inalámbricos son aquellos que transportan señales electromagnéticas que representan dígitos binarios mediante el uso de frecuencias de radio o microondas. Aunque proporcionan la mejor opción de movilidad, tienen algunas limitaciones, como la cobertura efectiva que puede verse afectada por las características físicas de la ubicación de despliegue, la susceptibilidad a interferencias, la falta de seguridad y la reducción del ancho de banda para cada usuario cuando muchos usuarios acceden a la WLAN simultáneamente.

Existen varios estándares de la industria para comunicaciones de datos inalámbricas, como Wi-Fi (IEEE 802.11), Bluetooth (IEEE 802.15), WiMAX (IEEE 802.16) y Zigbee (IEEE 802.15.4), cada uno con sus propias especificaciones de capa física. 

Las LAN inalámbricas (WLAN) requieren un punto de acceso inalámbrico (AP) para concentrar las señales inalámbricas de los usuarios y adaptadores NIC inalámbricos para proporcionar capacidad de comunicaciones inalámbricas a los hosts de red. Es importante desarrollar y aplicar políticas y procesos de seguridad estrictos para proteger las WLAN del acceso no autorizado y los daños.

***

# Packet Tracer 4.6.5: conecte una LAN alámbrica e inalámbrica


***


# Packet Tracer 4.7.1 Rastreador de paquetes - Exploración de capas físicas - Modo físico

***


[Home](https://github.com/Andresggomez/proyectoUTP/wiki)





