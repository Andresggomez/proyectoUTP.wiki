# Capítulo 7. Switching Ethernet.

## 7.1 Tramas de Ethernet

La tecnología Ethernet es una de las dos tecnologías LAN más utilizadas actualmente. Esta tecnología utiliza comunicaciones por cable y se define mediante protocolos de capa física y de capa de enlace de datos. La capa de enlace de datos de Ethernet incluye dos subcapas independientes: Control de enlace lógico (LLC) y Control de acceso a medios (MAC). La subcapa LLC se comunica entre el software de red en las capas superiores y el hardware del dispositivo en las capas inferiores, mientras que la subcapa MAC se implementa en hardware y es responsable de la encapsulación de datos y el control de acceso a los medios.

La encapsulación de datos IEEE 802.3 incluye la trama de Ethernet, que es la estructura interna de la trama Ethernet, el direccionamiento Ethernet, que incluye una dirección MAC de origen y destino para entregar la trama Ethernet de NIC Ethernet a NIC Ethernet en la misma LAN, y la detección de errores Ethernet, que utiliza un avance de secuencia de verificación de trama (FCS) para la detección de errores. Ethernet soporta varios anchos de banda de datos y está integrado con varias tecnologías de capa física, incluyendo pares trenzados, enlaces de fibra óptica y cables coaxiales.
***

## 7.2 Dirección MAC de Ethernet

La dirección MAC y el sistema hexadecimal son importantes en las redes informáticas. La dirección MAC es un identificador único para cada dispositivo en una red local, que se utiliza para enviar y recibir datos. Se expresa en una combinación de 12 dígitos hexadecimales, que corresponden a los 48 bits de la dirección binaria. El sistema hexadecimal utiliza los números del 0 al 9 y las letras de la A a la F.

Cada dirección MAC debe ser única para garantizar que los dispositivos se identifiquen correctamente. Para lograr esto, los proveedores de dispositivos Ethernet deben registrarse con el Instituto de Ingeniería Eléctrica y Electrónica (IEEE) para obtener un identificador único de organización (OUI) de 24 bits. Los primeros 6 dígitos hexadecimales de la dirección MAC representan el OUI, mientras que los siguientes 6 dígitos hexadecimales son asignados por el proveedor.

El procesamiento de tramas en una red Ethernet implica la transmisión de paquetes de datos desde el origen hasta el destino, y la dirección MAC se utiliza para determinar la ruta correcta. Es importante destacar que la dirección MAC se graba permanentemente en la memoria de solo lectura (ROM) de la tarjeta de interfaz de red (NIC), aunque algunos sistemas operativos modernos permiten cambiarla en el software.
***

## 7.3 Tabla de direcciones MAC 

Un switch Ethernet de capa 2 utiliza direcciones MAC para tomar decisiones de reenvío y evitar la congestión de la red. El switch examina su tabla de direcciones MAC para tomar una decisión de reenvío para cada trama. La tabla se arma dinámicamente después de examinar la dirección MAC de origen de las tramas recibidas en un puerto. 

Si la dirección MAC de origen no existe, se agrega a la tabla, junto con el número de puerto de entrada. Si la dirección MAC de origen existe, el switch actualiza el temporizador de actualización para esa entrada. Si la dirección MAC de destino es una dirección de unicast, el switch busca una coincidencia entre la dirección MAC de destino de la trama y una entrada en la tabla de direcciones MAC. Si la dirección MAC de destino está en la tabla, reenvía la trama por el puerto especificado. Si la dirección MAC de destino no está en la tabla, el switch reenvía la trama por todos los puertos, excepto el de entrada. 

Si la dirección MAC de destino es de broadcast o multicast, la trama también se envía por todos los puertos, excepto el de entrada. Un switch puede tener muchas direcciones MAC asociadas a un solo puerto. Cuando un dispositivo tiene una dirección IP ubicada en una red remota, la trama de Ethernet se envía a la dirección MAC del gateway predeterminado: el router.
***


## 7.4 Velocidades y métodos de reenvío del switch.

El switch es un dispositivo que se utiliza para conectar dispositivos de red, como computadoras, impresoras y servidores, en una red de área local (LAN). Los switches utilizan sus tablas de direcciones MAC para determinar qué puerto utilizar para reenviar tramas. Hay dos métodos de reenvío de tramas en los switches Cisco: el switching de almacenamiento y envío y el switching por método de corte.

El switching de almacenamiento y envío es un método de reenvío de tramas que recibe la trama completa y calcula el CRC para determinar si tiene algún error. Si la CRC es válida, el switch busca la dirección de destino para determinar la interfaz de salida. Luego, la trama se reenvía desde el puerto correcto. Una ventaja de este método es que determina si una trama tiene errores antes de propagarla, lo que reduce el ancho de banda consumido por datos dañados.

El switching por método de corte es un método de reenvío de tramas que reenvía la trama antes de que se reciba por completo. El switch almacena la cantidad suficiente de trama como para leer la dirección MAC de destino para que pueda determinar a qué puerto debe reenviar los datos. La dirección MAC de destino se encuentra en los primeros 6 bytes de la trama después del preámbulo. El switch busca la dirección MAC de destino en la tabla de switching, determina el puerto de la interfaz de salida y reenvía la trama a su destino mediante el puerto de switch designado. El switch no lleva a cabo ninguna verificación de errores en la trama.

Hay dos variantes del switching por método de corte: el switching de reenvío rápido y el switching libre de fragmentos. El switching de reenvío rápido ofrece el nivel de latencia más bajo, ya que reenvía el paquete inmediatamente después de leer la dirección de destino. El switching libre de fragmentos almacena los primeros 64 bytes de la trama antes de reenviarla.
***

## Laboratorio 7.2.7 Ver las direcciones MAC del dispositivo de red

***

## Laboratorio 7.3.7 Visualización de la tabla de direcciones MAC del switch


***

